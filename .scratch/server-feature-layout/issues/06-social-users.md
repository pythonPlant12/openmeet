# Server: social/users feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/users` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. Includes user avatars, account deletion (the coordinator that calls each owner's delete-user-data service in one transaction, user story 16), and the admin user-management API.

From 16: drop the temporary `pub(crate)` re-exports in social/mod.rs (user_avatar_url, user_search_pattern, validated_user_search_query) and point rooms/meetings/handlers.rs at social::users::services.

From 18: drop the `UserStatus` bridge in social/mod.rs; repoint rooms/history imports.

## Comments

Merged as server `e130ef2`. Account deletion coordinator now in social/users/deletion.rs.
