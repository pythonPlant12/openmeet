# 02: Poor-connection warning in every call screen state

**What to build:** The poor-connection warning shows wherever I watch the call. The call screen and the full screen view show the full warning, and it stays visible when the call controls hide. The popout window shows a compact form, and the mini call shows a warning dot. The banner order stays the same: joining, then reconnecting, then poor quality, one at a time.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] The full warning, with its reason, shows in the normal call screen and the full screen view
- [ ] In the full screen view, the warning stays visible while the call controls are hidden
- [ ] The popout shows a compact warning
- [ ] The mini call shows a warning dot while the connection is poor
- [ ] All forms appear and disappear together, driven by the same connection quality
- [ ] Component tests cover the full screen view, the popout, and the mini call forms

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
