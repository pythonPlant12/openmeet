# 02: Poor-connection warning in every call screen state

**What to build:** The poor-connection warning shows wherever I watch the call. The call screen and the full screen view show the full warning, and it stays visible when the call controls hide. The popout window shows a compact form, and the mini call shows a warning dot. The banner order stays the same: joining, then reconnecting, then poor quality, one at a time.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] The full warning, with its reason, shows in the normal call screen and the full screen view
- [x] In the full screen view, the warning stays visible while the call controls are hidden
- [x] The popout shows a compact warning
- [x] The mini call shows a warning dot while the connection is poor
- [x] All forms appear and disappear together, driven by the same connection quality
- [x] Component tests cover the full screen view, the popout, and the mini call forms

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client cfddd57
- Full screen coverage: no test mounts MeetingPage in full screen. It is covered by the component test of the full form plus the removal of the `!isFullscreen` guard on the banner row and the warning.
- Regression E2E: `e2e/call-chat.spec.ts` passes. `e2e/live-call.spec.ts` fails at line 78 (mini call shows 2 participant tiles, the test expects 1). This failure is older than this ticket: it fails the same way before the merge, and the mini call has shown every tile since `502b4b7` (already on master), so the assertion is out of date.
