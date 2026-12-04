# Server: common error type, request tracing, db, storage, router contract test

Status: resolved
Blocked by: 02
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Sections **Errors and tracing**, **Layout** (common, db, storage), **Configuration** (single CORS default list), and **Testing Decisions** (router contract test, added here before features move). User stories 28–34, 49. Server commit 3.

## Comments

From 02: assert 404 for POST /social/calls, GET /social/calls/incoming, POST /social/calls/{id}/respond, GET /social/meetings, POST /social/meetings, DELETE /social/meetings/{id}.

Merged as server `533f39c`. Notes for later tickets: add migrated routes to `database_failures_return_the_shared_500_body` in tests/router_contract.rs; remove local `internal_error`/`ApiResult`/`EmptyResult` copies and the temporary `From<(StatusCode, String)>` when the last user is gone.
