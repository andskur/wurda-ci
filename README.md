# wurda-ci

Shared reusable GitHub Actions workflows and composite actions for the [Wurda](https://github.com/andskur/wurda) repositories (`wurda`, `wurda-alphabet`, `wurda-morphology`, `wurda-lexicon`, and `wurda-lexicon-data`).

## Reusable workflows

### `.github/workflows/rust-ci.yml` (`Shared Rust CI`)

Runs four `ubuntu-latest` jobs for Rust repositories reading the caller's `rust-toolchain.toml` `channel`:

- `fmt-clippy-test` (`Format, Clippy, and Tests`): runs `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --all-features -- -D warnings`, and `cargo test` using `inputs.test-args`.
- `wasm32` (`Check wasm32-unknown-unknown`): installs the `wasm32-unknown-unknown` target and runs `cargo check [wasm-args] --target wasm32-unknown-unknown`.
- `deny-audit` (`Cargo Deny and Audit`): installs `cargo-deny` and `cargo-audit` and runs `cargo deny check licenses bans sources` and `cargo audit`.
- `conformance` (`Conformance Vectors`): runs `inputs.conformance-command` via `bash -euo pipefail -c` when set (or warns if empty).

**Inputs:**

- `wasm-args` (default `""`): extra Cargo arguments passed to `cargo check --target wasm32-unknown-unknown` (for example `-p wurda-lexicon`).
- `test-args` (default `"--workspace --all-features"`): Cargo test flags passed to `cargo test`.
- `conformance-command` (default `""`): shell command executing conformance vector tests.
- `checkout-siblings` (default `""`): space-separated list of private sibling repositories (`wurda-alphabet`, `wurda-morphology`, `wurda-lexicon`) checked out via `.github/actions/checkout-siblings`.
- `alphabet-ref`, `morphology-ref`, `lexicon-ref` (default `""`): required 40-character commit SHAs for each requested sibling repository.

**Optional secrets:** `WURDA_ALPHABET_READ_KEY`, `WURDA_MORPHOLOGY_READ_KEY`, `WURDA_LEXICON_READ_KEY`.

### `.github/workflows/data-ci.yml` (`Shared Data CI`)

Runs `validate` (`Validate Data Repository`, `ubuntu-latest`) for data repositories: verifies non-empty `LICENSE`, `ATTRIBUTION.md`, `README.md`, and `CONTRIBUTING.md`, validates all `**/*.{yml,yaml}` files with Ruby `YAML.safe_load_file`, and runs optional `inputs.validate-command` (default `""`).

### `.github/workflows/rust-release.yml` (`Shared Rust Release PR`)

Runs `release-pr` (`Release PR (release-plz)`, `ubuntu-latest`) in `release-pr` mode only (never holding crates.io publish tokens or signing keys), using `inputs.config` (default `"release-plz.toml"`). Callers enable `workflow_dispatch` on `ci.yml` so checks can run on release PRs opened with `GITHUB_TOKEN`.

### `.github/actions/checkout-siblings/action.yml`

Composite action validating 40-character hexadecimal commit SHAs (`alphabet-ref`, `morphology-ref`, `lexicon-ref`) and checking out requested sibling repositories with read-only deploy keys (`persist-credentials: false`).

## Calling and commit-SHA pinning

Every third-party action in `wurda-ci` (`actions/checkout`, `dtolnay/rust-toolchain`, `taiki-e/install-action`, `release-plz/action`) is pinned to a 40-character commit SHA. Caller repositories should also pin reusable workflow references to a full commit SHA (replacing `@<40-char-sha>` with the target commit in `wurda-ci`):

```yaml
jobs:
  ci:
    uses: andskur/wurda-ci/.github/workflows/rust-ci.yml@a597275872ee16d328671014e26817f1cc8e2e0b
    with:
      conformance-command: "cargo test --test conformance_vectors --all-features"
```

## Linting workflows

Repository CI (`.github/workflows/ci.yml`) runs `lint` (`Validate workflows and repo metadata`) on every push to `main` and pull request:

```sh
actionlint
test -s LICENSE && test -s README.md && test -s CONTRIBUTING.md
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for ground rules (`rust-toolchain.toml` preservation, zero secrets, and plain-English documentation).

## License

Licensed under the Mozilla Public License, version 2.0 (see [LICENSE](LICENSE)).
