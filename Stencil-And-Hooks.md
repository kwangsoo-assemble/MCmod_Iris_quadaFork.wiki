# Stencil and hooks

## Stencil follow-through (`1.12.4.6`)

Upstream drops the vanilla pipeline's stencil test when it swaps in a pack program.
The fork keeps it.

- This happens only when all three hold: the Vulkan backend, not the shadow pass, and a stencil aspect on the drawing pass's depth attachment (`S8`, `D16S8`, `D24S8`, `D32S8`).
- Then the vanilla pipeline's `DepthStencilState.stencilTest()` is carried into the pack pipeline as is.
  That covers the front and back compare, ops, masks and reference.
- The render pass loads and stores stencil the same way as depth.
  Upstream discards it.
- Markers: `net.irisshaders.iris.RadStencil.supported()` tells if this feature is present.
  `hasStencil(vkFormat)` is the other marker.

## Between-pass hook (`1.12.4.7`)

Lets another mod draw its own work inside each translucent pass.

- `net.irisshaders.iris.RadOit.addWorldPassHook(IntConsumer)` is called with the pass number right after each translucent pass (1, 6, 7, 2, 3) closes.
  This is before the buffers are handed over between passes.
- If the pack does not use `radOitPass`, it is called once with pass 0.
- An exception thrown by a hook is logged as one warning line (`[RAD-OIT] 판 사이 고리가 깨졌다`), and drawing goes on.
- With nothing registered, behavior is the same as the previous build.
