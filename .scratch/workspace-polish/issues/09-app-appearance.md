# 09: App appearance setting, with the workspace in dark

**What to build:** The app follows my device's light or dark setting by default. I can choose System, Light, or Dark from an Appearance submenu in the profile menu on desktop, or from the navbar's profile sheet on mobile. The choice is kept on this device, and the right appearance shows from the first frame. Every Harbor token has a dark value, so the workspace, dialogs, menus, toasts, and the media viewer all work in dark, with readable hover, selected, and focus states. This is separate from the existing branding theme.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] An appearance module stores System, Light, or Dark in browser storage, with safe fallbacks when storage is unavailable
- [ ] Tailwind's `dark` class is applied on the document root; on System it follows `prefers-color-scheme` live
- [ ] An inline script applies the class before the first paint, so there is no flash
- [ ] Every Harbor token has a dark value; no component gets one-off dark colors
- [ ] The workspace, dialogs, menus, toasts, and media viewer are correct in dark
- [ ] Hover, selected, and focus states keep the Harbor contrast rules in dark
- [ ] The profile menu on desktop and the navbar profile sheet on mobile offer the three choices
- [ ] E2E covers switching and persistence after a reload

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
