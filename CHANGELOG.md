# Changelog

Releases before this repository's own are the upstream tree-sitter/tree-sitter-rust releases up to v0.24.2
(see NOTICE).

## Unreleased

Planned as v1.0.0, this repository's first release (not tagged yet).

### Breaking changes

- Whitespace and comments may separate `macro_rules`, `!` and the macro name, and `$` and a metavariable name, as in the Reference (macros-by-example). Approach from upstream PR 297 by Erick Tryzelaar. Migration: the anonymous node `"macro_rules!"` is now two nodes, `"macro_rules"` and `"!"`; queries that match `"macro_rules!"` must match `"macro_rules"` instead (`queries/highlights.scm` is updated). `metavariable` is no longer a leaf: it has an anonymous `"$"` child followed by the hidden name token; its text and range are unchanged, so code that reads a metavariable's text is unaffected unless the source puts whitespace after `$`. `macro_rules` remains usable as an identifier (it is a weak keyword).

### Fixes

- Block comments compare full code points, so a non-ASCII character whose low byte is `/`, `*` or `!` no longer acts as a delimiter or documentation marker. Trees of comments containing such characters change, including some that parsed without an error before. Fix by JZYFC ([upstream #316](https://github.com/tree-sitter/tree-sitter-rust/pull/316)); regression cases from go-treesitter's [scanner patch](https://github.com/wotjr1649/go-treesitter/blob/main/tools/gen/patches/rust/0001-block-comment-code-points.patch).
- A `/*` right after a `/` inside a block comment (as in `//*`) opens a nested comment, as in rustc. Fix by kofta999 ([upstream #275](https://github.com/tree-sitter/tree-sitter-rust/pull/275)).
- A method call on an integer literal whose name starts with `_` (`1._method()`) is no longer read as a float literal. Fix by may ([upstream #294](https://github.com/tree-sitter/tree-sitter-rust/pull/294)).
- Integer and float literals consume any identifier suffix, as rustc's lexer does, so `123c"foo"` is a suffixed literal followed by a string instead of `123` and a C string. Fix by Dnreikronos ([upstream #304](https://github.com/tree-sitter/tree-sitter-rust/pull/304)).
- `<=` after a type cast (`i as T <= f`) is a comparison instead of the start of type arguments. Fix by Per Larsen ([upstream #312](https://github.com/tree-sitter/tree-sitter-rust/pull/312)).
- `~` is accepted in macro token trees. Fix by mrorigo ([upstream #317](https://github.com/tree-sitter/tree-sitter-rust/pull/317)).
- Attributes on struct pattern fields (`S { #[cfg(x)] a, .. }`). Fix by nrohilla-fibonacci ([upstream #319](https://github.com/tree-sitter/tree-sitter-rust/pull/319)).
- Unit structs with a where clause (`struct S<T> where T: Copy;`). Fix by may ([upstream #271](https://github.com/tree-sitter/tree-sitter-rust/pull/271)).
- `unsafe extern` blocks and `safe`/`unsafe` functions and statics in them (Rust 2024), without a grammar conflict. Fix by may ([upstream #256](https://github.com/tree-sitter/tree-sitter-rust/pull/256)).
- Closure parameter lists accept a trailing comma (`|a, b,| a`). Fix by Antonin Delpeuch ([upstream #282](https://github.com/tree-sitter/tree-sitter-rust/pull/282)).
- Underscores in `\u{...}` escapes of character and string literals (`'\u{1_F600}'`). Fix by Antonin Delpeuch ([upstream #283](https://github.com/tree-sitter/tree-sitter-rust/pull/283)).
- `..*x` is a prefix range over a dereference instead of `(..) * x`. Fix by Djamel BOUGOUFFA ([upstream #305](https://github.com/tree-sitter/tree-sitter-rust/pull/305)).
- Whitespace is the Rust Reference's Pattern_White_Space set (U+0085, U+200E, U+200F, U+2028 and U+2029 separate tokens). The external scanner classifies digits, identifier characters and whitespace itself instead of with the C library's locale-dependent `isw*` functions, so trees no longer depend on the platform. Literal suffixes may start with a non-ASCII XID_Start character, and a `\u{...}` escape must start with a hex digit.
- Struct patterns accept generic arguments on the last path segment (`let Foo::<T> { a } = x;`), as tuple struct patterns already did (Reference: patterns, struct patterns).
- A `\u{...}` escape in character and string literals accepts at most six hex digits (Reference: tokens, UNICODE_ESCAPE); longer escapes are errors.
- A metavariable name is any identifier or keyword, including non-ASCII identifiers and raw identifiers (`$é`, `$r#type`), as MacroMatch in the Reference allows (macros-by-example).
- A `\u{...}` escape must be a Unicode scalar value: values above U+10FFFF and surrogates (U+D800 to U+DFFF) are errors (Reference: tokens, UNICODE_ESCAPE).
- The braceless `\uXXXX` escape, which Rust does not have, is an error in character and string literals (Reference: tokens, UNICODE_ESCAPE).

### Additions

- A named `repetition_separator` node for the separator of a macro repetition (the `,` of `$($x),*`); it no longer includes surrounding whitespace. By Eduardo Díaz ([upstream #324](https://github.com/tree-sitter/tree-sitter-rust/pull/324)).
- `_declaration_statement` is a supertype again (no longer inlined), so queries can match `(_declaration_statement)` and `src/node-types.json` lists it. By Antonin Delpeuch ([upstream #295](https://github.com/tree-sitter/tree-sitter-rust/pull/295)).

### Documentation

- `docs/upstream-prs.md` records every open upstream pull request reviewed on 2026-12-02 and the decision taken.
- `docs/limitations.md`, linked from the README, lists where the grammar knowingly differs from the Rust Reference: the external scanner treats every non-ASCII non-whitespace character as an identifier character, and some invalid escapes and metavariable names are accepted.

### Build and CI

- Pin tree-sitter CLI 0.27.2 and regenerate with ABI 15. Parse trees are unchanged on every corpus input;
  `src/node-types.json` no longer lists the `_declaration_statement` supertype, which is inlined and never appears in
  trees (CLI 0.27.2 ignores it).
- Owner repository scaffolding: AGENTS.md, NOTICE, ADR-0001, CI that checks the generated sources against the CLI pin
  and ABI, corpus fuzzing and pinned real-world examples. The upstream publishing workflow, funding file and issue
  templates are removed.
- The Rust binding's `tree-sitter` dev-dependency moves from 0.25 to 0.27.
- CI checks the node types contract: `src/node-types.json` is compared with the pull request's base and the job fails on removed kinds, fields, children, types or supertype subtypes, lost multiplicity and newly required entries (`scripts/check-node-types.mjs`, from tree-sitter-java).
- The Go module path, the Go binding test import and the CMake and Make homepage URLs point at this repository (`github.com/wotjr1649/tree-sitter-rust`). The README says what is tested.
