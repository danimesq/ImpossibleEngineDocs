# Concepts and vocabulary

| Term | Meaning |
|---|---|
| Project (.ieproj) | Consumer-owned project data, resources, layouts, and authoring configuration |
| Event Sheet | Declarative triggers, conditions, actions, and nested subevents |
| Add-on | Plugin, behavior, or effect described by metadata and stable identifiers |
| ACE | Condition, Action, or Expression exposed by an add-on |
| Compiler | Component that validates project semantics and generates consumer-owned Rust |
| Typed IR | Canonical intermediate representation intended to separate parsing from code generation; not yet complete |
| Consumer | The game/project being authored and built |
| Foundation | Shared, game-agnostic runtime and platform infrastructure |
| Host | Target-specific implementation that polls input and presents output |
| Export manifest | Machine-readable record of target selection, generated artifacts, and export stage |

## Evidence vocabulary

- **Implemented:** code and tests demonstrate the stated behavior.
- **Experimental:** a proof of concept exists, but acceptance gates remain.
- **Planned:** design or roadmap only.
- **Source-generated:** compiler emitted source, not a finished binary.
- **Built:** target executable or package was produced.
- **Boot-tested:** artifact launched in a named emulator or on named hardware.
- **Hardware-validated:** behavior was exercised on physical hardware.

A platform name in a target list is not proof of support.
