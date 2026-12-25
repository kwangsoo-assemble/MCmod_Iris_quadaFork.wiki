# Translucent passes

## Translucent drawing in several passes

When a pack shader uses the uniform `radOitPass`, the translucent batch is drawn again for each pass.
The batch holds terrain, entities, particles, hand, clouds and water.

| Pass | What it does |
|---|---|
| 1 | Non-OIT fragments (painted as opaque). Writes depth. |
| 6 | Depth range (pack buffer 12, MAX blend). |
| 7 | Transmittance (pack buffers 13 and 14). No depth write. |
| 8 | Mod particles, drawn once over each other from far to near. Runs only when there are some. |
| 2 | Color accumulation. No depth write. |
| 3 | The single front layer of water and glass. |
| 5 | See-through text, after all the other passes. Collected in pack buffer 13, which the pack puts on top. |

- Pass 5 is used only by pack programs whose source contains `radOitPass == 5`.
  Other programs get 0 and draw see-through text as before.
- Pack buffer 13 is cleared to 0 after the color pass.
  In pass 5 its blend is ONE, ONE_MINUS_SRC_ALPHA (premultiplied).
- The macro `RAD_OIT_OVER_LAYER` tells the pack that buffer 13 holds this layer.
- Pass 8 takes a draw only when all of these hold.
  - The program source contains `radOitPass == 8` and calls `RadOitSplitVfx`.
  - The blend is alpha or premultiplied.
    Additive draws stay on the other passes.
  - The pipeline does not write depth.
  - It comes from the first mod that drew such particles in this frame.
    Order is only right within one mod, so a second mod stays on the other passes.
    Only mods that draw far particles first are taken, because this pass covers in draw order.
- Draws taken by pass 8 are left out of passes 1, 6, 7 and 2.
- Pass 8 borrows pack buffers 11 (premultiplied color and coverage) and 13 (depth span, MAX blend).
  After the pass, they are moved to pack buffers 24 and 25, and 11 is cleared.
- The macro `RAD_OIT_ONE_PASS` tells the pack that buffers 24 and 25 hold this layer.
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
