# Server: remove legacy friend-call invitations and old meeting history

Status: resolved
Blocked by: 01
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Section **Legacy removal** (server part), user stories 41, 42, 45. Server commit 2. Includes the new migration that drops `call_invitations` and `meeting_history` (down recreates them) and the admin overview figures that read them.

## Comments

Merged as server `550c1a2`. Migration `20261129000000_drop_legacy_call_invitations_and_meeting_history` not yet applied to a real DB (Docker daemon unresponsive). Router contract test (03) must assert 404 for: POST /social/calls, GET /social/calls/incoming, POST /social/calls/{id}/respond, GET /social/meetings, POST /social/meetings, DELETE /social/meetings/{id}.
