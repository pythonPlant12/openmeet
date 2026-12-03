# OpenMeet API Design

> **Status:** Proposed, not decided. The API redesign was deferred on 2026-11-29 until after the server restructure in `docs/CODING_STANDARDS.md`. That restructure changes no URLs, JSON shapes, or status codes. Each proposal below needs a decision in the next design session.

## Decided

- **Legacy flows are deleted before the server restructure** (decided 2026-11-29). Friend-call invitations (`/social/calls*`, `call_invitations`) and the write-only meeting history (`/social/meetings*`, `meeting_history`) were replaced by calls from conversations and by the SFU's `MeetingRecorder`. Their endpoints, tables, and client call sites are removed in one commit, so the proposals below do not cover them.

## Current state (2026-11-29)

- **Prefixes:** `/auth/*`, `/admin/*`, `/social/*`, the signaling WebSocket at `/ws`, the live-update WebSocket at `/social/events`, and `/health` and `/metrics` at the root. There is no version prefix.
- **URL names mirror code modules:** `social` is a Rust module, not a resource.
- **Verbs in paths:** for example `/friends/{id}/accept`, `/groups/{id}/join`, `/groups/{id}/leave`, `/{id}/read`, `/{id}/unread`, `/call-sessions/{id}/cancel`, `/groups/code/join`.
- **Several update endpoints per resource:** for example `POST /groups/{id}/policy` beside `PATCH /groups/{id}`.
- **Error bodies are plain text.** The clients read them with `response.text()`. The `500` text differs by module ("Request failed", "Internal server error").
- **Three pagination shapes:** `nextOffset` (group members, group candidates, group search), `before`/`nextBefore` (messages), and none (most lists).
- **nginx** (`deployment/nginx/nginx.conf`) has one `location` for each prefix, plus three regex locations that raise the upload size limit for specific `/social/...` paths.
- **Infrastructure checks:** CI checks `/health` on both hosts after a deploy, and Prometheus scrapes `/metrics`.

## Proposals

### 1. Version prefix

All REST and WebSocket endpoints move under `/api/v1/`:

- `/ws` becomes `/api/v1/signaling`.
- `/social/events` becomes `/api/v1/events`.
- `/health` and `/metrics` stay unversioned at the root. They serve infrastructure and are not part of the API contract.

nginx then needs one `location /api/` and the upload-size exceptions, rewritten for the new paths.

### 2. URLs name resources, not code modules

Drop `social` from URLs: `/api/v1/conversations`, `/api/v1/users/{id}`, `/api/v1/me`. Admin stays as `/api/v1/admin/...` because it has a different audience and its own permission gate. The code layout stays independent of the URL layout.

### 3. URL style

Paths use plural kebab-case nouns and standard HTTP methods, with no verbs. An action becomes a change to a resource or a sub-resource:

| Now | Proposed |
|---|---|
| `POST /friends/{id}/accept` | `PATCH /friend-requests/{id}` `{"status":"accepted"}` |
| `POST /groups/{id}/join` / `leave` | `POST /groups/{id}/members` / `DELETE /groups/{id}/members/me` |
| `POST /conversations/{id}/read` / `unread` | `PUT /conversations/{id}/read-state` `{"unread":false}` |
| `POST /call-sessions/{id}/cancel` | `PATCH /calls/{id}` `{"status":"cancelled"}` |
| `POST /groups/{id}/policy` | `PATCH /groups/{id}` (one update endpoint) |
| `POST /groups/code/join` | `POST /groups/by-code/{code}/members` |
| `POST /presence` | `PUT /me/presence` |

Rejected alternative: Google AIP-style custom methods, for example `POST /groups/{id}:join`.

### 4. Error body

Use RFC 9457 `application/problem+json`, built by the server's `ApiError`:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Group not found",
  "code": "group_not_found",
  "instance": "/api/v1/groups/3f2a.../members",
  "requestId": "01JD..."
}
```

- `code` is a stable snake_case identifier. The frontend branches on `code`, never on `detail`. Codes are assigned during the redesign, not before, so each error site is edited once.
- `instance` is the request path, and `requestId` matches the `x-request-id` header that the restructure already adds.
- Rust module names never appear in the body.

The client and admin error parsing change at the same time.

### 5. Status codes

`201 Created` for every create, `204 No Content` for every empty success, and `200` otherwise. Validation errors stay `400` and are not split into `400` and `422`.

### 6. Cut-over

Old paths get no aliases. Server, client, admin, native, and nginx change on one branch name, and `deploy.sh` deploys them together. Risk: native release builds bundle the client, so installed native builds break. Confirm that no native builds have been given to users before this ships.

## Open questions

- The full endpoint map, reviewed row by row against the feature tree.
- One pagination convention: cursor or offset, the field names, and which lists get paginated.
- How the work is staged into commits and how it is verified, including e2e tests and the admin panel.
