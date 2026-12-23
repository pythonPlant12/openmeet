# 10: Dark appearance for the public pages

**What to build:** The landing, sign-in, registration, password reset, and email verification pages also follow the appearance setting, so no page flashes white. This includes the shadcn color variables those pages still use.

**Blocked by:** 09 (App appearance setting, with the workspace in dark)

**Status:** resolved

- [x] Landing, sign-in, registration, password reset, and email verification are correct in dark
- [x] The shadcn color variables still in use have dark values
- [x] On System, the public pages follow the device setting before sign-in
- [x] No page shows a light flash in dark on load

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client ab50d13
- The public pages moved from the old teal-tinted hex colors to the neutral Harbor palette, so their light look changes slightly. `TechnologiesPage` (always dark) and `CallPreviewSvg` (artwork) keep their fixed colors. The landing "join with a code" band is a nested `dark` scope. New token `--harbor-accent-deep` is the hover for a teal fill under white text; it also fixes 09's toast action hover in dark.
