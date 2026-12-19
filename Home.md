# MCmod_Iris_quadaFork

A fork of [Iris](https://github.com/IrisShaders/Iris) (IrisShaders), on top of Iris `1.12.4` for Minecraft 26.4.1.
It splits translucent drawing into several passes, so a shader pack can blend translucency order-independently (OIT).
The blend is a weighted average with a transmittance curve.

The first commit is upstream branch `26.4.1` at `4f8a33f` as is.
The fork commits sit on top of it.
The upstream history is not included (see [IrisShaders/Iris](https://github.com/IrisShaders/Iris)).

## Pages

- [Translucent passes](Translucent-Passes): the translucent passes, pass skipping, per-pass timing and MAX blend.
- [Stencil and hooks](Stencil-And-Hooks): stencil follow-through and the between-pass hook for other mods.
- [For pack authors](For-Pack-Authors): the uniform and routing functions a pack uses, and who uses them.
- [Building](Building): how to build the jar.
- [History](History): what changed in each fork build.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCmod_Iris_quadaFork#readme).
