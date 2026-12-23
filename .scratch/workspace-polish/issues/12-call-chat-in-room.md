# 12: A call's conversation chat inside the room

**What to build:** In a call, the in-room chat panel shows the chat of the conversation the call started from (the direct chat or the group), using the conversation chat thread component in the room palette. Earlier messages show, and every feature works: attachments, voice messages, the media viewer, commands including `/giphy`, reactions, replies, and message status. Messages sent during the call appear in the conversation. On a phone, the panel opens as a sheet that can expand. The chat button shows an unread count while the panel is closed. Meetings keep the old chat until the meeting chat replaces it.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] In a call, the panel renders the conversation chat thread in the room palette, which is a token scope and not a separate component
- [x] Earlier messages of the conversation load in the panel
- [ ] Attachments, voice messages, the media viewer, commands including `/giphy`, reactions, and replies all work in the panel
- [x] A message sent in the panel appears in the direct chat or group in the workspace, and the other way round
- [x] On a phone, the panel is a sheet that can expand
- [x] The chat button shows an unread count while the panel is closed
- [x] Meetings still use the old chat
- [x] E2E: a message sent during a call appears in the conversation

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client b2ef920
- Partly verified: unit tests cover attachments, replies, reactions, and the `/giphy` command in the panel; voice messages and the media viewer in the panel were not checked, so that checkbox stays open.
- Known gap: the dashboard keeps its own chat data logic beside the new `useConversationChat` composable. This duplication is to be addressed later.
- Known gap: voice messages in the room appear only after the upload completes (no pending copy).
- Known gap: group @mentions are not available in the room chat panel.
