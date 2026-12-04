# Server: social/presence feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/presence` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

From 05: `presence.rs` has its own `accepted_friend_ids`; use `friends::services`.

Merged as server `001b6a8`. Rebased onto 03a6c58 by orchestrator; gates rerun in a private target dir.
