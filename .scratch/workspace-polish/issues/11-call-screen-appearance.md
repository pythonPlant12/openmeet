# 11: Call screen appearance

**What to build:** I can set the room's call screen appearance to Dark (default, today's look), Light, or Match app from the meeting controls. It covers the call screen, mini call, popout, full screen view, and in-room chat panel. Inside the room it takes priority over the app's appearance and leaves the rest of the app unchanged. It is kept on this device. The call screen's existing token scope becomes one of three: dark values, light values, or no override.

**Blocked by:** 09 (App appearance setting, with the workspace in dark)

**Status:** resolved

- [x] The meeting controls offer Dark, Light, and Match app; Dark is the default
- [x] The choice covers the call screen, mini call, popout, full screen view, and chat panel
- [x] The dashboard keeps the app's appearance while the call screen uses its own
- [x] The choice is kept on this device across rooms and reloads
- [x] E2E covers the override inside the room and the unchanged dashboard

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 364f7bc
- The setting is in the meeting ⋮ menu (`MeetingActionMenu`), which the desktop controls, the phone bar, the mini call, and the popout all use; it is not in the phone controls panel. New tokens `--harbor-stage` / `--harbor-stage-tile`. `MeetingControls` prop `dark` became `tone` (`'dark' | 'light' | null`). In Dark, the mini call now shows grey initials and dark name chips. A new portaled call part must be added to both the dark and the light scope lists in `index.css`. E2E covers the call screen, chat panel, and mini call; the popout and full screen view take the same scope classes (popout renders `MiniCallView`) but are not covered by E2E.
