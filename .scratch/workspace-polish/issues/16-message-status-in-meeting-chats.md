# 16: Message status in meeting chats

**What to build:** Messages in a meeting chat show message status. Each message keeps its recipients: everyone else in the room when it was sent, guests included by their in-room identity. A message is delivered or read only when all of its recipients have received or read it. People who join later do not count.

**Blocked by:** 08 (Message status in conversations), 14 (Guests in the meeting chat, and removal of the signaling chat)

**Status:** ready-for-agent

- [ ] Each meeting chat message stores its recipients at send time, including guests
- [ ] Delivered and read are tracked for each recipient
- [ ] Own messages show grey ✓✓ when all recipients have received them and teal ✓✓ when all have read them
- [ ] People who join after the message was sent do not affect its status
- [ ] A server unit test covers the recipient aggregation; E2E covers a meeting chat with three participants

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
