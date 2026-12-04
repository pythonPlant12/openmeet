# Server: social/groups feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/groups` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. Includes the nested `invitations` feature.

## Comments

Open design point (from exploration notes/cross-calls.md): `ConversationResponse`/`conversation_response` is a serializer shared by conversations, groups, and invitations, and `group_avatar_url` makes conversations and groups depend on each other. Decide where these live before parallel moves.

From 05: `conversations.rs` `are_accepted_friends` duplicates `friends::services::are_friends`.

From 16: drop the temporary `pub(crate)` re-exports in social/mod.rs for hash_group_password, verify_group_password, GroupAccessPolicy.

From 08: group code now lives in social/groups.rs; router is `group_and_message_routes()` shared with messages (10). `ConversationError` has a temporary `From<ApiError>`. Import ConversationResponse/group_avatar_url from conversations::services.

From 17 (merged): `delete_group` still inserts `revoked_sfu_rooms` directly; switch to `rooms::calls::services::revoke_sfu_rooms`. SFU helpers and `revoke_group_call_memberships` now live in rooms::calls::services.

From 10 (merged): message routes removed from `group_and_message_routes()` (name now stale; rename). `delete_group` can use `messages::services::attachment_keys_in_conversations` instead of reading attachment keys inline.

Merged as server `c83179a`. Nested groups/members and groups/invitations; social/models.rs emptied and removed; extract_user_id removed.
