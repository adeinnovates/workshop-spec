# RenderGraph v1 — Open Specification

RenderGraph is the **renderer-neutral intermediate representation** emitted by
the Workshop compiler. It is the stable contract between authoring (the `.ws`
language + compiler) and rendering (any adapter that turns the graph into
frames). This directory publishes the v1 schema for independent adoption.

- Machine-readable schema: [`rendergraph.v1.schema.json`](rendergraph.v1.schema.json)
  (JSON Schema, Draft 2020-12).

## Design principles

1. **Resolved literals only.** A RenderGraph contains no unresolved tokens. Every
   color is a hex string, every time is a number of seconds, every size is a
   number of pixels, every layout box is absolute in canvas pixels. A renderer
   never has to resolve a mood, look up a palette, or run design policy — those
   decisions are already made and baked in.

2. **Renderer-neutral.** The graph does not assume a browser, a specific 2D
   library, or a specific compositor. It describes *what* to draw and *when*, not
   *how* a particular engine draws it. The reference execution target is a native
   Skia + FFmpeg renderer, but any adapter that honors the semantics below is
   conformant.

3. **Deterministic and auditable.** The graph is a pure function of accepted
   source. Recompiling identical source yields a byte-identical graph (the only
   externally-stamped field is metadata such as a generation timestamp, which
   lives outside the graph). This is what makes the artifact inspectable,
   diffable, versionable, and reproducible.

4. **Additive versioning.** Minor versions add optional fields; consumers must
   ignore unknown fields rather than fail. Fields introduced after the initial v1
   (e.g. `timingPolicy`, `durationSource`, `audioMode` on scenes) are optional and
   have documented defaults, so older consumers remain correct.

## Structure at a glance

```
RenderGraph
├── version            string           schema version, "rendergraph.v1"
├── meta               RenderGraphMeta  title, dimensions, fps, theme, mood, audio, post-processing
├── timeline           SceneItem[]      ordered scenes (start = absolute seconds)
│   └── SceneItem
│       ├── transition   TransitionConfig
│       ├── camera       CameraConfig       mode, spring curve, parallax, focus target
│       ├── background   BackgroundConfig   solid | gradient | video | generative
│       ├── holdMotion   HoldMotionConfig   baked group motion during readable holds
│       ├── layout       SceneLayoutConfig  grid | split
│       └── beats        BeatItem[]
│           └── elements RenderElement[]    text, shape, chart, image, clip, offer-badge, ...
├── assets             { id: uri }      portable asset table (assetRef → resolvable path/URL)
└── globals            { fps, mood, tempo }
```

### Coordinate & time conventions

- **Canvas pixels.** Layout boxes (`ElementLayout.box`, `ShapeLayout`) are in
  absolute canvas pixels. `box.x` / `box.y` are the **center** of the element,
  not the top-left. Canvas dimensions are `meta.width` × `meta.height`.
- **Seconds everywhere.** `SceneItem.start` is absolute from film start;
  `RenderElement.at`, `enterDuration`, `exitAt`, `exitDuration` are scene-local;
  `HoldMotionConfig.start`/`end` are scene-local.
- **Normalized sub-times.** Keyframe `time` fields inside `MotionCurve`,
  `HoldMotionConfig.keyframes`, and camera `springCurve` are normalized 0–1
  within their own window.

### Motion is pre-baked

Renderers are **not** required to run spring physics at render time.
`MotionCurve` carries pre-computed `keyframes` plus `cssLinear` /
`cssCubicBezier` strings for web adapters, and `HoldMotionConfig` carries baked
per-frame keyframes with per-plane multipliers (`layers.background/content/foreground`)
so background and content never move as one flat slide. Renderers interpolate;
they do not simulate. This is what keeps output identical across engines.

### Element polymorphism

`RenderElement` is a wide, mostly-optional record. The `type` field selects which
optional sub-configs are meaningful:

| `type` | Populated sub-config |
| --- | --- |
| `shape` | `shape` (ShapeConfig) + `shapeLayout` |
| `chart` | `chart` (ChartConfig) |
| `offer-badge` | `offerBadge` (OfferBadgeConfig) |
| `image` / `logo` / `video` | `style` (ImageStyle), `assetRef`, `scale`, `aspect` |
| `caption-track` | `captionCues`, `transcriptWindow` |
| `clip` | `clipWindow`, `assetRef` |
| `lower-third` | `lowerThird` |
| `end-card` | `endCard` |

Text-fragment animation (`splitMode`, `fragmentIndex`, `fragmentTotal`) expands a
single source string into multiple sibling elements that a consumer can
reassemble by grouping on `fragmentTotal`.

## Conformance

A **conformant consumer** must:
- accept any graph whose `version` shares its major version;
- ignore unknown object properties (forward-compatibility);
- honor documented defaults for absent optional fields
  (`timingPolicy` → `mood-led`, `durationSource` → `mood`, `audioMode` → `muted`,
  generative `variant` → `0`, element `opacity` → `1`);
- treat `box.x`/`box.y` as centers and all colors as sRGB hex.

A **conformant producer** must emit resolved literals only (no tokens), keep the
graph a pure function of its input, and populate every `required` field named in
the JSON Schema.

## Validating a graph

Any JSON Schema 2020-12 validator works. Example with `ajv`:

```bash
npx ajv-cli validate -s rendergraph.v1.schema.json -d your-graph.json --spec=draft2020
```

## License

This specification is published under Apache-2.0 (see the repository `LICENSE`).
