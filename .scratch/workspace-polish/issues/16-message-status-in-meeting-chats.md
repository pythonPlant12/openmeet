# 16: Message status in meeting chats

**What to build:** Messages in a meeting chat show message status. Each message keeps its recipients: everyone else in the room when it was sent, guests included by their in-room identity. A message is delivered or read only when all of its recipients have received or read it. People who join later do not count.

**Blocked by:** 08 (Message status in conversations), 14 (Guests in the meeting chat, and removal of the signaling chat)

**Status:** resolved

- [x] Each meeting chat message stores its recipients at send time, including guests
- [x] Delivered and read are tracked for each recipient
- [x] Own messages show grey ✓✓ when all recipients have received them and teal ✓✓ when all have read them
- [x] People who join after the message was sent do not affect its status
- [x] A server unit test covers the recipient aggregation; E2E covers a meeting chat with three participants

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 1371733, server 2201240
- Guest read progress moved from the in-memory guest pass to the `conversation_guest_read_states` table (kept by the guest's in-room identity), so senders keep a guest's read after the guest leaves. `POST /social/conversations/delivered` now accepts a guest pass: a guest raises delivered only for the meeting chat of their pass's room (listed in the router contract test's guest routes). The meeting history dialog now shows status ticks. Open items: `social/messages/handlers.rs` is ~841 lines (over the size rule); `meeting_message_recipients` has no primary key and is used through raw SQL.
