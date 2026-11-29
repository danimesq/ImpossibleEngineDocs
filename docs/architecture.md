# System boundaries

ImpossibleEngine, RustMultiConsoleFoundation, and consumer games are separate layers.

## ImpossibleEngine owns

- Project parsing, persistence, schema/version validation, and resource indexing.
- Add-on discovery and Event Sheet semantics.
- Compiler diagnostics, typed IR as implemented, and Rust source generation.
- Desktop editor and headless CLI.

## RustMultiConsoleFoundation owns

- Stable, game-agnostic consumer runtime contracts.
- Input polling, normalized input, time, presentation, audio dispatch, and capabilities.
- Target hosts/adapters, toolchain integration, asset staging, and packaging.

Foundation must not parse Event Sheets, implement project game rules, or contain game-specific crates.

## Consumer projects own

- Game state and rules.
- Generated or handwritten gameplay code.
- Project-specific assets and presentation intent.
- The final game executable/package as a consumer artifact.

StreetChavesRust is a practical consumer and integration workload, not a source of game-specific Foundation APIs.

## Dependency direction

```text
Project data / Event Sheets
          |
          v
   ImpossibleEngine
   parse -> validate -> IR -> Rust generation
          |
          v
 Consumer-owned Rust crate
          |
          v
 foundation-runtime contracts
          |
          v
 Foundation host / target adapter / packaging
```

A new game should be expressible as project data plus supported declarative operations, not a new Foundation crate. Unknown semantics must produce diagnostics rather than silent no-ops or game-specific fallbacks.
