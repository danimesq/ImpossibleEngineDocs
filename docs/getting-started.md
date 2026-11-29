# Getting started

ImpossibleEngine combines a visual authoring environment, a portable project model, an add-on catalogue, a headless CLI, and a compiler that generates consumer-owned Rust source.

## Install and inspect

From the repository root:

```sh
python3 -m pip install -e .
impossible --help
```

Running the command without arguments opens the GTK 3 desktop prototype. The headless CLI exposes JSON output for automation.

```sh
impossible addons list --kind behavior --format json
impossible events list --project ./MyProject.ieproj
impossible resources list --project ./MyProject.ieproj --kind event-sheet
impossible project validate --project ./MyProject.ieproj --format json
```

Inspect the bundled multiPong fixture:

```sh
impossible project validate --project ./examples/multiPong/project.ieproj --format json
impossible assets list --project ./examples/multiPong/project.ieproj --format json
impossible export --project ./examples/multiPong/project.ieproj --target pc-modern
```

An export may produce source or an intermediate artifact rather than a playable binary. Check its status and manifest.

## Tests

```sh
python3 -m compileall -q impossible tests
python3 -m unittest discover -s tests -v
```

Continue with [Architecture](architecture.md) and [Event Sheets and compiler](compiler.md).
