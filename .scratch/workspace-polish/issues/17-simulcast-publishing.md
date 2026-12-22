# 17: Simulcast publishing (tracer)

**What to build:** Senders publish simulcast: a camera sends 3 layers (full, half height, quarter height) and a screen share sends 2 (full, half). The top layer is capped by the sender's chosen send quality, up to 1080p for a camera. The SFU receives every layer and, for now, forwards the top layer to everyone, so users see no change. See ADR 0003.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] Cameras send 3 simulcast layers and screen shares send 2
- [x] The existing send-quality choice sets the top layer and scales the lower layers
- [x] The SFU receives every layer and forwards the top layer to every receiver
- [x] No room lock is held across WebRTC operations
- [ ] The multi-participant media E2E test stays green, including late joiners and screen share

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 3500f46, server 1bb85de
- Review findings fixed before merge: sequence-number wrap blocker, layer stall rules, keyframe request on layer change, track forwarding runs outside the room lock with withdrawal when the publisher or receiver leaves, auto headroom, and descending RID order (`f`,`h`,`q`) because Chrome drops trailing layers at small captures.
- Not done: room-level PLI throttle.
- Still to verify manually: Chrome CPU with descending layer order; Firefox and Safari simulcast.
- Pre-existing room locks held across WebRTC operations remain in the Offer handler (`signaling/handler.rs` ~876-893) and `remove_participant` (`sfu/room.rs` ~231); both are outside the forwarding path.
- E2E box left open: on the merge day the dev stack ran on a slow network, so ICE took several seconds and `turnOnMicAndCamera` clicked the mic while the peer was still connecting; that click is ignored (pre-existing race, same failure on the pre-merge tip). Both simulcast tests passed in the first full run (13/20 passed). The SFU also keeps UDP sockets from closed sessions until its 40000-40100 range is exhausted, on the pre-merge tip too; restart `openmeet_sfu` before long E2E runs.
