# 14: Guests in the meeting chat, and removal of the signaling chat

**What to build:** A guest in a meeting can read and send in the meeting chat while connected. The signaling join gives the guest access limited to that one meeting chat (read, send, upload, mark read), which ends when they leave. Guest messages show the guest's display name and have no account. With guests covered, the old chat over signaling is removed from the server and client in the same change.

**Blocked by:** 13 (Meeting chat for signed-in participants)

**Status:** resolved

- [x] A connected guest gets access limited to the meeting chat of their room only
- [x] The access ends when the guest leaves, and it allows no other endpoint or conversation
- [x] A guest can read earlier messages, send, upload, and mark read in the meeting chat
- [x] Guest messages store and show the guest's display name, with no account
- [x] The signaling chat messages, their server handling, and the old client panel state are removed on both sides
- [x] Security review: no new token, CORS, room-join, or TURN exposure
- [x] E2E: a guest reads and sends in a meeting chat and loses access after leaving

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Security review findings fixed: per-room and per-pass message budgets, guest upload byte caps, coalesced `MeetingChatChanged`, guest marker in reply quotes and shared media, in-transaction re-check of the guest pass, pass revoke only after the signaling recv task stops.
- Guests cannot react or use `/giphy`: the guest credential allows only read, send, upload, and mark read in the meeting chat.
- A meeting chat first created by a guest records the deleted-user placeholder as creator (not an owner).
- Guest read progress is kept in memory only (per guest pass) and is lost when the guest leaves.
- Resolved on nikita/workspace-polish: client 03b331a, server 9cb3b9f
