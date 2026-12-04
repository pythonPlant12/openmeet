# Server: admin keeps only the gate, admin-me, and overview, and mounts feature admin routes

Status: resolved
Blocked by: 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Layout → `admin`. Server commit 7.

## Comments

From 06: admin/mod.rs doc comment already says features mount their own admin routes; adjust if needed. Leftovers to consider: auth refresh deletes refresh tokens inline (could use auth::services::end_sessions); `escape_like` in users/admin.rs duplicates `user_search_pattern`. Remove transitional `extract_user_id`, `ApiError`<->tuple conversions, and remaining social/mod.rs bridges once unused.

From 09: admin still uses the temporary `(StatusCode, String)` conversions in common/errors.rs; `extract_user_id` already removed.

Merged as server `3b9c635`. admin = mod/routes/handlers/serializers only; gate is the AdminUser extractor in auth.
