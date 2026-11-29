# Roadmap and contribution

## Development strategy

Advance through validated vertical slices, not by adding platform names to configuration. A target is ready only when compiler, linker, runtime/SDK, packaging, assets, and test path have been demonstrated.

## Compiler and authoring priorities

1. Complete a canonical typed IR boundary between parsing and code generation.
2. Expand object/instance storage, layouts, rendering, and resource decoding.
3. Add ACE semantics through explicit typed contracts and conformance tests.
4. Implement deterministic fixed-step scheduling and input-edge behavior.
5. Integrate target entrypoints and Foundation hosts.
6. Orchestrate linking and packaging without moving project semantics into Foundation.

## Contribution rules

- Preserve repository ownership boundaries.
- Reuse existing branches and pull requests; do not create duplicate work.
- Keep dependent changes explicit.
- Add positive tests and negative/unsupported cases.
- Reject unsupported semantics loudly; do not silently reinterpret them.
- Tie platform status claims to reproducible evidence.
- Do not add game-specific crates or project names to Foundation runtime APIs.

## Definition of done

A compiler feature needs tests, unsupported-case diagnostics, deterministic output where applicable, and documentation of schema/semantics.

A platform target should not be called implemented until it has a reproducible build, valid artifact, named emulator/device boot, working input, representative rendering, required audio/storage, measured budgets, known limitations, and an integrated consumer sample.

## Repositories

- [ImpossibleEngine](https://github.com/danimesq/ImpossibleEngine)
- [RustMultiConsoleFoundation](https://github.com/danimesq/RustMultiConsoleFoundation)
- [StreetChavesRust](https://github.com/danimesq/StreetChavesRust)
- [ImpossibleEngine website](https://github.com/Gamlr/ImpossibleEngineSite)
