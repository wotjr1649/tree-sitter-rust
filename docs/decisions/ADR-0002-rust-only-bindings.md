# ADR-0002 — Keep only the Rust binding

- Status: proposed 2026-12-03; accepted when the owner merges the pull request that adds it.
- Supersedes: the earlier decision, stated in the README and ADR-0001 (Rust code is the only consumer), to keep the
  other binding templates in the repository untested or smoke-tested only.

## Context

v1.0.0 is released and development is finished: the repository is in maintenance mode. Consumers are Rust programs
that depend on release tags through `bindings/rust`. No Go, Node, Python, Swift or C consumer exists, and the other
binding templates were unmaintained, so they only added CI jobs, dependency updates and stale files.

## Decision

1. `bindings/c`, `bindings/go`, `bindings/node`, `bindings/python` and `bindings/swift` are removed, with
   `go.mod`, `go.sum`, `CMakeLists.txt`, `Makefile`, `Package.swift`, `Package.resolved`, `binding.gyp`,
   `setup.py` and `pyproject.toml`. Only `bindings/rust` remains.
2. `package.json` stays for the pinned `tree-sitter-cli` and lint; `tree-sitter.json` enables only `rust`.
3. CI tests only the Rust binding. Dependabot checks monthly.
4. The grammar name `rust` and the C symbol `tree_sitter_rust` are unchanged. ADR-0001 stays as history.
