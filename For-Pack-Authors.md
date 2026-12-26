# For pack authors

Packs that do not use the values below run exactly as on upstream.

## What a pack uses

- Uniform `uniform int radOitPass;`: the current pass number.
  See [Translucent passes](Translucent-Passes).
  0 means a single pass.
- Routing function names, in the pack's `radOitWrite.glsl`:
  - `RadOitSplit` and `RadOitHand`: OIT for alpha blend only.
  - `RadOitSplitVfx`: alpha, premultiplied and additive.
  - `RadOitSplitWater` and `RadOitCloud`: regardless of blend.
  - `radOitPass > 1) discard`: pass 1 only.
  - `radOitPass == 5`: the program supports pass 5 (see-through text).
  - `radOitPass == 8`: the program supports pass 8 (mod particles drawn once).
- Macro `RAD_OIT_ONE_PASS`: pack buffers 24 and 25 hold the particles of pass 8.
- Macro `RAD_OIT_OVER_LAYER`: after the translucents are combined, put pack buffer 13 on top (premultiplied).
- The keys `rad.oitSkip` and `rad.oitTiming` in `shaders.properties`.
- Uniforms `uniform int sfxRecipe;` and `uniform int sfxRecipeMore;`, each on its own line in exactly this form: the material recipe of the pipeline being drawn.
  The fork turns them into constants, so the driver removes the branches a material does not use.
  - A mod sets the numbers with the pipeline defines `SFX_RECIPE` and `SFX_RECIPE_MORE`.
  - A pipeline without the defines gets 1, which means no material.
  - Programs other than the particle programs always get 1.
  - Do not use these names in `#if` or as a local variable.

## Who uses this fork

- Pack: the team shader pack `BSL_quadaFork` (private, built on BSL 10.1.9).
- Mod using the stencil follow-through and the between-pass hook: the team mod ShaderFX `0.27.1+26.4` (private).
  It draws stencil portals with shaders on.
  It finds these features by reflection.
  Without them it draws the no-stencil look.
