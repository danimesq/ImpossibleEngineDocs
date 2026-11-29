# ImpossibleEngine Documentation

**The Post-AI game engine.**

This repository contains the MkDocs Material handbook for [ImpossibleEngine](https://github.com/danimesq/ImpossibleEngine).

## Local preview

Install the dependencies listed in requirements.txt, then run:

```sh
python3 -m pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs. Build the static site with:

```sh
mkdocs build --strict
```

## Documentation structure

- Getting started and core vocabulary.
- Architecture and repository ownership boundaries.
- Event Sheet compiler and Foundation runtime integration.
- Export pipeline and platform evidence/status.
- Roadmap and contribution rules.

The handbook deliberately distinguishes source generation, successful builds, emulator boots, and physical-hardware validation. Planned capabilities must not be presented as implemented features.

## Source repositories

- [ImpossibleEngine](https://github.com/danimesq/ImpossibleEngine)
- [RustMultiConsoleFoundation](https://github.com/danimesq/RustMultiConsoleFoundation)
- [StreetChavesRust](https://github.com/danimesq/StreetChavesRust)
- [ImpossibleEngineSite](https://github.com/Gamlr/ImpossibleEngineSite)
