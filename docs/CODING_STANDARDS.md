# OpenMeet Coding Standards

These standards cover `openmeet-server`. The client, admin panel, and native app get their own sections when they are restructured.

> **Status:** The server layout below was agreed on 2026-11-29. The migration is in progress, so code that has not moved yet does not follow it. Every new feature and every file you touch must follow it.

## Server layout

### Top-level modules

```
src/
  main.rs, lib.rs   process entry, router assembly, AppState
  schema.rs         Diesel-generated schema for every table (stays global)
  common/           HTTP plumbing shared by every feature: errors.rs, http.rs
  db/               connection pool
  storage/          object storage for avatars and attachments (ObjectStorage trait and RustFS implementation)
  email/            outgoing email: templates from templates/email/, the delivery queue, transports (SMTP)
  auth/             sign-in (password and Google), tokens, JWT, email verification, password reset, the
                    CurrentUser and AdminUser extractors; permissions/ (roles)
  social/           the messenger: users, presence, friends, conversations, groups, messages, ...
  rooms/            meetings/, calls/, history/ (HTTP side of rooms; media flows in sfu/)
  admin/            the admin permission gate, /admin/me, overview; mounts every feature's admin.rs
  sfu/              media routing (own layout, not a feature folder)
  signaling/        WebSocket signaling (own layout, not a feature folder)
```

`sfu/` and `signaling/` are real-time infrastructure without REST resources. They keep their own layout and are restructured separately.

### Feature folders

Every feature is a folder. A context (`social/`, `rooms/`, `auth/`) is a folder of features. A feature can contain nested features, for example `social/groups/invitations/`.

A file exists only when the feature needs it. When a file plays one of these roles, it always has this name:

| File | Django equivalent | Contents |
|---|---|---|
| `mod.rs` | `__init__.py` | `mod` declarations and re-exports only. No logic. |
| `routes.rs` | `urls.py` | One `routes()` function returning `Router<AppState>`. Nothing else. |
| `handlers.rs` | `views.py` | Axum handler functions. |
| `serializers.rs` | `serializers.py` | serde request, response, and query structs. |
| `models.rs` | `models.py` | Diesel `Queryable`/`Insertable` row structs only. |
| `services.rs` | (none) | Logic and queries that **other** features call. The feature's public API. |
| `admin.rs` | `admin.py` | The admin API for this feature, mounted by `admin/`. |
| `extractors.rs` | (none) | Axum extractors that the feature provides to others. Only `auth/` has one. It holds `CurrentUser` and `AdminUser`, because only `auth` constructs them. |

Other files are allowed only for non-HTTP concerns, named by noun, for example `link_previews/fetcher.rs` or `groups/validation.rs`.

Do not add `services.rs` only to make handlers thin. Handlers keep their own queries. Logic moves to `services.rs` when a second feature needs it.

A response type that more than one feature returns lives in the owning feature's `services.rs`, not in its private `serializers.rs`. For example, `ConversationResponse` is in `social/conversations/services.rs`, because groups and group invitations also return it. `MessageAttachmentResponse` in `social/messages/services.rs` and `LiveCallResponse` in `rooms/calls/services.rs` follow the same rule. HTTP helpers that more than one feature uses go there too, for example the avatar query, response, and upload in `social/users/services.rs`.

**Size rule:** when a feature's `handlers.rs` grows past about 800 lines, split the feature into nested features, or move its non-HTTP rules into a noun file.

Module names use the glossary terms in `GLOSSARY.md`, for example `rooms/calls`, not `call_sessions`. Database table names and URLs do not change when a module is renamed.

## Feature boundaries

The compiler enforces the boundaries through visibility. Every feature's `mod.rs` follows this template:

```rust
// social/friends/mod.rs
mod admin;          // only if the feature has an admin API
mod handlers;
mod routes;
mod serializers;
pub(crate) mod models;
pub(crate) mod services;

pub(crate) use admin::admin_routes;
pub(crate) use routes::routes;
```

| Item | Visibility | Who can use it |
|---|---|---|
| `routes()` in `routes.rs` | `pub(crate)`, re-exported from `mod.rs` | the parent context's `routes.rs` |
| `admin_routes()` in `admin.rs` | `pub(crate)`, re-exported from `mod.rs` | `admin/routes.rs` |
| handler functions | `pub(super)` | the feature's own `routes.rs` |
| serializer structs | `pub(super)` | the feature's own handlers |
| model structs | `pub(crate)` | any feature |
| service functions | `pub(crate)` | any feature |

`routes()` must be `pub(crate)`, not `pub(super)`. Inside `routes.rs`, `super` is the feature itself, and Rust cannot re-export an item wider than its own visibility.

The compiler enforces these rules only while every `mod.rs` keeps the template. `tests/feature_layout.rs`, which runs in `cargo test` and in CI, checks the template for every feature under `auth/`, `social/`, `rooms/`, and `admin/`:

- `mod.rs` has no logic.
- `handlers`, `serializers`, `routes`, and `admin` are not `pub`.
- `routes.rs` holds only `routes()`.
- Every file name is one of the roles above or is listed as an exception in the test.

This gives three rules, and the first two are compile errors when broken:

1. A feature imports only another feature's `models` and `services`. Never its handlers, serializers, or routes.
2. A handler is reachable only through its own feature's `routes.rs`.
3. A context's `routes.rs` is the only place that mounts that context's features. `lib.rs` mounts only contexts.

### Checklist for a new or moved feature

- [ ] The folder name is a glossary term.
- [ ] `mod.rs` matches the template: private `handlers`, `routes`, `serializers`, `admin`; `pub(crate)` `models` and `services`; no logic.
- [ ] `routes.rs` contains only `routes()`.
- [ ] Nothing outside the feature imports its `handlers`, `serializers`, or `routes` modules.
- [ ] Unit tests are inline (`#[cfg(test)] mod tests`) at the bottom of the file they test.
- [ ] `cargo check` and `cargo test` pass.

## Table ownership

Each table has exactly one owning feature. The owner's `models.rs` holds the row structs, and other features import them from there.

- Any feature may read or join any table.
- Only the owner inserts, updates, or deletes rows. Other features call the owner's `services`.
- Exception: `social/users` writes the profile columns of `users`.
- An operation that spans features, such as account deletion, is a coordinator. In one transaction it calls each owner's service, for example `services::delete_user_data(conn, user_id)`.

Diesel's `schema.rs` stays global, so the compiler does not enforce these rules. Review enforces them.

| Owner | Tables |
|---|---|
| `auth` | `users`, `refresh_tokens`, `user_identities`, `email_tokens` |
| `auth/permissions` | `roles`, `permissions`, `role_permissions` |
| `social/presence` | `user_presence` |
| `social/friends` | `friendships` |
| `social/conversations` | `conversations`, `conversation_members`, `conversation_read_states`, `conversation_guest_read_states`, `conversation_hidden_states`, `conversation_pins`, `direct_message_requests` |
| `social/groups/invitations` | `group_invitations` |
| `social/messages` | `conversation_messages`, `conversation_message_attachments`, `message_reactions`, `meeting_message_recipients`, `message_edit_unreads` |
| `social/notifications` | `notifications` |
| `social/segments` | `chat_segments`, `chat_segment_conversations` |
| `rooms/calls` | `call_sessions`, `call_session_members`, `revoked_sfu_rooms` |
| `rooms/meetings` | `meeting_rooms`, `meeting_room_invitations` |
| `rooms/history` | `meeting_sessions`, `meeting_participants`, `call_read_states` |

A new table needs a row here, in the same change as its migration.

## Authentication in handlers

Handlers take the signed-in user as an extractor. They do not call `extract_user_id` themselves.

```rust
// Before
pub async fn delete_friendship(
    State(state): State<AppState>,
    headers: HeaderMap,
    Path(friendship_id): Path<Uuid>,
) -> EmptyResult {
    let user_id = extract_user_id(&state.jwt, &headers)?;
    let mut conn = state.pool.get().await.map_err(internal_error)?;
    // ...
}

// After
pub(super) async fn delete_friendship(
    State(state): State<AppState>,
    user: CurrentUser,
    Path(friendship_id): Path<Uuid>,
) -> ApiResult<StatusCode> {
    let mut conn = state.pool.get().await?;
    // ... use user.id
}
```

Admin handlers take `AdminUser`, which already checks `admin.access`. A handler that needs a further permission checks it in one line:

```rust
// Before
pub(super) async fn delete_role(
    State(state): State<AppState>,
    headers: HeaderMap,
    Path(name): Path<String>,
) -> Result<StatusCode, (StatusCode, String)> {
    let (admin, mut conn) = authorize(&state, &headers, Some(Permission::AdminRolesManage)).await?;
    // ...
}

// After
pub(super) async fn delete_role(
    State(state): State<AppState>,
    admin: AdminUser,
    Path(name): Path<String>,
) -> ApiResult<StatusCode> {
    admin.require(Permission::AdminRolesManage)?;
    let mut conn = state.pool.get().await?;
    // ...
}
```

A missing or invalid token still returns `401` with the same body, and a missing permission still returns `403`.

### Authorization in services

`CurrentUser` and `AdminUser` have private fields. Only `auth` constructs them: the extractors and, for signaling, `authenticate(token)`. A function that takes one therefore has compile-time proof that authentication ran. Tests build them through a `#[cfg(test)]` constructor.

- **An operation on behalf of a person** takes `&CurrentUser` or `&AdminUser` and checks its own permissions and rules, so no caller can skip them:

  ```rust
  pub(crate) async fn close_room(conn: &mut AsyncPgConnection, admin: &AdminUser, room_id: &str) -> ApiResult<()> {
      admin.require(Permission::AdminRoomsManage)?;
      // ...
  }
  ```

- **A building block** for another feature's operation, such as `delete_user_data(conn, user_id)`, takes plain IDs and trusts its caller. Its doc comment says that the caller has already authorized.

Do not inject a permission-checker trait. Add a trait only when a second real implementation exists, as with `ObjectStorage` (RustFS and a test fake) and `RoomRepository`.

## Errors

Handlers return `ApiResult<T>` from `common/errors.rs`, which is `Result<T, ApiError>`. Do not declare a local `ApiResult`, `EmptyResult`, or `internal_error`.

- `ApiError` converts from Diesel and pool errors, so `?` works without `.map_err(internal_error)`. These conversions log the error and return `500`.
- A handler that gives `NotFound` a specific meaning maps it explicitly, for example `.map_err(ApiError::when_not_found("Friendship not found"))`. A write that a unique constraint can reject uses `ApiError::when_unique_violation(message)`, which returns `409`. Every other Diesel error still becomes the shared `500`.
- The response body is plain text, the same contract the clients read today. A structured error body is part of the API redesign in `docs/API_DESIGN.md`.
- Every response carries an `x-request-id` header, and CORS exposes it. Every request runs inside a tracing span with the request ID, the method, and the matched route, for example `DELETE /social/friends/{id}`. `ApiError` logs inside that span, so a log line shows which route failed and can be found by the ID the client saw.
- Do not put Rust module names in responses. Modules move during refactors, and their names expose internals. The route and, later, the error code identify a failure.

## Configuration

- Third-party endpoints come from env as complete URLs, for example `GIPHY_SEARCH_URL` and `GIPHY_MEDIA_URL`. Do not hardcode them as constants.
- Internal API paths may be built as `BASE_URL + "/route"`.
- A feature whose env value is missing fails closed with a clear status, as GIF search returns `503 GIF search is not configured`. Required process configuration fails at startup.
- Each default exists in one place. Do not copy a fallback value into a second file.
