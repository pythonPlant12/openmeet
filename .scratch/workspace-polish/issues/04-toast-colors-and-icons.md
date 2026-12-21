# 04: Toast colors and icons for each kind

**What to build:** Toasts show their kind at a glance: a green check for success, an orange warning for warnings, a red icon for errors, and teal for info. The colors come from new `--harbor-success` and `--harbor-warning` tokens (each with a soft variant) and the existing `--harbor-danger` tokens. Each token has a light and a dark value.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] `--harbor-success` and `--harbor-warning` exist, each with a soft variant and light and dark values, exposed as Tailwind `harbor-*` colors
- [x] Warning toasts use their own warning icon, not the error icon
- [x] Success, warning, error, and info toasts each use their token color
- [x] No raw hex colors are added to components
- [x] A component test covers the icon and color for each kind

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

Resolved on nikita/workspace-polish: client 9fdf169
