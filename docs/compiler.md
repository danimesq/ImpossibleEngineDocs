# Event Sheets and compiler

ImpossibleEngine owns the meaning of project data. It parses and validates Event Sheets, diagnoses unsupported semantics, and generates Rust source for a consumer-owned crate.

## Intended pipeline

```text
project.ieproj + indexed resources
              |
              v
       parsed project data
              |
              v
      schema/version validation
              |
              v
       typed semantic nodes
              |
              v
      canonical typed compiler IR
              |
              v
      consumer-owned Rust crate
```

The canonical reusable typed IR is an explicit architectural stage, but must not be described as complete until implemented. The current executable compiler slice lowers supported typed Event Sheet JSON nodes directly into Rust.

## Current documented compiler slice

- on_layout_start and every_tick triggers under the source_frame execution contract.
- Source-ordered events, declared action order, and nested subevents.
- Typed constant and state/input-path expressions.
- Numeric add, subtract, multiply, and divide expressions.
- Equality and ordered comparisons, plus nested all, any, and not conditions.
- Generic state set, add, set_x, approach, and set_animation actions.
- Semantic beep requests through Foundation AudioRequest.

Unknown expressions, conditions, and actions must fail with diagnostics. The fixed tick contract is rejected until deterministic fixed-step scheduling and input-edge semantics exist.

## Explicitly incomplete

The current slice is not a complete Construct-compatible compiler and does not produce a ready-to-run binary by itself. Remaining stages include canonical typed IR, object/instance storage, layout rendering, draw commands, texture decoding, remaining ACE semantics, deterministic fixed-step scheduling, target entrypoints, linking, packaging orchestration, and retro-console lowering.

Native, Web, and Nintendo 3DS share semantic source generation. Target entrypoints, hosts, linking, and packaging remain distinct stages. Atari 2600 is preflight-only and does not generate a ROM.
