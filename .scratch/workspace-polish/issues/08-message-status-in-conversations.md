# 08: Message status in conversations

**What to build:** My own messages show their message status on every message type: a clock while sending or uploading, ✓ when the server has stored it, grey ✓✓ when it has reached the other person's device (even if they have not opened the chat), and teal ✓✓ when they have read it. In a group, ✓✓ and teal require every other member. Ticks update live. A failed send shows a red "!" with Retry. Each member's client reports the highest sequence it received, the server keeps a delivered sequence beside the read sequence, and the message list returns the lowest delivered and read sequences among the other members.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] The per-user conversation read state has a delivered sequence that only moves forward
- [x] Clients report the highest received sequence when they receive the conversation list or messages
- [x] The message list response includes the sequences through which all other members have received and read messages
- [x] Own messages show clock, ✓, grey ✓✓, and teal ✓✓ correctly in direct chats and groups
- [ ] Ticks appear on text, attachments, voice messages, GIFs, and replies, and never on other people's messages
- [x] Ticks update live through the Conversations refresh
- [x] A message sent to an offline recipient turns delivered when the recipient comes back online
- [x] A failed send shows a red "!" with Retry, and Retry sends the message
- [x] A server unit test covers the aggregation; E2E covers a direct chat and a group with text and an attachment

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 7797deb, server 4e33924
- Deviation: the client does not send a sequence. It calls `POST /social/conversations/delivered` on every `conversations` live update and on connect, and the server raises delivered to each conversation's latest message. A failed send no longer restores the composer text; the failed message with Retry replaces it. New group members start at 0, so older messages fall back to one tick until their app reports delivery.
- The delivered endpoint covers only the user's groups and direct conversations (the conversations they may read); meeting chats keep no delivery progress, so own meeting chat messages show one tick. Ticks on voice messages, GIFs, and replies use the same path but are not covered by E2E.
- Merge fix (client b467403): opening `/dashboard?conversation=<id>` waited for nothing and lost a race with the first workspace load, so the deep link did not open the chat; it now waits for that load.
