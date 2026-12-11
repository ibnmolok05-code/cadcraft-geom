# cadcraft-geom

`cadcraft-geom` — the vector and curve types CADCraft and LiliCad are built on
(`Vec2`, `Bounds2`, matrices, curves, arcs, splines, intersections, offsets,
snaps, regions). Moved out of `lili-cad` with its history so that more than one
repository can depend on the same crate and share the same types.

Public on purpose: it is geometry, not the family's Arabic text layer, so the
apps and the private `lili-arabic-text` module can both take it anonymously.

Consumed as a git dependency on a tag:

```toml
cadcraft-geom = { git = "https://github.com/ibnmolok05-code/cadcraft-geom", tag = "v0.21.0" }
```

MIT OR Apache-2.0, at your option.
