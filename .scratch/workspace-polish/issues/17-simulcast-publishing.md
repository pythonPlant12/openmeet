# 17: Simulcast publishing (tracer)

**What to build:** Senders publish simulcast: a camera sends 3 layers (full, half height, quarter height) and a screen share sends 2 (full, half). The top layer is capped by the sender's chosen send quality, up to 1080p for a camera. The SFU receives every layer and, for now, forwards the top layer to everyone, so users see no change. See ADR 0003.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Cameras send 3 simulcast layers and screen shares send 2
- [ ] The existing send-quality choice sets the top layer and scales the lower layers
- [ ] The SFU receives every layer and forwards the top layer to every receiver
- [ ] No room lock is held across WebRTC operations
- [ ] The multi-participant media E2E test stays green, including late joiners and screen share

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
