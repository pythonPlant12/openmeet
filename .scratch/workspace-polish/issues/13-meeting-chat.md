# 13: Meeting chat for signed-in participants

**What to build:** A meeting has a kept meeting chat. It is a conversation of a new kind linked to the meeting's link, created on first use and reused each time that meeting is live, so participants see earlier messages when they join. It opens in the in-room chat panel with every chat feature and never appears in the conversations list. Signed-in participants can read and send while they are in the room.

**Blocked by:** 12 (A call's conversation chat inside the room)

**Status:** ready-for-agent

- [ ] A meeting chat conversation kind exists, linked to one meeting room and created on first use
- [ ] Every session of the same meeting room reuses the same meeting chat
- [ ] Signed-in participants can read and send in the meeting chat while they are in the room, and cannot otherwise
- [ ] The panel in a meeting shows the meeting chat with every chat feature
- [ ] Meeting chats never appear in the conversations list
- [ ] E2E: a meeting chat survives leaving and rejoining the same link

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
