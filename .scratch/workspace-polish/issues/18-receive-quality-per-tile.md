# 18: Choosing receive quality for each tile

**What to build:** I can right-click (or long-press) another person's tile or screen share and choose High, Medium, Low, or Video off, each labelled with its real height. A new signaling message tells the SFU my choice for that participant's camera or screen share. The SFU forwards only that layer to me, or no video for Video off, while audio continues. A switch takes effect on the next keyframe of the new layer, which the SFU requests. My choice lasts until I leave the call and affects only what I receive.

**Blocked by:** 17 (Simulcast publishing (tracer))

**Status:** resolved

- [ ] The tile context menu offers High, Medium, Low, and Video off with real heights for other people's camera and screen share tiles
- [x] A new client-to-server signaling message sets the receive layer; the server and client contracts change together
- [x] The SFU forwards the selected layer to that receiver only, and nothing for Video off
- [x] A layer switch waits for a keyframe and shows no broken picture
- [x] The choice for each tile lasts until the user leaves the call
- [x] A server unit test covers layer forwarding and Off
- [x] E2E: choosing Low lowers the inbound frame height in `getStats`; Video off stops inbound video while audio continues

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 2571e25, server d1fe33b
- The first box stays unticked: screen share tiles offer High, Medium, and Video off but no Low, because a screen share publishes only 2 layers. Camera tiles offer all four options.
- `setReceiveLayer` has no rate limit yet. Each change sends a keyframe request. Add a throttle in the code-review fix pass.
- A camera that publishes only 2 layers (capture below about 960x540) still shows a Low height that the SFU cannot deliver. The SFU sends Medium instead.
