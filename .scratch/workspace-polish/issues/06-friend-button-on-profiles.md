# 06: Friend button on profiles

**What to build:** A profile shows one prominent friend button that follows the relationship: **Add friend** for a stranger, **Requested** after I send a request (clicking it cancels the request), **Accept** and **Decline** when they sent me a request, and no friend button for a friend. It uses the existing friend endpoints and updates from the live Friends refresh.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] A stranger's profile shows a primary Add friend button outside the more menu
- [ ] After sending, the button reads Requested; clicking it cancels the request
- [ ] A requester's profile shows Accept and Decline
- [ ] A friend's profile shows no friend button
- [ ] The button updates live when the other person accepts, declines, or cancels
- [ ] The button follows the Harbor primary action style
- [ ] E2E covers the cycle between two users

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
