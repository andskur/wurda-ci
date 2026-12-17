# wurda-ci

Shared reusable GitHub Actions workflows and CI templates for the Wurda open core repositories.

## Reusable workflows

- `.github/workflows/rust-ci.yml`: Reusable CI for Rust repositories (`fmt-clippy-test`, `wasm32`, `deny-audit`, and `conformance` jobs with pinned toolchain `1.100.1`). Supports optional read-only sibling checkouts (`checkout-siblings` plus required 40-character commit SHAs `alphabet-ref`, `morphology-ref`, `lexicon-ref` via `.github/actions/checkout-siblings`) so downstream repos (`wurda-lexicon`, `wurda`) can build reproducibly against sibling path dependencies prior to crates.io publishing.
- `.github/workflows/data-ci.yml`: Reusable CI for `wurda-lexicon-data` (required metadata files, YAML validation, and optional `validate-command`).
- `.github/actions/checkout-siblings/action.yml`: Composite action validating pinned 40-character commit SHAs and checking out private sibling repositories with read-only deploy keys (`persist-credentials: false`).

## Licence

Licensed under the Mozilla Public License, version 2.0 (see [LICENSE](LICENSE)).
