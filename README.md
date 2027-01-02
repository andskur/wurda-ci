# wurda-ci

> [!IMPORTANT]
> This repository has moved to [wurdanet/wurda-ci](https://github.com/wurdanet/wurda-ci). New changes land only there.
>
> GitHub does not forward `uses:` addresses, so this copy stays here for older commits, tags and branches that pin it.
> For new pins, use `wurdanet/wurda-ci`.

Shared GitHub Actions workflows and composite actions for the [Wurda](https://github.com/andskur/wurda) open core (`wurda`, `wurda-alphabet`, `wurda-morphology`, `wurda-lexicon`, `wurda-prosody`, and `wurda-lexicon-data`). It centralises Rust build caching, formatting, Clippy, WebAssembly target checks, supply-chain policy checks, data schema validation, and release PR automation without holding publish tokens or signing keys.

## Example

Caller repositories pin a full commit SHA of `wurda-ci`:

```yaml
name: CI

on:
  pull_request:
  workflow_dispatch:
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read
  actions: read

jobs:
  ci:
    uses: andskur/wurda-ci/.github/workflows/rust-ci.yml@66631040a5de14f017783450a4643086d57275f0
```

## Status and Licence

Status: v0.1, pre-release.

Licensed under the Mozilla Public License, version 2.0 (see [LICENSE](LICENSE)).

## Workflows and Actions

### Shared Rust CI (`.github/workflows/rust-ci.yml`)

Runs three `ubuntu-latest` jobs reading the Rust toolchain channel from the caller's `rust-toolchain.toml`:

- **Tracker id and name check** (first step of `fmt-clippy-test`): fails when any tracked file contains an internal Linear ticket id or a maintainer's personal first name. The repositories go public, so tracker references stay in the tracker and out of code and docs.

- **Format, Clippy, and Tests** (`fmt-clippy-test`, 20-minute timeout): caches Cargo artifacts with `Swatinem/rust-cache`, then runs `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --all-features -- -D warnings`, and `cargo test` using `inputs.test-args` (which covers each repository's golden or conformance test suite).
- **Check wasm32-unknown-unknown** (`wasm32`, 10-minute timeout): installs the `wasm32-unknown-unknown` target, caches artifacts, and runs `cargo check` with optional `inputs.wasm-args`.
- **Cargo Deny and Audit** (`deny-audit`, 10-minute timeout): installs `cargo-deny` and runs `cargo deny check advisories licenses bans sources`.

Inputs: `wasm-args` (default empty), `test-args` (default `--workspace --all-features`), `checkout-siblings` (space-separated list of private sibling repositories), `alphabet-ref`, `morphology-ref`, `lexicon-ref`, `prosody-ref` (40-character commit SHAs), and `full` (boolean, default `false`, bypasses `already-green` markers so all build and test steps run). Optional secrets: `WURDA_ALPHABET_READ_KEY`, `WURDA_MORPHOLOGY_READ_KEY`, `WURDA_LEXICON_READ_KEY`, `WURDA_PROSODY_READ_KEY`.

Callers must grant `actions: read` alongside `contents: read` so `fmt-clippy-test` and `wasm32` can check green tree markers via `.github/actions/already-green`. The tracker id and name check and `Cargo Deny and Audit` are never skipped. Scheduled runs automatically bypass green markers.

### Shared Data CI (`.github/workflows/data-ci.yml`)

Runs `Validate Data Repository` (10-minute timeout): runs the same tracker id and name check as Shared Rust CI, verifies non-empty `LICENSE`, `ATTRIBUTION.md`, `README.md`, and `CONTRIBUTING.md`, parses all YAML files with Ruby `YAML.safe_load_file`, optionally checks out a pinned `wurda-lexicon` sibling, validates `config/build.toml`, `reviewers.yaml`, `sources/works.yaml`, and all `curated/**/*.yaml` files against Draft 2020-12 JSON Schemas when `schema-dir` is set, and runs optional `validate-command`.

### Shared Rust Release PR (`.github/workflows/rust-release.yml`)

Runs `release-plz` in `release-pr` mode only (15-minute timeout) using `github.token` and `inputs.config` (default `release-plz.toml`). Callers enable `workflow_dispatch` on `ci.yml` so checks can run on release PRs. Tagging and publishing stay manual.

### Checkout Siblings (`.github/actions/checkout-siblings/action.yml`)

Composite action validating 40-character hexadecimal commit SHAs (`alphabet-ref`, `morphology-ref`, `lexicon-ref`, `prosody-ref`) and checking out requested sibling repositories with read-only deploy keys.

### Already Green Tree Guard (`.github/actions/already-green/action.yml`)

Composite action that avoids running expensive jobs twice on the exact same git tree (`HEAD^{tree}`).

- In `check` mode, it queries `GET /repos/{owner}/{repo}/actions/artifacts?name=green-<key>-<tree>` using `inputs.token` (requires `actions: read`). It only accepts an unexpired artifact whose `workflow_run.head_repository_id` and `workflow_run.repository_id` match `github.repository_id`, so forks cannot forge a marker. For matching candidates (up to 10), it also fetches `GET /repos/{owner}/{repo}/actions/runs/{id}` and requires the source run's `repository.id` and `head_repository.id` to match `github.repository_id`, its `event` to be one of `push`, `pull_request`, `schedule`, or `workflow_dispatch`, and its `path` to match the caller workflow from `github.workflow_ref` (or one of the paths listed in optional `allowed-workflows`, for example when a deploy workflow reuses markers written by CI). On a hit it writes one summary line (`Skipped: identical code passed in ...`) and outputs `hit=true`. Any git or API error falls back to `hit=false` and never fails or skips the job.
- In `record` mode, it writes a tiny marker file and uploads it as `green-<key>-<tree>` with `retention-days` (default `7`). Callers must gate `record` with `if: success() && steps.<check>.outputs.hit != 'true'`.
- `job-key` covers the job name and any non-tree factor (such as runner label, light vs full, or sampled vs full). Optional `extra` hashes additional context (such as CLI arguments or sibling SHAs) into the key. Setting `bypass: true` in `check` mode skips the lookup so scheduled and manual full runs always execute.
- Keep two cautions in mind when choosing `job-key`:
  - Behavior that depends on the event (such as secrets or deploy keys present on `push` but not on fork `pull_request`, or steps gated on `github.event_name`): either include the event in `job-key` or confirm the job is safe to share across events.
  - Floating toolchains and runner images (`stable` Rust, runner images, unpinned tool installs): a tree that passed days ago can fail today's checks. Pair this action with a nightly scheduled `bypass: true` run on `main` to catch drift.

## Decisions and Linting

Architectural choices for these workflows are recorded in [docs/decisions.md](docs/decisions.md). Repository CI (`.github/workflows/ci.yml`) validates every workflow with `actionlint`, verifies no `@main` action references exist under `.github`, and checks required metadata files.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contributor ground rules.
