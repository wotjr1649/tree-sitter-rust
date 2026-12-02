# ADR-0001 — Continue from tree-sitter-rust v0.24.2

- Status: proposed 2026-12-02; accepted when the owner merges the pull request that adds it.
- Origin: `tree-sitter/tree-sitter-rust` v0.24.2 at `77a3747266f4d621d0757825e6b11edcbf991ca5`

## Context

The owner needs a Rust grammar whose defects can be fixed and released without waiting for the upstream repository,
which has many open pull requests. Rust code uses the grammar through `bindings/rust` as a git dependency with the
`tree-sitter` crate 0.27.

## Decision

1. The owner maintains this repository, continued from upstream v0.24.2 (`77a3747`) with its full history and MIT
   notices. The local ref `refs/upstream/v0.24.2` records the imported release outside `refs/tags`. History is never
   rewritten, so consumers can keep pinning reachable commits.
2. Fixes are made here. Each starts with a failing corpus case (AGENTS.md).
3. Later upstream changes are adopted case by case, never synchronized wholesale. Each adopted upstream pull request is
   its own pull request here: it keeps the original commits' authorship, credits the author, links the original as a
   plain link, is regenerated with this repository's CLI pin and keeps or adds corpus tests. Where an upstream change
   and a fix here address the same defect, the better one is kept and both are credited. Every reviewed upstream pull
   request and its decision are recorded in `docs/upstream-prs.md`. Nothing is posted to the upstream repository.
4. The baseline generator is tree-sitter CLI 0.27.2 (`devDependencies.tree-sitter-cli`), ABI 15
   (`ci/tree-sitter-abi.txt`) and the native JavaScript runtime. Regenerating v0.24.2 with it leaves every corpus CST
   unchanged.
5. Versions follow the SemVer rules in AGENTS.md. No version is tagged yet: the manifests keep 0.24.2 until a release
   PR, and the owner approves each tag and release separately. Registry publishing is disabled; the
   `tree-sitter-rust` packages on crates.io, npm and PyPI belong to the upstream repository.
