# 06: Friend button on profiles

**What to build:** A profile shows one prominent friend button that follows the relationship: **Add friend** for a stranger, **Requested** after I send a request (clicking it cancels the request), **Accept** and **Decline** when they sent me a request, and no friend button for a friend. It uses the existing friend endpoints and updates from the live Friends refresh.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] A stranger's profile shows a primary Add friend button outside the more menu
- [x] After sending, the button reads Requested; clicking it cancels the request
- [x] A requester's profile shows Accept and Decline
- [x] A friend's profile shows no friend button
- [x] The button updates live when the other person accepts, declines, or cancels
- [x] The button follows the Harbor primary action style
- [x] E2E covers the cycle between two users

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client d67cc15, server 91afe10
- The primary action is Button `variant="pill-accent" size="pill"` (Requested and Decline use `pill`): the `harbor-primary-action` class named in AGENTS.md does not exist in the CSS. `GET /social/friends` now also returns `outgoingRequests` (ID only). Accept or Decline from an open profile keeps it open and updates it in place.
