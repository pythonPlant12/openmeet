# Server: social/notifications feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/notifications` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

From 05: move `create_notification` and the new `delete_unread_notifications` into `notifications/services.rs`.

Merged as server `7a1b926`. Rebased onto 001b6a8 by orchestrator; gates rerun in a private target dir. Unauthenticated malformed-id requests now get 401 instead of 400.
