# Simulcast gives each viewer their own quality

Each viewer chooses the quality of each tile they see (Auto, a fixed quality, or video off) to reduce their own download when the call lags. A sender's choice cannot do that: without simulcast, the SFU can only forward the one stream it receives, so every viewer gets the same quality. So every camera and screen share is sent as several simulcast layers, and the SFU forwards to each viewer the layer that viewer chose for that tile. We accept about 30% more upload per sender and a more complex forwarding path in the SFU.

## Considered Options

- **Video off only**: each viewer can stop a tile's video. This is cheap, but there is no middle step between full quality and no video.
- **Ask the sender to lower quality**: no SFU change, but it lowers quality for every viewer to fix one viewer's connection.

## Consequences

- The sender's own send-quality choice now caps the top layer instead of setting the only stream.
- Per-viewer, per-tile layer selection is state the SFU keeps for each forwarding path, and a layer switch must wait for a keyframe of the new layer.
