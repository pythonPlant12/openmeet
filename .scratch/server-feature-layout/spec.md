# Spec: Server feature layout

**Status:** ready-for-agent

## Problem Statement

As the developer of OpenMeet, I can't predict where server code lives or what a file is called. Routes are declared four different ways. Auth has a routes file. The social router sits in a file named "handlers", next to about 25 handlers. Admin routes sit beside the admin permission gate. Every other social file declares its own router next to its handlers. One social models file of about 1,000 lines mixes database rows with request and response types for every social feature. The conversations file has grown to about 2,700 lines, and the social handlers file to about 1,600, because features call each other's private helpers with no boundary.

Every handler repeats the same lines: it reads the signed-in user from the headers by hand and maps errors with a local helper. That helper is copied into 11 files, and the copies write different text for the same failure. When a request fails, the logs don't say which route failed, and the frontend can't point anyone to the failing request.

The words in the code don't match the product either. The glossary defines a call as a kind of meeting, but a call can't be joined by its link. The code says "call session" and "meeting session", which the glossary tells us to avoid. Two features replaced long ago are still served: friend-call invitations and the old meeting history. Nothing creates the first anymore, and nothing reads the second.

Third-party endpoints, such as Giphy, are hardcoded as constants instead of coming from configuration.

## Solution

The server is organized by feature, as Django organizes apps:

- The contexts are `auth`, `social`, and `rooms`, plus `admin`. Shared HTTP plumbing goes in `common`, with `db` and `storage` beside it.
- Each feature is a folder with fixed file roles: routes, handlers, serializers, models, services, and admin.
- Rust visibility enforces the feature boundaries, so one feature can't call another feature's handlers.
- Each table has one owning feature, and only that feature writes the table.
- Handlers receive the signed-in user from extractors. Errors go through one shared error type.
- Every request is traced with its route and a request ID, which every response returns in a header.
- Module names follow the glossary: a **Room** is where people meet, and **Meetings** and **Calls** are two different kinds of room. **Meeting history** records each time a room was live.
- The two legacy features are deleted.
- The Giphy endpoints come from env.

Everything else the clients see stays the same: every URL, JSON shape, and status code, apart from the deleted legacy endpoints. The client, the admin panel, and the native app keep working without changes, except for removing their legacy calls and reading the API base URL from one place.

## User Stories

### Finding and reading code

1. As a server developer, I want every feature in its own folder, so that I can find all the code for friends, groups, or calls in one place.
2. As a server developer, I want the same file name for the same role in every feature, so that I know where to find the routes, handlers, serializers, models, services, and admin API of any feature without searching.
3. As a server developer, I want each feature's routes file to hold only its router, so that I can see a feature's whole URL surface at a glance, as with Django's urls file.
4. As a server developer, I want database rows separate from request and response types, so that a schema change and an API change don't collide in one file.
5. As a server developer, I want the folder names to be glossary terms, so that code and product talk use the same words.
6. As a server developer, I want the top-level layout to show the contexts (auth, social, rooms, admin), so that I see the shape of the system before I open any file.
7. As a server developer, I want a feature with large handlers to split into nested features, so that no file grows back to thousands of lines.
8. As a server developer, I want a feature's module file to only declare and re-export, so that there is no hidden logic in a place nobody reads.
9. As a new contributor, I want written coding standards and an ADR that explains why the layout is like this, so that I don't "fix" a deliberate rule.

### Feature boundaries

10. As a server developer, I want the compiler to reject a call from one feature into another feature's handlers or serializers, so that boundaries hold without depending on review.
11. As a server developer, I want each feature to expose only its models and services to the rest of the crate, so that its public API is small and explicit.
12. As a server developer, I want a services file only where another feature needs the logic, so that I don't write empty layers.
13. As a server developer, I want each table to have exactly one owning feature, so that I know which code may write it.
14. As a server developer, I want any feature to be able to read or join any table, so that queries across features stay simple.
15. As a server developer, I want writes to another feature's table to go through that feature's services, so that its rules are applied in one place.
16. As a server developer, I want account deletion to coordinate each owner's cleanup in one transaction, so that deleting an account stays atomic but each owner deletes its own data.
17. As a server developer, I want a test that fails when a feature's module file breaks the visibility template, so that one `pub` keyword can't quietly remove a boundary.
18. As a server developer, I want a new table's owner recorded with its migration, so that the ownership map never goes stale.

### Authentication and authorization

19. As a server developer, I want handlers to receive the signed-in user as an extractor, so that I don't repeat token parsing in every handler.
20. As a server developer, I want a handler that requires sign-in to be impossible to write without the extractor, so that I can't forget the auth check.
21. As a server developer, I want admin handlers to receive an admin extractor that already checked admin access, so that each handler only states the extra permission it needs.
22. As a server developer, I want the signed-in user and admin values to be constructible only by the auth context, so that a service taking one has compile-time proof that authentication ran.
23. As a server developer, I want services that act on behalf of a person to check their own permissions, so that no caller can skip the check.
24. As a server developer, I want building-block services to take plain IDs and say in their doc comment that the caller authorized, so that it is clear which functions trust their caller.
25. As a signed-in user, I want the same 401 when my token is missing or expired, so that the client's refresh flow keeps working.
26. As an admin, I want the same 403 when I lack a permission, so that the admin panel behaves as before.
27. As an admin, I want admin endpoints to stay under the same URLs, so that the admin panel needs no changes.

### Errors and tracing

28. As a server developer, I want one shared error type and result alias, so that I stop copying error helpers into every file.
29. As a server developer, I want database and pool errors to convert automatically, so that `?` works in handlers without a mapping call.
30. As a server developer, I want a not-found with a specific meaning to stay an explicit choice, so that messages like "Friendship not found" are kept.
31. As a frontend developer, I want every 500 to have the same body text, so that the error copy the user sees is consistent.
32. As a frontend developer, I want every response to carry a request ID header that I can read cross-origin, so that I can log it or show it when something fails.
33. As an operator, I want every server log line during a request to carry the request ID, method, and matched route, so that I can find which route failed from a user's report.
34. As an operator, I want internal module names kept out of responses, so that refactors don't change what clients see and internals aren't exposed.

### Vocabulary and rooms

35. As a server developer, I want the rooms context split into meetings, calls, and history, so that link-joined meetings, conversation calls, and their shared history each have one home.
36. As a server developer, I want meeting access rules, room invitations, and the admission check used by signaling in the meetings feature, so that everything about who may enter a meeting is together.
37. As a server developer, I want ringing, answering, declining, cancelling, call members, and SFU room authorization in the calls feature, so that a call's whole lifecycle is together.
38. As a server developer, I want the history feature to own the meeting history recorded by the SFU, so that both meetings and calls are recorded the same way.
39. As a signed-in user, I want a call's link to keep letting in only the conversation's members, so that the restructure doesn't open calls to outsiders.
40. As a signed-in user, I want a meeting link to keep working for anyone the owner's access rules allow, so that shared meeting links don't break.

### Legacy removal

41. As a server developer, I want the dead friend-call invitations deleted with their table, so that nobody maintains a flow no client can start.
42. As a server developer, I want the write-only old meeting history deleted with its table, so that nothing writes data nobody reads.
43. As a signed-in user, I want the client to stop polling for friend-call invitations, so that the app makes one fewer pointless request on every check.
44. As a signed-in user, I want the call screen to stop writing old meeting history when I join, so that joining makes one fewer pointless request.
45. As a signed-in user, I want incoming calls from conversations to keep ringing exactly as before, so that removing the legacy flow doesn't change calls I use.

### Configuration

46. As an operator, I want the Giphy search and media endpoints to come from env as complete URLs, so that third-party endpoints aren't hardcoded.
47. As an operator, I want GIF search to answer "not configured" when either URL or the key is missing, so that a missing value fails closed rather than calling an unknown address.
48. As an operator, I want the Giphy variables in the env examples and both Compose files, so that dev and production set them the same way.
49. As a server developer, I want the CORS default origin list to exist once, so that the two copies can't drift.
50. As a frontend developer, I want the client to read the API base URL from one module, so that its fallback isn't copied into three services.

### Delivery

51. As the maintainer, I want every commit to compile and pass its tests, so that I can bisect and review the restructure feature by feature.
52. As the maintainer, I want to review the pattern after the foundation and the first feature, so that a wrong pattern isn't repeated about 15 times.
53. As the maintainer, I want the same branch name in the root, the server, and the client, so that the change is easy to follow across submodules.

## Implementation Decisions

### Layout

- **Contexts and modules:** `common` (shared error type and HTTP helpers), `db` (connection pool), `storage` (avatar storage trait and RustFS implementation), `auth` (sign-in, tokens, JWT, extractors) with a nested `permissions` feature (roles and permissions), `social`, `rooms`, and `admin`. `sfu` and `signaling` keep their current layout. The Diesel schema and the migrations directory stay global.
- **Features in `social`:** users (search, profiles, own profile, user avatars with thumbnails, account deletion, and the admin user-management API), presence, friends, conversations (list, direct conversations, direct-message requests, read/unread/hide, shared media), groups (groups, members and roles, access policy, codes, group avatars) with a nested invitations feature, messages (messages, reactions, attachments, voice messages), link_previews, gifs, notifications, badges, and events (the live-update hub and its WebSocket handler).
- **Features in `rooms`:**
  - meetings: meeting access rules, room invitations, the admission check that signaling uses, and the admin live-rooms API
  - calls: start, get, respond, cancel, incoming calls, call members, SFU room authorization, incoming-call alerts
  - history: the recorder fed by the SFU, the history list, read/unread, room summary, and room presence
- **`admin`** keeps only the permission gate, the admin-me endpoint, and the overview. It mounts every feature's admin routes.
- **File roles:**

  | File | Contents |
  |---|---|
  | module file | declarations and re-exports only |
  | routes | one router function, nothing else |
  | handlers | Axum handlers |
  | serializers | serde request, response, and query types |
  | models | Diesel rows only |
  | services | logic other features call |
  | admin | the feature's admin API |
  | extractors | Axum extractors, in auth and admin only |

  Other files are allowed only for non-HTTP concerns, named by noun. A feature splits into nested features once its handlers pass about 800 lines.
- **Visibility:**
  - The handlers, routes, serializers, and admin modules are private to the feature. The models and services modules are crate-visible.
  - The router function and the admin router function are crate-visible and re-exported from the feature's module file. A function narrower than crate scope can't be re-exported past its own visibility.
  - Handlers and serializers are visible only to the feature and its nested features.
  - Each context's routes file is the only place that mounts its features. The crate root mounts only contexts.
- **Router assembly:** URL paths must be exactly the same as today. Context routers combine feature routers so that every current method and path still resolves. Because the URLs mirror the old module layout, the code layout and URL layout may differ.

### Table ownership

| Owner | Tables |
|---|---|
| auth | users, refresh_tokens |
| auth/permissions | roles, permissions, role_permissions |
| social/presence | user_presence |
| social/friends | friendships |
| social/conversations | conversations, conversation_members, conversation_read_states, conversation_hidden_states, direct_message_requests |
| social/groups/invitations | group_invitations |
| social/messages | conversation_messages, conversation_message_attachments, message_reactions |
| social/notifications | notifications |
| rooms/calls | call_sessions, call_session_members, revoked_sfu_rooms |
| rooms/meetings | meeting_rooms, meeting_room_invitations |
| rooms/history | meeting_sessions, meeting_participants, call_read_states |

- Only the owner inserts, updates, or deletes. Reads and joins are allowed from any feature.
- Exception: `social/users` writes the profile columns of `users`.
- Account deletion becomes a coordinator that calls each owner's delete-user-data service inside one transaction.

### Authentication and authorization

- A **signed-in user extractor** replaces manual token parsing. It rejects with the current 401 status and body.
- An **admin extractor** checks admin access and loads the role and its permissions. It exposes a `require(permission)` check that returns the current 403. An admin request now takes two pool connections instead of one, which is accepted.
- Both types have private fields, and only the auth context constructs them: the extractors and, for signaling, a token-authentication function. Tests use a test-only constructor.
- An operation on behalf of a person takes one of these types and checks its own permissions and rules. A building-block service takes plain IDs and documents that its caller authorized.
- There is no injected permission-checker trait. Traits are added only when a second implementation exists, as with avatar storage and the room repository.

### Errors and tracing

- One shared error type, with a result alias, replaces the 11 local error helpers and result aliases.
  - It converts from Diesel and pool errors. Those conversions log and return 500 with the body "Internal server error". Today some modules return "Request failed" instead; accepted.
  - A not-found with a specific meaning is mapped explicitly and keeps its current message.
  - Bodies stay plain text.
- A request-ID layer adds an `x-request-id` header to every response, and CORS exposes the header.
- A tracing span around every request records the request ID, the method, and the matched route. Error logs are written inside that span.
- Module names never appear in responses.

### Legacy removal

- Removed from the server: the friend-call invitation endpoints (create, list incoming, respond) and the old meeting history endpoints (list, record, delete).
- A new migration drops the `call_invitations` and `meeting_history` tables. Its down migration recreates them.
- Removed from the client: the legacy invitation polling and response handling in the app shell, the old meeting-history write when joining a room, and the matching API client methods and types.
- Any admin overview figures that read these tables are removed.

### Configuration

- `GIPHY_SEARCH_URL` and `GIPHY_MEDIA_URL` are read from env as complete URLs, with no code default. A missing URL or key returns 503 "GIF search is not configured". The gifs module doc comment changes: the endpoints are now operator-configured, and users still can't direct them.
- Both variables are added to the server env example, the root env example, and both Compose files.
- The CORS default origin list exists once.
- The client reads its API base URL and its fallback from one module, which the auth, social, and social-events services share.

### Delivery

- **Branch:** `nikita/server-feature-layout`.
  - Server: created from `nikita/rust-1.100-deps`. Its pending dependency updates become the first commit, and the maintainer approves that message first.
  - Client: created from `master`.
  - Root: created from `nikita/audio-msg-video`.
  - Unrelated uncommitted work stays out of every commit: the root's staged native-GPUI submodule and the client's env files.
- **Server commit order:**
  1. dependency updates
  2. legacy removal
  3. common, tracing, db, and storage
  4. auth with extractors
  5. one commit per social feature
  6. one commit per rooms feature
  7. admin mounting
  8. the layout test
- **Client commits:** legacy removal, then the single API base URL.
- **Root commits:** docs, then the Giphy env, then the submodule pointers.
- **Checkpoint:** stop for review after server commits 1–4 plus the friends feature.
- No commit carries AI attribution. Nothing is pushed and no PR is opened without asking.

## Testing Decisions

- **A good test here checks behavior a client can observe:** the status code, the body, and the headers for a method and path. It doesn't check which module or function handled the request. This is a restructure, so the main risk is a route that silently disappears, loses its auth check, or changes its response. Tests must stay valid however the code is arranged inside.
- **The main seam is the HTTP router.** A new router contract test builds the real application router with a test application state:
  - a lazily connecting pool pointed at an unreachable database
  - the in-memory room repository
  - a fake avatar storage
  - an uninstalled Prometheus handle
  - real event hub and recorder instances

  It sends requests through the router in-process, with no network and no database. It checks:
  - every current method and path still resolves; unauthenticated requests get 401, not 404 or 405
  - public routes keep their public behavior
  - the deleted legacy routes now return 404
  - admin routes return 401 without a token
  - every response, including errors, has an `x-request-id` header, and CORS exposes it
  - an authenticated request that reaches the unreachable database returns 500 with the body "Internal server error"

  Because it needs no database, it runs in the existing CI `cargo test` job. It is added in the foundation commits, before features move, so every later move is checked against the same route table.
- **The second seam is a static layout test.** It walks every feature folder under auth, social, rooms, and admin, and checks:
  - module files have no logic
  - handlers, serializers, routes, and admin are not public
  - routes files hold only the router
  - file names come from the allowed roles or a listed exception

  It is added last, when every feature has moved.
- **Existing inline unit tests move with their code, unchanged.** Examples: validation and pattern tests in the social modules, ETag matching, link-preview URL safety, event-hub publishing, CORS origin parsing, the room repository, and the packet buffer. They are prior art for the pure-function style.
- **Existing end-to-end tests are the final check** in the running dev stack: action menus, live call, and the two-browser multi-participant media spec. A browser smoke test also covers login, friends, a direct chat, a group with an invitation, a GIF search, a link preview, an avatar upload, a call between two browsers, a meeting by link, and the admin panel's users, roles, and live-rooms pages.
- **Gates:**
  - After every server commit: `cargo check` and `cargo test`.
  - After every client commit: type-check, lint, and unit tests.
  - At the end: the client and admin builds.
  - Release builds are left to CI.
- **Prior art:** the router contract test has no direct precedent, because no router-level or database-backed server test exists yet. It follows the existing async test style used for the event hub and the room repository.

## Out of Scope

- The API redesign: version prefix, resource-style URLs without verbs, a structured error body with error codes, consistent create and empty status codes, one pagination convention, and the cut-over. It is described separately in the API design document.
- Restructuring the SFU and signaling modules, including their 1,500–1,700-line files.
- Splitting the server into a Cargo workspace.
- Full DDD layering (domain, application, and infrastructure layers; repositories; entities separate from rows).
- Restructuring the client, the admin panel, or the native app beyond the legacy removal and the single API base URL.
- CI and deploy changes. They have their own spec in `ci-test-build-deploy`.
- Assigning machine-readable error codes.

## Further Notes

- **Decisions are recorded in:** the coding standards document, the API design document, ADR 0002 (feature folders with enforced boundaries), and the glossary entries Room, Meeting, Call, and Meeting history.
- **Stale guidance:** the Claude Code notes in the repository instructions point to the old social module paths. They must be updated in the final root commit.
- **No database in CI:** CI has no Postgres service, so database-backed handler tests stay out of scope here. The router contract test is designed to need no database.
