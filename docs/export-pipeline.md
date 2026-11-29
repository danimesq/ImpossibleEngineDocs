# Export pipeline

An export is a sequence of independently verifiable stages. Success at an early stage does not imply later stages completed.

1. Project validation: load the project, index resources, validate schemas, and report diagnostics.
2. Semantic compilation: lower supported Event Sheet semantics.
3. Source generation: emit a consumer-owned Rust crate.
4. Target selection: record target and capability profile in the manifest.
5. Foundation integration: bind the consumer to the target host and services.
6. Compilation and linking: produce an executable or console artifact.
7. Packaging: stage assets and create the platform deliverable.
8. Validation: run tests, boot an emulator/device, and record evidence.

## Status vocabulary

- source-generated: source exists, but no finished executable is claimed.
- built: target executable/package was produced.
- boot-tested: artifact launched in a named emulator or on named hardware.
- hardware-validated: behavior was exercised on physical hardware.
- preflight-only: checks or asset preparation exist, but no target binary is generated.

Native, WebAssembly, and Nintendo 3DS currently share a semantic source-generation path. Their entrypoints, host integration, linking, and packaging remain target-specific.

Atari 2600 emits a TIA asset preflight report only. NES and Commodore 64 have separate profiles/art variants, not implemented exporters.

Foundation Web packaging can compile a consumer crate, generate JS/WASM glue and an HTML shell, stage resources, and write a deployable directory plus optional ZIP. For 3DS, .3dsx, .3ds, and .cia are distinct outputs with distinct toolchain/packaging steps.
