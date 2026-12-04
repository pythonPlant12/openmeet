# Server: social/conversations feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/conversations` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. 

## Comments

Open design point (from exploration notes/cross-calls.md): `ConversationResponse`/`conversation_response` is a serializer shared by conversations, groups, and invitations, and `group_avatar_url` makes conversations and groups depend on each other. Decide where these live before parallel moves.

From 05: `conversations.rs` `are_accepted_friends` duplicates `friends::services::are_friends`.

Merged as server `a9a8708`. ConversationResponse/conversation_response/group_avatar_url live in conversations::services (shared serde type, precedent: events). Old conversations.rs renamed to social/groups.rs holding groups + group_and_message_routes() for 09/10.
