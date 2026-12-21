# 08: Message status in conversations

**What to build:** My own messages show their message status on every message type: a clock while sending or uploading, ✓ when the server has stored it, grey ✓✓ when it has reached the other person's device (even if they have not opened the chat), and teal ✓✓ when they have read it. In a group, ✓✓ and teal require every other member. Ticks update live. A failed send shows a red "!" with Retry. Each member's client reports the highest sequence it received, the server keeps a delivered sequence beside the read sequence, and the message list returns the lowest delivered and read sequences among the other members.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] The per-user conversation read state has a delivered sequence that only moves forward
- [ ] Clients report the highest received sequence when they receive the conversation list or messages
- [ ] The message list response includes the sequences through which all other members have received and read messages
- [ ] Own messages show clock, ✓, grey ✓✓, and teal ✓✓ correctly in direct chats and groups
- [ ] Ticks appear on text, attachments, voice messages, GIFs, and replies, and never on other people's messages
- [ ] Ticks update live through the Conversations refresh
- [ ] A message sent to an offline recipient turns delivered when the recipient comes back online
- [ ] A failed send shows a red "!" with Retry, and Retry sends the message
- [ ] A server unit test covers the aggregation; E2E covers a direct chat and a group with text and an attachment

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
