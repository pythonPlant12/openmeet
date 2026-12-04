# Server: social/events feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/events` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. The live-update hub and its WebSocket handler.

## Comments

Merged as server `03a6c58`. Hub types now at social::events::services (SocialEventHub re-exported from social).
