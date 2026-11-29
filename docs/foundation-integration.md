# Foundation integration

ImpossibleEngine generates a consumer-owned Rust project. That project depends on Foundation through stable, game-agnostic runtime contracts.

The consumer owns gameplay and converts its state into FrameOutput. Foundation polls normalized input, presents renderer-neutral draw commands, dispatches audio requests, and reports platform capabilities. Foundation should not need to know what an Event Sheet or ACE means.

## Documented Foundation capabilities

- foundation-runtime provides a platform-neutral consumer API.
- Optional native SDL3 host.
- Browser Canvas 2D and WebAudio host for wasm32-unknown-unknown.
- Renderer-neutral draw requests and Foundation-owned PCM audio mixing.
- Nintendo 3DS host with dual-display BGR8 software rendering, normalized input, RomFS mounting, and NDSP PCM playback.
- Shared packaging adapters for native installers, WebAssembly publishing, and Nintendo 3DS homebrew packages.

These capabilities have different evidence levels. Physical-console testing, PICA200 acceleration, broad hardware capability detection, and complete generated-game integration remain separate validation tracks.

## Nintendo 3DS packaging

- .3dsx is produced by cargo-3ds build.
- .3ds is a test-target CCI/NCSD image generated through Foundation and Makerom.
- .cia is an installable test-target Home Menu package generated through Foundation and Makerom.

A test-target .3ds is not a retail-signed Nintendo game card.

## AirConsole and touch layouts

The AirConsole WASM exporter is an evolving integration slice. Its contract belongs in Foundation exporter/runtime infrastructure; ImpossibleEngine should consume it rather than duplicate browser packaging or device transport.

The controller screen is a separate touch-oriented surface. Standard and Sling layouts should be explicit layout data and normalized input mappings, not game-specific gameplay logic. Update implementation claims only when PRs and tests demonstrate them.
