# Translucent passes

## Translucent drawing in several passes

When a pack shader uses the uniform `radOitPass`, the translucent batch is drawn again for each pass.
The batch holds terrain, entities, particles, hand, clouds and water.

| Pass | What it does |
|---|---|
| 1 | Non-OIT fragments (painted as opaque). Writes depth. |
| 6 | Depth range (pack buffer 12, MAX blend). |
| 7 | Transmittance (pack buffers 13 and 14). No depth write. |
| 2 | Color accumulation. No depth write. |
| 3 | The single front layer of water and glass. |
| 5 | See-through text, after all the other passes. Collected in pack buffer 13, which the pack puts on top. |

- Pass 5 is used only by pack programs whose source contains `radOitPass == 5`.
  Other programs get 0 and draw see-through text as before.
- Pack buffer 13 is cleared to 0 after the color pass.
  In pass 5 its blend is ONE, ONE_MINUS_SRC_ALPHA (premultiplied).
- The macro `RAD_OIT_OVER_LAYER` tells the pack that buffer 13 holds this layer.
- If the pack does not use `radOitPass`, there is one pass (upstream behavior).
- After pass 1, `depthtex1` is copied again, so later passes see the opaque fragments as depth.
- Between passes, the written buffer of each pair becomes the read side.

## Pass skipping and per-pass timing

Two keys go in the pack's `shaders.properties`.
Both are off when absent.

| Key | Value | What it does |
|---|---|---|
| `rad.oitSkip` | `true`, `false` | Skips draws that would draw nothing in that pass. This is decided by finding the OIT routing function in the pack shader source. |
| `rad.oitTiming` | `true`, `false` | Logs per-pass GPU time and draw counts per blend kind every 10 s as `[RAD-OIT] 판별 …`. |

## MAX blend

Adds the blend name `RAD_MAX`: equation MAX, factors ONE ONE.
The depth range pass uses it.
