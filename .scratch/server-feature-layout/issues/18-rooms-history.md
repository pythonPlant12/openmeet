# Server: rooms/history feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `rooms/history` as listed in **Layout** → Features in `rooms`, with its tables from **Table ownership**. User stories 35–40. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

Merged as server `d5fab6c`. Bridges left in social/mod.rs: missed_call_sql (17), UserStatus (06).
