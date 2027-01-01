# C4 level 1: system context

This diagram shows ImmichHandyman as one box, the people around it, and the systems it depends on. What is inside the box comes later, in the container diagram (level 2). What the app must do is in the [product requirements](../PRD.md).

```mermaid
flowchart TB
    owner["<b>Tibor</b><br/>[Person]<br/>Owns the albums and<br/>shares them in bulk"]
    recipients["<b>Album recipients</b><br/>[Person]<br/>About 5 Immich users who<br/>view or edit shared albums"]

    cloudflare["<b>Cloudflare</b><br/>[External system]<br/>Checks who is signed in<br/>and carries traffic to<br/>the home network"]
    google["<b>Google</b><br/>[External system]<br/>Proves the identity<br/>of the visitor"]

    handyman["<b>ImmichHandyman</b><br/>[Software system]<br/>Lists albums, previews<br/>changes, and shares many<br/>albums at once"]

    immich["<b>Immich</b><br/>[External system]<br/>Photo library. Stores<br/>albums, users, shares<br/>and roles"]

    owner -->|"Opens the app<br/>[HTTPS]"| cloudflare
    cloudflare -->|"Asks for sign-in<br/>[OAuth 2.0 / HTTPS]"| google
    cloudflare -->|"Forwards allowed requests<br/>[HTTP through a tunnel]"| handyman
    handyman -->|"Reads albums and users,<br/>writes shares and roles<br/>[JSON / HTTP, API key]"| immich
    recipients -->|"Open shared albums<br/>[HTTPS]"| immich

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#6b6b6b,stroke:#4a4a4a,color:#ffffff
    class owner,recipients person
    class handyman system
    class cloudflare,google,immich external
```

Dark blue is a person, light blue is the system we build, and grey is a system we use but do not build. An arrow points from the side that starts the communication. To keep the diagram readable, it leaves out that people also reach Immich through Cloudflare, and that Tibor uses Immich directly.

## People

| Person | Uses | Does not |
|---|---|---|
| Tibor | ImmichHandyman, to share albums. Immich, to create the API key. | |
| Album recipients | Immich, to see what was shared with them. | Never open ImmichHandyman. |

## External systems

### Immich

The photo library. It is the only source of truth: ImmichHandyman stores no albums, users or shares itself.

**Interface:** the Immich REST API, JSON over HTTP. ImmichHandyman always starts the call; Immich never calls back.

| Purpose | Call | Key permission |
|---|---|---|
| List owned albums with their current shares | `GET /api/albums?isOwned=true` | `album.read` |
| List the people to share with | `GET /api/users` | `user.read` |
| Share one album with one or more users | `PUT /api/albums/{id}/users` | `albumUser.create` |
| Change one user's role on one album | `PUT /api/albums/{id}/user/{userId}` | `albumUser.update` |

- **Sign-in:** an API key in the `x-api-key` header. Immich treats every call as made by the owner of the key.
- **Address:** inside the cluster, for example `http://immich-server.immich.svc.cluster.local:2283`. The public address would not work with the API key alone, because Cloudflare stands in front of it.
- **Errors:** an HTTP status with a JSON body that has a `message`. Validation errors also have an `errors` list.
- **Version:** written against v4.0.0. A new major version can change the API, so check this table before upgrading Immich.
- **If it is down:** ImmichHandyman cannot do anything useful and must say so, instead of showing an empty album list.

### Cloudflare

Two Cloudflare products act as one system here. **Access** is the sign-in gate, and **Tunnel** carries the allowed requests into the home network without opening a port on the router. Immich already uses the same setup.

**Interface:** HTTP requests arriving at ImmichHandyman. ImmichHandyman never calls Cloudflare.

- **Rule:** only Tibor's Google account is allowed. This is set in the Cloudflare dashboard, not in this repository.
- **What is added to a request:** Access puts a signed token in the `Cf-Access-Jwt-Assertion` header, which proves that the request passed the gate.
- **If it is down:** the app cannot be reached from its public address. Sharing already done in Immich is not affected.

### Google

Confirms who the visitor is. Only Cloudflare talks to Google. ImmichHandyman has no interface to it and never sees a password.

## What this tells us for the design

1. **There is one outgoing dependency.** Only Immich is called, so the backend needs one API client, and tests need one fake server.
2. **The browser never talks to Immich.** Every call goes through ImmichHandyman, which is the only holder of the API key.
3. **The gate is outside the app.** ImmichHandyman has no sign-in code, so a request that reaches it without passing Cloudflare, for example from another program in the cluster, would be trusted. Two settings in the deployment can close this gap without any Rust code: let the tunnel program check the Access token (`originRequest.access.required`), and add a network policy that accepts traffic only from the tunnel. **[proposed]**

## Sources

- Immich v4.0.0: [OpenAPI file](https://github.com/immich-app/immich/blob/v4.0.0/open-api/immich-openapi-specs.json) and [error handling](https://github.com/immich-app/immich/blob/v4.0.0/server/src/middleware/global-exception.filter.ts)
- Cloudflare: [validate JWTs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/) and [tunnel origin parameters](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/cloudflared-parameters/origin-parameters/)
- Home setup: [Cloudflare Tunnel](https://github.com/t-tibor/HomeLabArgoCD/blob/main/docs/cloudflare-tunnel.md) and [Immich login](https://github.com/t-tibor/HomeLabArgoCD/blob/main/docs/immich-auth.md)

Nothing here has been tried against a running server yet.
