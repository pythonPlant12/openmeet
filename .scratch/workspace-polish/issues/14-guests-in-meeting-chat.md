# 14: Guests in the meeting chat, and removal of the signaling chat

**What to build:** A guest in a meeting can read and send in the meeting chat while connected. The signaling join gives the guest access limited to that one meeting chat (read, send, upload, mark read), which ends when they leave. Guest messages show the guest's display name and have no account. With guests covered, the old chat over signaling is removed from the server and client in the same change.

**Blocked by:** 13 (Meeting chat for signed-in participants)

**Status:** ready-for-agent

- [ ] A connected guest gets access limited to the meeting chat of their room only
- [ ] The access ends when the guest leaves, and it allows no other endpoint or conversation
- [ ] A guest can read earlier messages, send, upload, and mark read in the meeting chat
- [ ] Guest messages store and show the guest's display name, with no account
- [ ] The signaling chat messages, their server handling, and the old client panel state are removed on both sides
- [ ] Security review: no new token, CORS, room-join, or TURN exposure
- [ ] E2E: a guest reads and sends in a meeting chat and loses access after leaving

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
