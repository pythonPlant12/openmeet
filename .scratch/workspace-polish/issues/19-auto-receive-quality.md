# 19: Auto receive quality

**What to build:** Auto is the default for every tile. The browser picks the layer from the tile's rendered size and drops a layer when my connection is poor, and it sends the concrete layer to the SFU. It picks again when the layout or the connection quality changes.

**Blocked by:** 18 (Choosing receive quality for each tile)

**Status:** resolved

- [x] Auto is the default choice for every tile
- [x] Small tiles get lower layers and the large tile a higher one
- [x] Auto drops a layer when connection quality is poor and recovers when it improves
- [x] The layer is re-picked on layout changes (grid, speaker, full screen view, resize) and quality changes
- [x] A pure-function unit test covers Auto resolution

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 78e552d
- When the last tile showing a person unmounts, Auto keeps their last pick (no drop to a lower layer while off screen, e.g. in the mini call).
