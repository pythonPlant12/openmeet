# Server: social/messages feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/messages` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

From 08: message routes are in `group_and_message_routes()` in social/groups.rs (shared with groups, 09). `MessageError` has a temporary `From<ApiError>`. Message writes to conversations go through conversations services already; message/attachment/reaction deletes for account deletion are still inline in users/deletion.rs.

Merged as server `b4f6a51`. Nested messages/attachments feature. Shared serde types in messages::services (MessageAttachmentResponse, VoiceMessageDetails).
