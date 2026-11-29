# ImpossibleEngine documentation audit

This checklist tracks the cross-repository audit needed to make the documentation an accurate, evidence-backed description of the current implementation.

## 1. Repository and PR inventory

- [ ] Review the current default-branch state of `danimesq/ImpossibleEngine`.
- [ ] Review the current default-branch state of `danimesq/RustMultiConsoleFoundation`.
- [ ] Review the current default-branch state of `danimesq/StreetChavesRust` where it provides a real consumer/integration example.
- [ ] Review `Gamlr/ImpossibleEngineSite` and align its public claims with verified implementation.
- [ ] Review open, closed, and draft PRs before documenting a feature as implemented.
- [ ] Reconcile overlapping or dependent PRs without creating duplicate work. In particular, inspect the AirConsole-related Foundation work, including the existing PRs #24 and #26, and record their actual status and dependency relationship.

## 2. ImpossibleEngine source and compiler audit

- [ ] Verify the current project schema, persistence/versioning rules, resource model, and add-on manifest contract.
- [ ] Verify the CLI commands and flags against the actual command implementation and tests.
- [ ] Trace Event Sheet JSON parsing, validation, semantic typing, diagnostics, and Rust generation.
- [ ] Identify which compiler stages use a canonical typed IR and which still lower directly from parsed structures.
- [ ] Verify supported triggers, conditions, actions, expressions, nesting/order semantics, and unsupported-case behavior.
- [ ] Verify the `source_frame` and `fixed` tick contracts, including input-edge and determinism semantics.
- [ ] Verify generated crate ownership, dependencies, runtime calls, and the exact output of each export target.
- [ ] Separate implemented behavior from proposals, research, roadmap items, and prototype code.

## 3. Foundation contract and platform audit

- [ ] Verify the consumer-facing runtime API and compatibility guarantees.
- [ ] Verify normalized input, frame/update timing, renderer-neutral draw commands, audio requests, resource access, and capability reporting.
- [ ] Verify Native/SDL3 host behavior and its build/test evidence.
- [ ] Verify WebAssembly host behavior, generated glue/HTML, resource staging, and deployable package contents.
- [ ] Verify Nintendo 3DS host behavior, toolchain prerequisites, display/input/audio/storage paths, and package outputs.
- [ ] Distinguish `.3dsx`, test-target `.3ds` (CCI/NCSD), and `.cia` packaging; record exact commands and prerequisites.
- [ ] Verify Atari 2600 TIA preflight behavior and explicitly confirm whether any ROM generation exists.
- [ ] Verify NES and Commodore 64 profiles separately from actual exporters.
- [ ] Verify all other console targets against concrete vertical slices rather than configuration entries or research notes.

## 4. AirConsole and touch-controller audit

- [ ] Inspect the current Foundation AirConsole WASM exporter implementation and its open PRs.
- [ ] Document the exporter contract: browser entrypoint, generated assets, transport/message protocol, lifecycle, and packaging responsibilities.
- [ ] Verify how controller/device pairing, session state, disconnects, and reconnects are represented.
- [ ] Verify the normalized input contract between the touch controller and the consumer runtime.
- [ ] Inspect the second-screen/touch UI architecture independently from the game display.
- [ ] Define and verify the supported touch layout schema, including Sling layouts.
- [ ] Document layout geometry, controls, anchors, scaling, safe areas, orientation, and per-device behavior only where implemented.
- [ ] Add tests or fixtures for standard and Sling layouts, input mapping, malformed layout data, and lifecycle edge cases.
- [ ] Ensure ImpossibleEngine consumes Foundation's exporter contract instead of duplicating browser transport or packaging logic.
- [ ] Keep unimplemented behavior labelled as planned or experimental.

## 5. StreetChavesRust consumer validation

- [ ] Trace how the consumer initializes and uses Foundation runtime contracts.
- [ ] Verify input, rendering, audio, timing, assets, and target-specific behavior with reproducible commands.
- [ ] Identify any consumer-specific workarounds that indicate a missing generic Foundation capability.
- [ ] Ensure no game-specific behavior has leaked into Foundation APIs or crates.
- [ ] Record emulator and physical-hardware evidence separately.

## 6. Documentation reconciliation

- [ ] Update Getting Started commands and prerequisites from the current CLI implementation.
- [ ] Update Concepts and vocabulary to match actual schemas and contracts.
- [ ] Update Architecture diagrams and repository ownership boundaries.
- [ ] Update Compiler documentation with a feature-by-feature support matrix and diagnostic examples.
- [ ] Update Foundation integration documentation with verified API names and examples.
- [ ] Update Export pipeline documentation with actual commands, artifacts, and stage boundaries.
- [ ] Update Platform status with links to evidence, toolchain versions, and last-verified dates.
- [ ] Update Roadmap to distinguish committed work from proposals and research.
- [ ] Align the ImpossibleEngine README and website with the same verified terminology.
- [ ] Add links from documentation claims to source files, tests, commits, and PRs wherever practical.

## 7. Evidence and acceptance gates

For every claim that a feature or target is implemented, capture the relevant source location, tests, reproducible command, and result.

Use these status labels consistently:

- **Planned:** no implementation evidence yet.
- **Experimental:** partial implementation or proof of concept; acceptance gates remain.
- **Source-generated:** source was emitted; no executable is implied.
- **Built:** the target executable or package was produced.
- **Boot-tested:** the artifact launched in a named emulator or on named hardware.
- **Hardware-validated:** the relevant behavior was exercised on physical hardware.
- **Preflight-only:** validation or asset preparation exists, but no target executable is produced.

A successful source-generation step, packaging command, or CI job must not be presented as proof of a playable game or physical-console support.

## 8. Completion criteria

- [ ] Every material documentation claim is traceable to implementation, tests, or an explicitly labelled proposal.
- [ ] AirConsole and Sling status reflects the merged/actual Foundation contract, not assumptions from PR titles.
- [ ] No repository ownership boundary is contradicted by examples or diagrams.
- [ ] All documented commands and code examples have been checked against current source.
- [ ] MkDocs builds successfully with `mkdocs build --strict`.
- [ ] The audit records unresolved gaps instead of silently converting them into support claims.
