# tree-sitter-rust

[![CI][ci]](https://github.com/wotjr1649/tree-sitter-rust/actions/workflows/ci.yml)

Rust grammar for [tree-sitter](https://github.com/tree-sitter/tree-sitter).

**Origin.** This owner-maintained repository continues from
[tree-sitter/tree-sitter-rust](https://github.com/tree-sitter/tree-sitter-rust) v0.24.2 (commit `77a3747`) with its full
history ([ADR-0001](docs/decisions/ADR-0001-continue-from-upstream.md)). Defects are fixed here, and later upstream
changes are adopted case by case. See [NOTICE](NOTICE).

Where the grammar knowingly differs from the Rust Reference, see [docs/limitations.md](docs/limitations.md).

It is not published to package registries; the `tree-sitter-rust` packages on crates.io, npm and PyPI belong to the
upstream repository.

## Use from Rust

Depend on a commit of this repository with the `tree-sitter` crate 0.27:

```toml
[dependencies]
tree-sitter = "0.27"
tree-sitter-rust = { git = "https://github.com/wotjr1649/tree-sitter-rust", rev = "<commit>" }
```

`tree_sitter_rust::LANGUAGE` is the language (see `bindings/rust/lib.rs`).

## What is tested

Only the C parser and the Rust binding are verified here:

- `tree-sitter test` runs the corpus in `test/corpus` on Linux, macOS and Windows. CI also fuzzes the corpus and parses
  pinned commits of bitflags, libc, regex, serde and tokio, where only two intentionally invalid libc files may fail.
- CI checks that `src/` is exactly the pinned CLI's output, and that `src/node-types.json` keeps every node kind, field,
  child type and supertype subtype of the pull request's base (`scripts/check-node-types.mjs`).
- `cargo test` builds the Rust binding and loads the language with the `tree-sitter` crate 0.27.

The Python, Go and Swift bindings are built and their template smoke tests run in CI, but they are not otherwise
maintained or verified here. The Node binding is not tested.

## Features

- **Speed** — When initially parsing a file, `tree-sitter-rust` takes around two to three times
  as long as rustc's hand-written parser.

  ```sh
  $ wc -l examples/ast.rs
    2157 examples/ast.rs

  $ rustc -Z unpretty=ast-tree -Z time-passes examples/ast.rs | head -n0
    time:   0.002; rss:   55MB ->   60MB (   +5MB)  parse_crate

  $ tree-sitter parse examples/ast.rs --quiet --time
    examples/ast.rs    6.48 ms        9908 bytes/ms
  ```

  But if you _edit_ the file after parsing it, tree-sitter can generally _update_
  the previous existing syntax tree to reflect your edit in less than a millisecond,
  thanks to its incremental parsing system.

## References

- [The Rust Reference](https://doc.rust-lang.org/reference/) — While Rust does
  not have a specification, the reference tries to describe its working in detail.
  It tends to be out of date.
- [Keywords](https://doc.rust-lang.org/stable/book/appendix-01-keywords.html) and
  [Operators and Symbols](https://doc.rust-lang.org/stable/book/appendix-02-operators.html).

[ci]: https://img.shields.io/github/actions/workflow/status/wotjr1649/tree-sitter-rust/ci.yml?branch=main&logo=github&label=CI
