# Client: remove legacy invitation polling and old meeting-history write

Status: resolved
Blocked by: none
Repo: openmeet-client

Spec: `.scratch/server-feature-layout/spec.md`

Section **Legacy removal** (client part). User stories 43–45. Client commit 1.

## Comments

Merged as client `9ad6f28`. `AlertCallKind` narrowed to `session`; the server must no longer send `callKind: "invitation"` (check against 02).
