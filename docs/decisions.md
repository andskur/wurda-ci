# wurda-ci Decision Log

This log records CI/CD and workflow design choices for `wurda-ci` using the same format as [wurda/docs/decisions.md](https://github.com/andskur/wurda/blob/main/docs/decisions.md).

## Entry format

- **Date:** YYYY-MM-DD
- **Question:** What needed deciding
- **Options:** Alternatives considered
- **Choice:** What was chosen
- **Reason:** Why this keeps CI fast, deterministic, and secret-free
- **Section:** Relevant cleanup or workflow section

---

## 2026-12-18: Drop the separate conformance job from rust-ci.yml

- **Date:** 2026-12-18
- **Question:** Whether `rust-ci.yml` should keep a standalone `conformance` job (and `conformance-command` input), run `conformance-command` inside `fmt-clippy-test`, or drop both.
- **Options:**
  1. Keep a standalone `conformance` job (re-compiling the workspace and running tests already covered by `cargo test --workspace --all-features`).
  2. Keep `conformance-command` and run it as an extra step inside `fmt-clippy-test`.
  3. Drop both the `conformance` job and the `conformance-command` input.
- **Choice:** Drop both the `conformance` job and the `conformance-command` input.
- **Reason:** Every Rust repository in Wurda (`wurda-alphabet`, `wurda-morphology`, `wurda-lexicon`, and `wurda`) registers its golden inscription or conformance vector suite as a standard Cargo integration test (`tests/golden_inscriptions.rs` or `tests/conformance_vectors.rs`) without `required-features`, so `cargo test --workspace --all-features` inside `fmt-clippy-test` already compiles and executes those tests. Removing the separate job eliminates a duplicate full build and test pass.
- **Section:** A2 (Remove duplicate test work)

## 2026-12-18: Fold cargo-audit into cargo-deny

- **Date:** 2026-12-18
- **Question:** Whether `deny-audit` in `rust-ci.yml` should keep running both `cargo deny` and `cargo audit`, or fold advisory checks into `cargo deny`.
- **Options:** Keep installing and running both `cargo-deny` and `cargo-audit` vs running `cargo deny check advisories licenses bans sources` with `cargo-deny` alone.
- **Choice:** Fold `cargo audit` into `cargo deny check advisories licenses bans sources` and install only `cargo-deny` (while preserving the job display name `Cargo Deny and Audit` for required status check continuity).
- **Reason:** `cargo-deny` checks the exact same RustSec advisory database alongside licenses, bans, and sources, so running one tool avoids installing a second binary and downloading the advisory database twice.
- **Section:** A2 (Supply-chain checks)

## 2026-12-18: Pin checkout-siblings inside reusable workflows by immutable commit SHA

- **Date:** 2026-12-18
- **Question:** How `rust-ci.yml` and `data-ci.yml` should reference the `checkout-siblings` composite action without using `@main`.
- **Options:**
  1. Check out `andskur/wurda-ci` at `${{ github.job_workflow_sha }}` and invoke `./.github/actions/checkout-siblings`.
  2. Pin `uses: andskur/wurda-ci/.github/actions/checkout-siblings@<40-char-sha>` and update that SHA whenever `checkout-siblings/action.yml` changes.
- **Choice:** Pin `andskur/wurda-ci/.github/actions/checkout-siblings@<40-char-sha>` (currently `3fa7490859d08870f6651bb8390daf5570c10c47`).
- **Reason:** Because `wurda-ci` is a private repository, caller repositories' `GITHUB_TOKEN` cannot check out `wurda-ci` via `actions/checkout`, whereas GitHub Actions natively resolves reusable workflow and composite action `uses:` references across repositories under the same owner. When `checkout-siblings/action.yml` is modified in a future PR, the pin in `rust-ci.yml` and `data-ci.yml` is updated to match.
- **Section:** A3 (Pin every mutable ref)

## 2026-12-18: Block internal tracker ids and personal names in tracked files

- **Date:** 2026-12-18
- **Question:** How to stop internal Linear ticket ids and personal names from reaching repositories that are about to become public, given that agent-written PRs kept adding them to docs.
- **Options:**
  1. Rely on review to catch them.
  2. Add a separate required job.
  3. Add a `git grep` step to jobs that are already required (`fmt-clippy-test` in `rust-ci.yml`, `validate` in `data-ci.yml`, `lint` in this repository's `ci.yml`).
- **Choice:** Add the `git grep` step to the jobs that are already required. The regular expressions are split with `''` inside the shell string so the workflow files do not match themselves.
- **Reason:** No branch protection changes are needed in any caller repository, and the check runs on every PR once a caller bumps its `wurda-ci` pin.
- **Section:** Repository hygiene

## 2026-12-27: Skip duplicate CI runs using tree-keyed marker artifacts

- **Date:** 2026-12-27
- **Question:** How to avoid re-running expensive CI jobs on `main` or manual dispatches when the checked-out git tree already passed the exact same job, without allowing fork spoofing or weakening required checks.
- **Options:**
  1. Skip whole workflows with `paths:` filters or branch filters (breaks required status checks on protected `main`).
  2. Store green SHAs in a cache entry via `actions/cache` (PRs cannot safely share cache writes with `main`, and cache eviction is opaque).
  3. Upload a tiny marker artifact named `green-<job-key>-<tree>` on success and verify `workflow_run.head_repository_id == github.repository_id` in `check` mode via the Artifacts API.
- **Choice:** Use tree-keyed marker artifacts in `.github/actions/already-green/action.yml`, kept for 7 days, with step-level skipping inside each job.
- **Reason:** `git rev-parse HEAD^{tree}` identifies the exact checked-out content (for a pull request, the merge result). Verifying both `head_repository_id` and `repository_id` blocks forged artifacts from forks. Checking `GET /actions/runs/{id}` for the expected workflow `path` (defaulting to the caller from `github.workflow_ref`, or overridden via `allowed-workflows` for cross-workflow reuse such as deploy reading CI markers) and an allowed `event` (`push`, `pull_request`, `schedule`, or `workflow_dispatch`) limits spoofing from unrelated workflows in the same repository. API and git errors fail open (`hit=false`), non-tree inputs (runner label, light vs full, sampled vs full) are encoded into `job-key` or `extra`, and scheduled or `full` runs pass `bypass: true` so caches stay warm and a daily full run always executes.
- **Section:** CI speed and deduplication
