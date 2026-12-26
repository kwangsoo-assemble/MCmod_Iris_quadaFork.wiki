# History

The downloads and the full notes of each version are on the [Releases](https://github.com/kwangsoo-assemble/MCmod_Iris_quadaFork/releases) page.
Versions are upstream `1.12.4` plus the fork build number.

## 1.12.4.17+mc26.4.1 (2026-12-26)

- Fixed one triangle of a text background or a modded quad turning dark when Sodium is installed.
  Sodium renamed the vertex copy method that Iris hooks into, so the last vertex before a copied batch kept an empty normal.
  Upstream Iris has the same problem at the time of writing.
- Fixed translucent parts held in first person (for example Figura `FirstPerson` parts) hiding every translucent object behind them.
  The hand is now split by fragment.
  Opaque fragments are drawn in the solid hand pass and translucent fragments in the translucent hand pass, and the hand is drawn two times instead of three.
  This needs a pack that supports order independent translucency.
  Other packs run as before.

## 1.12.4.16+mc26.4.1 (2026-12-26)

- Shader packs load faster on Vulkan (Windows and Linux).
  The fork no longer optimizes most shaders before handing them to the graphics driver, because the driver does it again anyway.
  Particle shaders of packs without material recipes are still optimized, because particles drew 3 to 5 percent slower without it.
  On the maintainer's PC (RTX 5060 Ti, 1920x1080) loading the team pack went from 10.2 seconds to 5.2 seconds, and drawing 32 smoke effects took the same time as before.
- Added material recipes.
  A mod can put the number of its material in the pipeline define `SFX_RECIPE`, and the pack's particle shader then keeps only the code that material needs.
  See [For pack authors](For-Pack-Authors).
- 1.12.4.15 was never released.

## 1.12.4.14+mc26.4.1 (2026-12-26)

- Fixed the screen freezing for about 2 seconds the first time a smoke effect plays after starting the game.
  The shader for pass 8 is now built while the shader pack loads.
  On the maintainer's PC the longest gap on the first smoke went from 1.81 seconds to 0.16 seconds, which is the normal gap between captures.

## 1.12.4.13+mc26.4.1 (2026-12-25)

- Fixed distant particles showing in front of near ones in mods that do not sort by distance.
  Pass 8 now takes only mods that draw far particles first.
  ShaderFX is on the list.
  Another mod can call `RadOit.addSortedMod(namespace)` once it sorts its particles.

## 1.12.4.12+mc26.4.1 (2026-12-25)

- Added pass 8, which draws stacked mod particles such as smoke once instead of four times.
  On the maintainer's PC (RTX 5060 Ti, 1920x1080), 32 stacked soft smoke effects went from 36.0 ms to 4.8 ms of GPU time per frame.
- The pack must support pass 8.
  Other packs run as before.
  See [Translucent passes](Translucent-Passes).

## 1.12.4.11+mc26.4.1 (2026-12-25)

- Took in upstream `82c5f0a` ("Fixed sky rendering condition with ImprovedFog").
  It changes when the sky is hidden while shaders are off.
  Nothing changes while a shader pack is on.

## 1.12.4.10+mc26.4.1 (2026-12-23)

- Fixed see-through text backgrounds that looked too light in front of banner patterns.
  Stacked translucent layers at the same depth caused it.
- See-through text now uses pass 5 and pack buffer 13 instead of pass 4.
  The pack must support pass 5.
  See [Translucent passes](Translucent-Passes).

## 1.12.4.9+mc26.4.1 (2026-12-23)

- See-through text now stays on top of translucents.
  Before, glass, water and particles behind the text were painted over it.
- The pack must support pass 4.
  See [Translucent passes](Translucent-Passes).

## 1.12.4.8+mc26.4.1 (2026-12-20)

- Took in upstream `edc13d3` ("Add 26.4.1 support (remove bad injection)").
- It fixes the game failing to start on 26.4.1, because the `MixinVulkanBackend` injection failed.
  With it, the fork runs on 26.4.1 as well.

## 1.12.4.7+mc26.4 (2026-12-17)

- Adds the between-pass hook `RadOit.addWorldPassHook`.
  See [Stencil and hooks](Stencil-And-Hooks).

## 1.12.4.6

- Adds the stencil follow-through.
  See [Stencil and hooks](Stencil-And-Hooks).
