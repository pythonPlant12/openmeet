# Server: social/link_previews feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/link_previews` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

Merged as server `361b63d`. Unauthenticated requests without a url query now get 401 instead of 400 (extractor first).
