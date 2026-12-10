---
name: letria
description: >
  Letria (formerly TeXForge) compiles LaTeX to PDF without TeX Live or MiKTeX. Use it whenever the
  user creates, builds, formats, lints, spell-checks or inspects a LaTeX document, works with
  project.toml, templates or the letria (or texforge) CLI. This skill only points to the real one:
  run `letria skill` and follow what it prints.
license: MIT
metadata:
  author: jheison.martinez
  version: "2.0"
  category: cli-tool
  last_updated: "2026-12-10"
---

# Letria

The Letria skill ships inside the binary, so it always matches the installed version.

1. Run `letria skill` and follow what it prints.
2. When it points to a reference, run `letria skill --references` (or `letria skill --list` for the names).

An older install may only have `texforge`: `texforge skill` prints the same skill. If neither command exists, install Letria from https://github.com/UniverLab/letria.
