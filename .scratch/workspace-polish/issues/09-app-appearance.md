# 09: App appearance setting, with the workspace in dark

**What to build:** The app follows my device's light or dark setting by default. I can choose System, Light, or Dark from an Appearance submenu in the profile menu on desktop, or from the navbar's profile sheet on mobile. The choice is kept on this device, and the right appearance shows from the first frame. Every Harbor token has a dark value, so the workspace, dialogs, menus, toasts, and the media viewer all work in dark, with readable hover, selected, and focus states. This is separate from the existing branding theme.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] An appearance module stores System, Light, or Dark in browser storage, with safe fallbacks when storage is unavailable
- [x] Tailwind's `dark` class is applied on the document root; on System it follows `prefers-color-scheme` live
- [x] An inline script applies the class before the first paint, so there is no flash
- [x] Every Harbor token has a dark value; no component gets one-off dark colors
- [ ] The workspace, dialogs, menus, toasts, and media viewer are correct in dark
- [x] Hover, selected, and focus states keep the Harbor contrast rules in dark
- [x] The profile menu on desktop and the navbar profile sheet on mobile offer the three choices
- [x] E2E covers switching and persistence after a reload

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- First paint uses the render-blocking `public/appearance.js` (`<script src="/appearance.js">` in `index.html`) instead of an inline script, because the production CSP is `script-src 'self'`.
- Fixed in 10 (client ab50d13): in dark, the toast action button hover had weak contrast with its white text (`--harbor-accent-hover` is a lighter teal in dark); it now uses the new `--harbor-accent-deep` token.
- Not verified visually in dark by the merger: workspace, dialogs, menus, toasts, and media viewer (boxes left unticked).
- Resolved on nikita/workspace-polish: client dd5cd73
