# Server: auth feature with signed-in user and admin extractors

Status: resolved
Blocked by: 03
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Sections **Authentication and authorization** and **Layout** (auth with nested permissions). User stories 19–27. Server commit 4.

## Comments

From 03: auth handlers still return raw `e.to_string()` 500 bodies (13 sites); fix and tighten login/refresh/logout body checks in tests/router_contract.rs. Router contract table sends valid inputs because auth ran after extraction; keep that when the extractor moves auth first.

Merged as server `6605d84`. Roles admin API moved to auth/permissions/admin (mounted from admin/mod.rs). Transitional: `auth::extractors::extract_user_id` and both `ApiError`<->`(StatusCode, String)` conversions; remove once the last feature moves (ticket 19/20). `CurrentUser` test constructor to add when first needed. Duplicate `normalize_nickname` left for social/users (06).
