# 21: Follow-ups from the workspace polish review and media runs

**Blocked by:** None

**Status:** needs-triage

Items left open when the release was pushed without further testing.

- [ ] Five-participant soak test (`e2e/multi-participant-media.spec.ts`, "keeps five participants streaming through a long session with a leave and a rejoin") times out waiting for remote video playback for all five at spec:640, on the merged client with both the pre- and post-UDP-fix server. Previously hidden behind the mic-off bug. Find out whether it is local CPU load (five browsers encoding three simulcast layers) or Auto receive quality / layout.
- [ ] Unfinished review refactors on server branch `nikita/workspace-polish-review-wip`: read room state before opening DB transactions (no room lock awaited inside a transaction), one live-room source of truth for "in the room" checks, `ChatActor` methods instead of repeated matches. Not tested.
- [ ] Review items not started: move the dashboard onto `useConversationChat`; tokenise remaining raw shadows and status-dot greens; i18n for hard-coded strings in `ChatThread.vue` and `MeetingChatDialog.vue`; `useReceiveQuality` through `useWebrtc`; `docs/STYLING.md`, `docs/CODING_STANDARDS.md` (`ChatActor`), and the `harbor-primary-action` name in `AGENTS.md`.
- [ ] Manual checks still owed: voice messages and the media viewer in the room's chat (ticket 12), dark appearance across the workspace (ticket 09), Firefox and Safari simulcast (ticket 17).
- [ ] Code review fix commits on `ws/rv` (guest meeting chat creation, guest attachment cache, pending blob URLs, reserved nickname `me`, receive-layer rate limit, signaling protocol 3) were merged without running the test suites; CI on the PRs is their first run.

Spec: `../spec.md`.
