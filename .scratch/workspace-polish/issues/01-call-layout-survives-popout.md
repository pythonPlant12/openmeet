# 01: Call layout survives popout and always-on-top

**What to build:** When I move the active call to the popout or always-on-top window and come back, the call screen looks exactly as I left it: the full screen view is still on or off, the grid or speaker layout is the same, and my pin is still in place. The layout belongs to the active call, not to one call screen, and it resets when the call ends.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Returning from the popout restores the full screen view, the grid or speaker layout, and the pin
- [ ] Returning from the always-on-top window restores the same three
- [ ] A pin on someone who left while the call was floating is dropped on return, and the automatic layout takes over
- [ ] A new call starts with the automatic layout
- [ ] The layout is not kept across a reload
- [ ] A composable test covers the popout round trip, because Playwright cannot drive the Document Picture-in-Picture window

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
