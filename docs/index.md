# ImpossibleEngine

**The Post-AI game engine.**

ImpossibleEngine is a cross-platform visual authoring environment built around Event Sheets, platform-independent project data, an extensible add-on catalogue, and a compiler pipeline that turns declarative projects into consumer-owned Rust code.

Post-AI is not anti-AI. It describes software that remains useful, inspectable, and creatively capable when AI services are absent, unavailable, or simply not wanted. AI may assist the workflow, but it is never a prerequisite for creating or maintaining a project.

## Start exploring

- [Getting started](getting-started.md): understand the project and its current workflow.
- [Concepts and vocabulary](concepts.md): learn the core terms.
- [Architecture](architecture.md): see which repository owns each responsibility.
- [Event Sheets and compiler](compiler.md): follow project data through validation and code generation.
- [Foundation integration](foundation-integration.md): understand the runtime boundary.
- [Export pipeline](export-pipeline.md): understand source generation, target builds, and packaging.
- [Platform status](platform-status.md): distinguish implemented, experimental, planned, and incomplete work.
- [Roadmap and contribution](roadmap.md): development principles and contribution workflow.

## The three-project ecosystem

| Project | Owns |
|---|---|
| [ImpossibleEngine](https://github.com/danimesq/ImpossibleEngine) | Authoring, project model, add-ons, Event Sheet interpretation, compiler, IR, diagnostics, Rust code generation |
| [RustMultiConsoleFoundation](https://github.com/danimesq/RustMultiConsoleFoundation) | Game-agnostic runtime contracts, platform hosts, capabilities, target adapters, toolchains, packaging |
| [StreetChavesRust](https://github.com/danimesq/StreetChavesRust) | A consumer project and practical integration/validation workload |

The boundary matters: Foundation must not interpret ImpossibleEngine Event Sheets or contain game-specific crates. Generated game rules belong to the consumer project.

## Current implementation snapshot

The repository currently has a headless CLI and a GTK 3 desktop prototype. The compiler implements an initial typed Event Sheet JSON to Rust generation slice. That slice is not yet a complete canonical IR pipeline and does not produce ready-to-run game binaries by itself.

Native, WebAssembly, and Nintendo 3DS share a semantic source-generation path, while target entrypoints, linking, and final packaging remain distinct stages. Atari 2600 currently has a TIA asset preflight path only.

Documentation labels are deliberately conservative. A target is not called supported merely because a compiler emitted an object file or a packaging command exists.

## Guiding principles

1. **Human agency first.** The creator owns the project and its decisions.
2. **AI optional.** AI assistance is a workflow choice, not a runtime dependency.
3. **Portable project data.** Authoring data should not be hostage to a single model or provider.
4. **Explicit contracts.** Unsupported semantics fail with diagnostics instead of silently changing meaning.
5. **Honest status.** Source generation, successful builds, emulator boots, and hardware validation are different evidence levels.
6. **One responsibility per layer.** ImpossibleEngine compiles; Foundation provides reusable runtime/platform infrastructure; consumer projects own their games.

## Repository links

- [ImpossibleEngine source](https://github.com/danimesq/ImpossibleEngine)
- [RustMultiConsoleFoundation](https://github.com/danimesq/RustMultiConsoleFoundation)
- [StreetChavesRust](https://github.com/danimesq/StreetChavesRust)
- [Website](https://github.com/Gamlr/ImpossibleEngineSite)
