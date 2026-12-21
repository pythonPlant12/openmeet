# 11: Call screen appearance

**What to build:** I can set the room's call screen appearance to Dark (default, today's look), Light, or Match app from the meeting controls. It covers the call screen, mini call, popout, full screen view, and in-room chat panel. Inside the room it takes priority over the app's appearance and leaves the rest of the app unchanged. It is kept on this device. The call screen's existing token scope becomes one of three: dark values, light values, or no override.

**Blocked by:** 09 (App appearance setting, with the workspace in dark)

**Status:** ready-for-agent

- [ ] The meeting controls offer Dark, Light, and Match app; Dark is the default
- [ ] The choice covers the call screen, mini call, popout, full screen view, and chat panel
- [ ] The dashboard keeps the app's appearance while the call screen uses its own
- [ ] The choice is kept on this device across rooms and reloads
- [ ] E2E covers the override inside the room and the unchanged dashboard

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
