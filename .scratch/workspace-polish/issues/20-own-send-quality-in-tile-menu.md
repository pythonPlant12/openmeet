# 20: Own send quality in the tile menu

**What to build:** I can right-click (or long-press) my own camera tile or my own screen share tile and choose its send quality, using the existing send-quality options.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] My own camera tile's context menu shows the existing camera send-quality options
- [x] My own screen share tile's context menu shows the existing screen share send-quality options
- [x] A choice made here matches the one in the media controls, and the other way round
- [x] A component test covers the own-tile menu options

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 43e14ec
- Camera send quality state became module-level in `useMeetingMediaSettings('video')` so the tile menu and the media controls stay in sync; screen share's top option keeps its "4K" label.
