# 07: Pinned conversations and the 2px gap

**What to build:** I can pin up to 5 conversations from the context menu (right-click, or long-press on a phone). A pinned conversation sits at the top of the conversations list with a pin icon, newest pin first, in every chat view and segment it belongs to. Pins are only mine and sync across my devices. When I have 5, Pin is disabled with the hint "You can pin up to 5 chats". Leaving a group removes its pin. Rows in the list have a 2px gap.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Per-user pin records with the pinned time; pin and unpin endpoints in the current API style; pinning a sixth conversation is rejected
- [ ] The conversation list returns each conversation's pinned time for the current user
- [ ] Pin and Unpin appear in the context menu and the long-press menu
- [ ] Pinned conversations show a pin icon and sort first, newest pin first, in every chat view and segment
- [ ] Pinning on one device updates the list on the user's other devices through the live Conversations refresh
- [ ] At 5 pins, Pin is disabled with the hint
- [ ] Leaving a group removes its pin
- [ ] Conversation rows have a 2px gap
- [ ] A server unit test covers the limit; E2E covers pin, unpin, the icon, the order, the limit hint, and persistence after a reload

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
