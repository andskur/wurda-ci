# wurda-ci

Shared reusable GitHub Actions workflows and CI templates for the Wurda open core repositories.

## Reusable workflows

- `.github/workflows/rust-ci.yml`: Reusable CI for Rust repositories (`fmt-clippy-test`, `wasm32`, `deny-audit`, and `conformance` jobs with pinned toolchain `1.100.1`).
- `.github/workflows/data-ci.yml`: Reusable CI for `wurda-lexicon-data` (required metadata files, YAML validation, and optional `validate-command`).

## Licence

Licensed under the Mozilla Public License, version 2.0 (see [LICENSE](LICENSE)).
