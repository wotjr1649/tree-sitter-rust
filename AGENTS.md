# AGENTS.md — tree-sitter-rust

This owner-maintained Rust grammar continues from tree-sitter/tree-sitter-rust. See
[ADR-0001](docs/decisions/ADR-0001-continue-from-upstream.md) for the baseline and how later upstream changes are
adopted. Rust code uses it through `bindings/rust` as a git dependency, with the `tree-sitter` crate 0.27.

## Rules

- Sources are `grammar.js` and the hand-written external scanner `src/scanner.c`. `src/parser.c`,
  `src/grammar.json`, `src/node-types.json` and `src/tree_sitter/*.h` are generated. Regenerate with the pinned CLI
  using the CI generate command (`tree-sitter generate --abi <ABI> --js-runtime native`), commit the generated files
  with the source change and run `tree-sitter test` and `cargo test`. Never edit generated files by hand or by
  post-processing. A generated `parser.c` must not contain the generator's optimize-off pragmas (CI checks it).
- The CLI pin is `devDependencies.tree-sitter-cli` in `package.json`; CI reads it. It tracks the latest stable
  tree-sitter release (`gh release view -R tree-sitter/tree-sitter`). Move it in its own PR: regenerate, compare full
  CSTs on the corpus inputs and record generated-code differences. Identical trees are a patch release; otherwise follow
  the SemVer rules below.
- The ABI is in `ci/tree-sitter-abi.txt`; the CI generate command reads it. The Rust binding's runtime lower bounds are the
  `tree-sitter` dev-dependency and `tree-sitter-language` in `Cargo.toml`.
  Changing the ABI or a runtime lower bound needs the owner's approval and a major release.
- CI's node types contract (`scripts/check-node-types.mjs`) compares `src/node-types.json` with the pull request's
  base. A failure is a breaking schema change: it needs the owner's approval, a major release and migration notes.
- Releases are `vMAJOR.MINOR.PATCH` tags; the latest is the highest `v*` tag (`git ls-remote --tags --sort=-v:refname
  origin 'v*'`; no GitHub Release is required here). Record every change under `Unreleased` in `CHANGELOG.md` and
  every release there.
  - MAJOR: a node kind, field or supertype subtype is removed or renamed, or the CST of valid input that the previous
    release parsed without an error changes. Add migration notes. Valid input: rustc's parser accepts it.
  - MINOR: additions, error-to-ok fixes, accepted invalid input becoming an error, changes to the tree of input that
    is an error before and after (`ERROR` and `MISSING` included), and tree-identical performance work.
  - PATCH: build, tooling and documentation changes, and a CLI-pin move with identical trees.
- The release PR sets the release version in every manifest and its own lockfile entry, including `tree-sitter.json`
  `metadata.version`, and regenerates `src/` because `src/parser.c` embeds that version. Fix PRs change none of them.
- Maintenance mode (ADR-0002): no new features. Fixes are made in owner-approved pull requests and released under the
  SemVer rules above (v1.1.0 added the fix for macro names that look like primitive types). Only the Rust binding is
  kept; do not re-add C, Go, Node, Python or Swift bindings or their build files. Dependabot checks monthly.
- Keep the grammar name `rust` and the C symbol `tree_sitter_rust`.
- Start each fix with a failing corpus case and cite its evidence so the change can be checked against the case that
  motivated it. Keep existing corpus tests passing unless the fix intentionally changes their expectations and records
  why.
- Upstream (tree-sitter/tree-sitter-rust) changes are adopted case by case (ADR-0001): one PR here per adopted upstream
  PR, keeping the original commits' authorship, regenerated with the pinned CLI, with corpus tests and a plain link to
  the original. Record every reviewed upstream PR and its decision in `docs/upstream-prs.md`. Never push, open PRs or
  issues, or comment on the upstream repository or other third-party repositories.
- Preserve commit history so pinned commits remain reachable. Fetch upstream tags with `--no-tags` and an explicit
  destination under local `refs/upstream/` (for example `refs/upstream/v0.24.2`).
- Keep every copyright line in `LICENSE` and the original grammar's attribution in `NOTICE`.
- Agents may prepare branches, commits and pull requests. The owner separately approves every merge, tag, release,
  publication, repository-setting change and deletion. Do not publish to registries.
