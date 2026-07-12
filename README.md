# Workshop Open Specifications

Open specifications for the authoring and rendering contracts behind Workshop, a
compiler-gated architecture for AI-authored deterministic video. These are the
specs referenced in Appendices A and B of *Trustworthy Video at Machine Scale:
An Artifact Authority Model for AI-Authored Video*.

The architecture places a deterministic compiler between a language model and the
rendered artifact. The model proposes creative intent in `.ws`; the compiler
authorizes it and emits a renderer-neutral intermediate representation, the
RenderGraph, that can be inspected, diffed, versioned, approved, and rendered
reproducibly. This repository publishes the two contracts at the boundaries of
that compiler.

## Contents

- **[`ws-grammar/`](ws-grammar/)** — the `.ws` source language: lexical
  structure, EBNF grammar, semantic vocabulary, and sequencing model.
- **[`rendergraph/`](rendergraph/)** — RenderGraph v1: the renderer-neutral IR.
  Prose spec plus a JSON Schema (Draft 2020-12) for validation.

```
.ws source  ──parse──►  AST  ──resolve (mood/theme/policy)──►  RenderGraph v1  ──►  frames
   │                                                                │
   └── ws-grammar/ specifies this                    rendergraph/ specifies this
```

## Why publish these

The paper's central claim is an **artifact authority model**: models may propose,
but deterministic systems authorize. Two things make that boundary real and
auditable — the language that bounds what can be proposed, and the IR that carries
every resolved decision as an inspectable literal. Publishing both as open specs
lets others implement conformant authoring tools and rendering adapters, and lets
reviewers check the determinism and governance claims directly.

## Versioning

RenderGraph uses additive minor versioning: minor versions add optional fields
with documented defaults, and consumers must ignore unknown fields. The `.ws`
grammar tracks the reference implementation; breaking changes bump the spec.

## Related

- **Evaluation harness & results** — the companion `workshop-gating-eval`
  repository (reproducibility artifact for §9 of the paper).
- **Paper** — published on Zenodo (CC-BY-4.0), DOI
  [10.5281/zenodo.21317995](https://doi.org/10.5281/zenodo.21317995).

## Citation

Aligba, S. (2026). *Trustworthy Video at Machine Scale: An Artifact Authority
Model for AI-Authored Video.* Zenodo. https://doi.org/10.5281/zenodo.21317995

## License

Apache License 2.0 — see [LICENSE](LICENSE). The patent grant is intended: these
specs exist to be implemented.
