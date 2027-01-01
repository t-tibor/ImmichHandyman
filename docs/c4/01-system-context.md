# C4 level 1: system context

This diagram shows ImmichHandyman as one box, the people around it, and the systems it depends on. What is inside the box comes later, in the container diagram (level 2). What the app must do is in the [product requirements](../PRD.md).

```mermaid
flowchart TB
    sharer["<b>Album owner</b><br/>[Person]<br/>Tibor or a family member<br/>who shares many albums"]
    recipients["<b>Album recipients</b><br/>[Person]<br/>Immich users who view<br/>or edit shared albums"]

    cloudflare["<b>Cloudflare</b><br/>[External system]<br/>Checks who is signed in,<br/>passes on their email,<br/>and carries the traffic home"]
    google["<b>Google</b><br/>[External system]<br/>Proves the identity<br/>of the visitor"]

    handyman["<b>ImmichHandyman</b><br/>[Software system]<br/>Lists and shares the albums<br/>of the signed-in user, with<br/>that user's API key"]

    immich["<b>Immich</b><br/>[External system]<br/>Photo library. Stores<br/>albums, users, shares<br/>and roles"]

    sharer -->|"Opens the app<br/>[HTTPS]"| cloudflare
    cloudflare -->|"Asks for sign-in<br/>[OAuth 2.0 / HTTPS]"| google
    cloudflare -->|"Forwards requests with<br/>the user's email in<br/>a signed token<br/>[HTTP through a tunnel]"| handyman
    handyman -->|"Gets public keys to<br/>check the token<br/>[HTTPS]"| cloudflare
    handyman -->|"Reads albums and users,<br/>writes shares and roles<br/>[JSON / HTTP,<br/>user's API key]"| immich
    recipients -->|"Open shared albums<br/>[HTTPS]"| immich

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#6b6b6b,stroke:#4a4a4a,color:#ffffff
    class sharer,recipients person
    class handyman system
    class cloudflare,google,immich external
```

Dark blue is a person, light blue is the system we build, and grey is a system we use but do not build. An arrow points from the side that starts the communication. To keep the diagram readable, it leaves out that people also reach Immich through Cloudflare, and that album owners use Immich directly.

## People

| Person | Uses | Does not |
|---|---|---|
| Album owner | ImmichHandyman, to share their own albums. Immich, to create their own API key. | Cannot see or change albums owned by others. |
| Album recipients | Immich, to see what was shared with them. | Do not need ImmichHandyman for this. |

One person can be both. About 5 people are expected.

## External systems

### Immich

The photo library. It is the only source of truth: ImmichHandyman stores no albums, users or shares itself.

**Interface:** the Immich REST API, JSON over HTTP. ImmichHandyman always starts the call; Immich never calls back.

| Purpose | Call | Key permission |
|---|---|---|
| Show which Immich account is in use | `GET /api/users/me` | `user.read` |
| List owned albums with their current shares | `GET /api/albums?isOwned=true` | `album.read` |
| List the people to share with | `GET /api/users` | `user.read` |
| Share one album with one or more users | `PUT /api/albums/{id}/users` | `albumUser.create` |
| Change one user's role on one album | `PUT /api/albums/{id}/user/{userId}` | `albumUser.update` |

- **Sign-in:** an API key in the `x-api-key` header. Immich treats every call as made by the owner of the key, so each album owner needs their own key. Even an admin's key does not list other people's albums as owned.
- **Address:** inside the cluster, for example `http://immich-server.immich.svc.cluster.local:2283`. The public address would not work with the API key alone, because Cloudflare stands in front of it.
- **Setting to check:** "Public Users" in the Immich server settings must be on. If it is off, a user who is not an admin gets a user list with only themselves.
- **Errors:** an HTTP status with a JSON body that has a `message`. Validation errors also have an `errors` list.
- **Version:** written against v4.0.0. A new major version can change the API, so check this table before upgrading Immich.
- **If it is down:** ImmichHandyman cannot do anything useful and must say so, instead of showing an empty album list.

### Cloudflare

Two Cloudflare products act as one system here. **Access** is the sign-in gate, and **Tunnel** carries the allowed requests into the home network without opening a port on the router. Immich already uses the same setup.

**Interface:** HTTP requests arriving at ImmichHandyman, each with a signed token. ImmichHandyman calls Cloudflare only to get the public keys that prove the token is genuine.

- **Rule:** the same email allow list as Immich. ImmichHandyman gets its own Access application, and the Allow policy is shared between the two. This is set in the Cloudflare dashboard, not in this repository.
- **Who is signed in:** Access puts a signed token (a JWT) in the `Cf-Access-Jwt-Assertion` header. Its `email` field is the address that Google confirmed.
- **Check before trust:** ImmichHandyman checks the signature, the issuer, the audience (the ID of our Access application) and the expiry time, and only then uses the email. An email without a valid token is never trusted.
- **Public keys:** `https://<team>.cloudflareaccess.com/cdn-cgi/access/certs`. Cloudflare changes them every 6 weeks by default, so they are fetched and cached, not written into the configuration.
- **If it is down:** the app cannot be reached from its public address. Sharing already done in Immich is not affected.

### Google

Confirms who the visitor is. Only Cloudflare talks to Google. ImmichHandyman has no interface to it and never sees a password.

## From Google sign-in to API key

1. The person opens the app and signs in with Google at Cloudflare.
2. Cloudflare forwards the request with the signed token.
3. ImmichHandyman checks the token and reads the email.
4. It looks up the email in its secret list and finds that person's Immich API key.
5. It calls Immich with that key. The key itself never reaches the browser.

If the email is not in the list, the app says that no API key is set up for this person and calls nothing.

The list is one secret with an entry per person, for example `{"someone@example.com": "<api key>"}`. It reaches the app as an environment variable from a Kubernetes secret, never through Git.

## What this tells us for the design

1. **The signed-in user decides everything.** Every backend request needs a user, so working out the user happens in one place, before any other code runs.
2. **The app needs no login page**, but it does need to check the Cloudflare token. This check also stops other programs in the cluster that try to skip Cloudflare.
3. **The browser never talks to Immich.** Only ImmichHandyman holds the API keys.
4. **Adding a person is a manual step.** They create a key in Immich, and it is added to the secret.
5. **Local development has no Cloudflare in front.** It needs a clearly separate way to choose a user, which must be impossible to switch on by accident in the real deployment. **[proposed]**

## Sources

- Immich v4.0.0: [OpenAPI file](https://github.com/immich-app/immich/blob/v4.0.0/open-api/immich-openapi-specs.json) and [error handling](https://github.com/immich-app/immich/blob/v4.0.0/server/src/middleware/global-exception.filter.ts)
- Cloudflare: [token contents](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/application-token/), [validate JWTs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/)
- Home setup: [Cloudflare Tunnel](https://github.com/t-tibor/HomeLabArgoCD/blob/main/docs/cloudflare-tunnel.md) and [Immich login](https://github.com/t-tibor/HomeLabArgoCD/blob/main/docs/immich-auth.md)

Nothing here has been tried against a running server yet.
