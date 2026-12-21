# 15: Meeting chat from meeting history

**What to build:** A meeting entry in meeting history has an action that opens its meeting chat, read-only, for signed-in people who joined that meeting at least once. When the meeting is live again, they can write in the room as usual.

**Blocked by:** 13 (Meeting chat for signed-in participants)

**Status:** resolved

- [x] Meeting entries in meeting history have an action that opens the meeting chat
- [x] Only signed-in users who joined the meeting at least once can open it
- [x] Outside a live session the meeting chat is read-only, and the server rejects sends
- [x] Attachments and media in it can still be opened
- [x] E2E: the meeting chat opened from meeting history is read-only

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 3539313, server e0c464b
- Read access = in the room now or joined any session of that meeting before; write = in the room only (send, upload, and reactions reject with 403 otherwise). `POST /social/meeting-rooms/{room_id}/chat` now authorizes read, so a history reader can be the first to open it. History readers get no live refresh. Conversation calls keep their conversation's chat, so only meeting entries get the action. History row actions are separate RoundButtons (as in FriendsSidebar), not a RoundButtonGroup; the history dialog shows no status ticks. The first test in `e2e/meeting-chat.spec.ts` now expects read 200 and send 403 after leaving.
