# Server: rooms/calls feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `rooms/calls` as listed in **Layout** → Features in `rooms`, with its tables from **Table ownership**. User stories 35–40. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. User story 39 must hold.

From 14: badges imports `crate::social::call_sessions::missed_call_sql`; update when it moves.

From 18: comment at social/call_sessions.rs:535 names `meetings::record_leave`; point it at the rooms/history recorder. Drop the `missed_call_sql` bridge in social/mod.rs.

From 08: `disconnect_user_from_sfu_rooms` and `revoke_and_close_sfu_rooms` are in social/groups.rs; call-session writes in account deletion are inline in users/deletion.rs.

## Comments

Merged as server `bf09321`. Also moved revoke_group_call_memberships from groups.rs. SFU room authorization SQL unchanged (named const + test).
