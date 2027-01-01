# ImmichHandyman: product requirements

Status: draft for review, 1 January 2027. Owner: Tibor.

Items marked **[assumed]** are proposals that Tibor has not confirmed yet. Open questions are in [section 9](#9-open-questions).

## 1. Problem

Tibor has uploaded many albums to a self-hosted Immich server and wants to share them with several other Immich users. In Immich this is done one album at a time.

Alternatives looked at earlier:

| Option | Why not |
|---|---|
| Immich web app | No way found to share several albums at once. |
| Immich Power Tools | According to its changelog, its bulk share creates public links instead of giving Immich users access. It also needs an all-permissions API key and database access. |
| A Python script | It works, but a script is not a pleasant way to do this job. |

The app is also a project for learning Rust and React, so readable code is a requirement, not a bonus.

## 2. Goals

- Share any number of owned albums with one or more Immich users in one operation.
- Always show exactly what will change before anything changes.
- Make the result of every album visible, including failures.
- Keep the code small and plain enough that Tibor can explain every part of it.

### Not goals

- Replacing Immich's own album pages: no photo viewing, uploading or editing.
- Public share links.
- Managing albums that other people own.
- Serving several people, each with their own Immich key.

## 3. User

One user: Tibor, the owner of the albums, in a desktop browser. **[assumed]** The people who receive the albums never open this app; they see the albums in Immich.

## 4. Main flow

1. Open the app and see all owned albums.
2. Narrow the list by name, then select albums.
3. Pick the Immich users and a role.
4. Read the preview.
5. Apply, and read the result for each album.

## 5. Functional requirements

### Album list

- **F1** List every album the API key's user owns, and no others.
- **F2** Each row shows the album name, item count, and the users it is shared with, including their roles. The owner is not listed as a share.
- **F3** Loading, empty and error states are distinct. "No albums" must never be shown when Immich could not be reached.

### Filter and select

- **F4** Filter by name as you type: matches any part of the name and ignores upper and lower case.
- **F5** Filter to the albums that are not yet shared with one chosen person. It combines with the name filter.
- **F6** "Select all" selects the albums that match the current filters, not the hidden ones. **[assumed]**
- **F7** Changing a filter keeps the existing selection. The number of selected albums is always visible, including how many are hidden by the filters. **[assumed]**

### Users and role

- **F8** Pick one or more Immich users. The owner is not offered.
- **F9** Pick one role for the operation: viewer (default) or editor.

### Preview

- **F10** Before applying, show one row per album. In it, each chosen user has one of these outcomes:

| Current state | Preview says | Action |
|---|---|---|
| Not shared with this user | Will share as viewer/editor | Share |
| Already shared, same role | No change | Skip |
| Viewer, and editor was picked | Will change from viewer to editor | Change role |
| Editor, and viewer was picked | Will change from editor to viewer, marked as a reduction **[assumed]** | Change role **[assumed]** |

- **F11** Show totals: albums that will change, new shares, role changes, reductions, and skipped entries.
- **F12** Say how many notifications the run will cause. Immich notifies a person once per newly shared album, so sharing 500 albums with 5 people creates 2,500 notifications, and may send as many emails (see section 7). Role changes do not notify anyone.
- **F13** Nothing is written to Immich until the user presses Apply. Apply is disabled when nothing would change.

### Apply and result

- **F14** Show a result per album, and per user within it: shared, role changed, skipped or failed. A failure includes a readable reason.
- **F15** One failed album does not stop the rest.
- **F16** Applying the same selection again is safe: entries that already have the chosen role are left alone.
- **F17** After a run, failed albums can be retried without selecting them again. **[assumed]**
- **F18** The album list shows the new state after a run.

## 6. Non-functional requirements

- **N1 Secrets.** The Immich URL and API key come from environment variables. The key never reaches the browser, the logs or Git. This repository is public, so a committed key must be treated as leaked and replaced.
- **N2 Least privilege.** The key has only these permissions: `album.read`, `user.read`, `albumUser.create`, `albumUser.update`.
- **N3 Access.** Anyone who can use the app acts as Tibor on the albums, so it sits behind Cloudflare Access with Google login, and only Tibor's account is allowed. The Access application is created before the public hostname, so the app is never open to the internet. The app itself has no login code.
- **N4 Cross-site requests.** Another website open in the same browser must not be able to trigger a share. The backend allows no cross-origin calls and accepts changes only as JSON.
- **N5 Scale.** Comfortable with about 500 albums and 5 users. Requests to Immich run a few at a time, not all at once, because the server is a Raspberry Pi.
- **N6 Startup.** Missing or invalid configuration stops the app at start with a clear message.
- **N7 No database.** Immich is the only source of truth. The app stores nothing.
- **N8 Packaging.** One arm64 container that serves both the API and the web page, so that it can run on the home k3s cluster through the HomeLabArgoCD repository.
- **N9 Quality.** `cargo fmt`, `cargo clippy -- -D warnings` and `cargo test` pass before each pull request. Tests use a fake Immich server and never the real one.

## 7. What Immich offers

Checked against the OpenAPI file and the server source of Immich v4.0.0, the version set in HomeLabArgoCD. Not yet tried against a running server.

| Need | Call | Permission |
|---|---|---|
| Owned albums | `GET /api/albums?isOwned=true` | `album.read` |
| Users | `GET /api/users` | `user.read` |
| Share one album with several users | `PUT /api/albums/{id}/users` | `albumUser.create` |
| Change one user's role on one album | `PUT /api/albums/{id}/user/{userId}` | `albumUser.update` |

Facts that shape the design:

- There is no call for several albums. New shares need one request per album, and role changes need one request per album and user.
- When `role` is left out, Immich uses **editor**. The app must always send the role.
- The share call silently skips a user who already has access and keeps their old role, and it still succeeds. So the app must spot existing shares itself and use the role call for them.
- Users in one request are added one after another. If one is invalid, the earlier ones may already have been added. After a failure the app must read the album again instead of assuming that nothing changed.
- The first entry in `albumUsers` is always the owner.
- Each new share creates an in-app notification for the recipient. Immich also sends an email if the server has email set up and the recipient has not turned those emails off. The share call has no option to prevent this. A role change does not notify.
- If the Immich setting that makes users visible to each other is off, a key that does not belong to an admin sees only its own user in the user list.

## 8. Technical frame

- **Backend:** Rust. It holds the API key, talks to Immich, and gives the frontend a small JSON API.
- **Frontend:** React. It talks only to our backend, never to Immich.
- **Preview logic:** a plain Rust function that takes albums, users and a role and returns the planned changes. It needs no network, so it is easy to test.

The libraries and the JSON API are chosen in the first implementation steps and explained there.

## 9. Open questions

1. **Does the chosen role also reduce existing access?** The draft says yes: the chosen role always wins, so picking viewer turns an existing editor into a viewer. The preview marks these reductions.

## 10. Done when

- Tibor can share a filtered selection of albums with at least two users in one run, and Immich shows the right users and roles.
- The preview matched what happened.
- A run with one failing album finishes the others and names the failed one.
- Users who already had access end up with the chosen role.
- Running the same operation again changes nothing.
- The app runs on the home cluster behind Cloudflare Access, and only Tibor can open it.

## 11. Later, only if wanted

Bulk unshare, rename and delete. Each one needs its own extra API key permission. Unshare and delete also need a stronger confirmation step.
