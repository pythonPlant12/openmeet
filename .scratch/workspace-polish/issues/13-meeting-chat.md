# 13: Meeting chat for signed-in participants

**What to build:** A meeting has a kept meeting chat. It is a conversation of a new kind linked to the meeting's link, created on first use and reused each time that meeting is live, so participants see earlier messages when they join. It opens in the in-room chat panel with every chat feature and never appears in the conversations list. Signed-in participants can read and send while they are in the room.

**Blocked by:** 12 (A call's conversation chat inside the room)

**Status:** resolved

- [x] A meeting chat conversation kind exists, linked to one meeting room and created on first use
- [x] Every session of the same meeting room reuses the same meeting chat
- [x] Signed-in participants can read and send in the meeting chat while they are in the room, and cannot otherwise
- [x] The panel in a meeting shows the meeting chat with every chat feature
- [x] Meeting chats never appear in the conversations list
- [x] E2E: a meeting chat survives leaving and rejoining the same link

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

Resolved on nikita/workspace-polish: client 9766660, server e880cfa
Guests still use the old signaling chat until ticket 14. `conversations.creator_id` is NOT NULL, so ticket 14 needs a placeholder creator when a guest opens the meeting chat first.
