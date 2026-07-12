# The `.ws` Language — Open Specification

`.ws` is the dual-audience source language for Workshop: a compact,
indentation-scoped DSL that is both human-readable and LLM-writable. It is the
**durable artifact** in a compiler-gated video pipeline — not the prompt, not the
rendered MP4. A model proposes `.ws`; a deterministic compiler authorizes it and
emits a [RenderGraph](../rendergraph/).

This document specifies the surface grammar and the semantic vocabulary. It
describes the reference implementation's language as of RenderGraph v1.

## Design goals

- **Small syntactic distance from intent to valid program.** Natural-language
  keywords (`Film`, `Scene`, `show`, `beat`, `with`, `then`), quoted literal
  content, and indentation scoping instead of braces or tags.
- **Semantics carry the design load.** An author states *what* and *how it should
  feel* (`mood`, `intent`, `emphasis`), not pixel values. The compiler resolves
  mood → palette, typography, timing, motion, layout. A small semantic input
  yields many resolved parameters.
- **Bounded expressiveness.** The grammar deliberately cannot express arbitrary
  layout or arbitrary color. This upstream bound is half of the compiler-gated
  "sandwich": it shrinks the space a model can propose into.

## Lexical structure

- **Encoding / lines.** UTF-8. Statements are line-oriented. Blank lines are
  ignored. `#` begins a line comment.
- **Indentation is significant.** Two-space indentation nests: film directives
  under `Film`, scene directives and statements under `Scene`, element attributes
  under a `show` statement. Consistent indentation defines scope; there are no
  closing delimiters.
- **String literals** are double-quoted: `"Q4 2025 Performance"`. The quoted
  content is preserved **exactly** — text exactness is a core guarantee.
- **Durations** are numbers with an `s` suffix: `0.8s`, `4s`.
- **Identifiers / enum values** are bare words: `elegant`, `hero`, `push-in`.

## Grammar (EBNF)

```ebnf
program        = [ film ] , { scene | template-def } ;

film           = "Film" , string , NEWLINE ,
                 INDENT , { film-directive } , DEDENT ;

film-directive = key ":" value , NEWLINE ;
                 (* mood, aspect, tempo, fps, music, music-volume, font,
                    language, exports, theme, narrator, narrate, palette *)

scene          = "Scene" , string , [ "[" , duration , "]" ] ,
                 [ "from" , identifier ] , NEWLINE ,
                 INDENT , { scene-directive | statement | template-var } , DEDENT ;

scene-directive = key ":" value , NEWLINE ;
                 (* intent, background, camera, transition, transition-duration,
                    layout, composition, grid-lines, split-bg, audio, ... *)

statement      = [ sequencing ] , show-stmt
               | beat-stmt ;

sequencing     = "with" | "then" | "after" , duration ;

show-stmt      = "show" , [ content-type ] , string ,
                 [ NEWLINE , INDENT , { attribute } , DEDENT ] ;

content-type   = "image" | "logo" | "shape" | "chart" | "video" | "clip"
               | "caption-track" | "lower-third" | "end-card" | "offer-badge" ;
                 (* omit content-type for plain text: `show "..."` *)

beat-stmt      = "beat" , duration , NEWLINE ;   (* a timed pause between beats *)

attribute      = key ":" value , NEWLINE ;

template-def   = "define" , "template" , identifier , NEWLINE ,
                 INDENT , { any-line } , DEDENT ;   (* body may contain {var} holes *)

template-var   = identifier ":" string , NEWLINE ; (* fills {var} in a `from` scene *)

string         = '"' , { character } , '"' ;
duration       = number , "s" ;
```

> `show text "..."` is **not** valid — plain text is written `show "..."`. Naming
> the `text` content type explicitly is rejected by the gate.

## Semantic vocabulary

The compiler validates values against closed enums. The authoritative sets:

**Film**

| Directive | Values |
| --- | --- |
| `mood` | confident, playful, dramatic, elegant, calm, urgent, precision, minimal, corporate, cinematic, electric, intimate, retro, technical, launch (or a ThemePack mood name) |
| `aspect` | 16:9, 9:16, 1:1, 4:5, 21:9 |
| `tempo` | rapid, upbeat, measured, deliberate, glacial |
| `fps` | number |
| `music`, `music-volume` | asset filename; 0–100 |
| `font`, `language`, `theme` | string / BCP-47 / ThemePack name |
| `palette` | inline overrides `{ background, backgroundAlt, primary, accent, muted, contrast }` |
| `narrator`, `narrate` | voice id / boolean |

**Scene**

| Directive | Values |
| --- | --- |
| `intent` | problem, shift, reveal, proof, authority, contrast, resolve, cta |
| `background` | solid, gradient, generative, video/asset filename |
| `camera` | still, breathe, drift, push-in, pull-out, punch-in |
| `transition` | cut, fade, dissolve, push, wipe, morph |
| `layout` | grid / split (with column/row or ratio options) |
| `composition` | showcase, compare, gallery, spotlight, stack |
| `grid-lines` | none, hairline |
| `[Ns]` | optional scene duration hint in seconds |

**Element attributes** (under a `show`)

| Attribute | Values |
| --- | --- |
| `size` | caption, body, subhead, title, display, hero |
| `color` | primary, accent, muted, contrast |
| `position` | center, upper-left/right, lower-left/right, upper-third, lower-third, left, right |
| `enter` / `exit` | fade, rise, drop, push, scale, pop, typewriter, cascade, reveal, blur, bounce, cut, split, grow-out, peel, line-draw, roll-out |
| `weight` | light, regular, medium, heavy, black |
| `emphasis` + `emphasis-style` | quoted substring to emphasize; color / highlight / underline / glow |
| `hold` | seconds a value stays on screen |
| `align` / `max-width` | left/center/right; narrow/medium/wide/full |
| `role` | hero, supporting, accent (within a composition) |
| `radius` / `shadow` / `mask` / `effect` | image traits (none/small/medium/large/round/pill; none/soft/hard; none/rounded-rect/circle/pill; none/dim/blur/desaturate) |
| `scale` / `aspect` | image scale 0.1–1.0; 1:1, 4:3, 16:9, 3:2, 9:16, auto |
| `split-mode` / `stagger-delay` / `disperse` | character/word/line/sentence; seconds; horizontal/vertical/radial |

Content-typed shows carry type-specific fields — e.g. `chart` takes `data` and
`labels`; `offer-badge` takes `price`, `compare-at`, `tag`, `detail`;
`lower-third` takes `title`, `handle`, `logo`; `clip` takes a source window.

## Sequencing model

Within a scene, statements advance an implicit timeline:

- **default** — each `show` starts after the previous one resolves;
- **`with`** — starts simultaneously with the previous statement;
- **`then`** — starts immediately after the previous statement;
- **`after Ns`** — starts a fixed delay after the previous statement;
- **`beat Ns`** — inserts an explicit timed pause.

## Worked example

```ws
Film "Q4 Results"
  mood: elegant
  aspect: 16:9

Scene "Growth"
  show "$4.2M Revenue"
    size: display
    color: accent
  beat 0.8s
  show "+38% Year over Year"
    size: title
    enter: rise
```

This film declares an `elegant` mood and a 16:9 aspect. The compiler resolves the
mood into a palette, typography scale, timing curves, and motion, then emits a
RenderGraph in which `$4.2M Revenue` is a `display`-sized text element in the
resolved accent hex, followed after an 0.8s beat by a `title` element that rises
in. See [`../rendergraph/`](../rendergraph/) for the emitted IR and Appendix C of
the paper for a full source→RenderGraph trace.

## What the grammar intentionally cannot express

There is no way to set an arbitrary hex color on text, an absolute pixel
position, a raw font stack, or a hand-tuned easing curve from `.ws`. Those are
compiler decisions, resolved from mood/theme/intent. This is the point: the
language bounds the proposal space so that *every syntactically valid, gate-passing
program is also a design-coherent one*.

## License

This specification is published under Apache-2.0 (see the repository `LICENSE`).
