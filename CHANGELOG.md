# Changelog

Releases before this repository's own are the upstream tree-sitter/tree-sitter-rust releases up to v0.24.2
(see NOTICE).

## Unreleased

### Build and CI

- Pin tree-sitter CLI 0.27.2 and regenerate with ABI 15. Parse trees are unchanged on every corpus input;
  `src/node-types.json` no longer lists the `_declaration_statement` supertype, which is inlined and never appears in
  trees (CLI 0.27.2 ignores it).
- Owner repository scaffolding: AGENTS.md, NOTICE, ADR-0001, CI that checks the generated sources against the CLI pin
  and ABI, corpus fuzzing and pinned real-world examples. The upstream publishing workflow, funding file and issue
  templates are removed.
- The Rust binding's `tree-sitter` dev-dependency moves from 0.25 to 0.27.
