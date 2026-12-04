# Server: rooms/meetings feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `rooms/meetings` as listed in **Layout** → Features in `rooms`, with its tables from **Table ownership**. User stories 35–40. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. User story 40 must hold.

## Comments

Merged as server `42c402a`. Created rooms context; lib.rs mounts social::routes().merge(rooms::routes()) under /social. Temporary pub(crate) re-exports in social/mod.rs (user_avatar_url, hash/verify_group_password, user_search_pattern, validated_user_search_query, GroupAccessPolicy) to drop in 06/09.
