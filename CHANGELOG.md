# Changelog

Releases before this repository's own are the upstream tree-sitter/tree-sitter-rust releases up to v0.24.2
(see NOTICE).

## Unreleased

### Build and CI

- Moved the pinned tree-sitter CLI (`devDependencies.tree-sitter-cli`) from 0.27.2 to 0.27.3 and regenerated `src/`.
  The only generated-code difference is the `src/tree_sitter/array.h` template (fixed-width integer types and an
  overflow-safe `_compare_int`); `parser.c`, `grammar.json` and `node-types.json` are byte-identical. The full CSTs of
  all 204 corpus and example inputs are identical. Patch class: no version changes (#36).

## 1.1.0

### Fixed

- A macro invocation whose name is a primitive type name (`i32!(1)`, `str![]`, `bool!{}`) parses instead of failing;
  rustc accepts these names (they are not keywords). The name is an `identifier`, as for any other macro. The trees of
  input that parsed before are unchanged (#33).

### Build and CI

- Removed the C, Go, Node, Python and Swift bindings and their build files; only `bindings/rust` remains
  (ADR-0002). CI tests the Rust binding only; Dependabot checks monthly (#32).

### Documentation

- AGENTS.md no longer says that development is finished: maintenance mode means no new features, and owner-approved
  fixes are released under the SemVer rules (#34).

## 1.0.0

The first release of this repository. It continues tree-sitter/tree-sitter-rust v0.24.2 (commit `77a3747`), with
the generated sources built by tree-sitter CLI 0.27.2 for ABI 15. Changes adopted from upstream pull requests keep their
authors' commits and are named here as "upstream PR N". Behaviour is checked against The Rust Reference; the known
differences are listed in `docs/limitations.md`.

Compared with v0.24.2, 110 of the 1,887 `.rs` files of bitflags, libc, regex, serde and tokio pinned in CI get a
different tree (every node compared, with ranges). None of them gains or loses a parse error. Almost all differences come
from the first two breaking changes below.

### Breaking changes

- `macro_rules`, `!` and the macro name, and `$` and a metavariable's name, are separate tokens, so whitespace and
  comments may separate them (Reference: macros-by-example). Approach from upstream PR 297 by Erick Tryzelaar.
  Migration: the anonymous node `"macro_rules!"` is now two nodes, `"macro_rules"` and `"!"`; queries that match
  `"macro_rules!"` must match `"macro_rules"` (`queries/highlights.scm` is updated). `metavariable` is no longer
  a leaf: it has an anonymous `"$"` child followed by the hidden name token. Its text and range are unchanged unless the
  source puts whitespace after `$`. `macro_rules` stays usable as an identifier (it is a weak keyword).
- The separator of a macro repetition (the `,` of `$($x),*`) is a named `repetition_separator` node in
  `token_repetition` and `token_repetition_pattern`, without surrounding whitespace. By Eduardo Díaz (upstream PR 324).
  Migration: code that counts or indexes the named children of these nodes must expect the new child.
- Trees of some valid input that parsed without an error change, because the old trees were wrong:
  - Block comments compare full code points: a non-ASCII character whose low byte is `/`, `*` or `!` no longer acts
    as a comment delimiter or documentation marker (for example `/*ġ foo */` is no longer an inner doc comment). Fix by
    JZYFC (upstream PR 316); regression inputs from go-treesitter's scanner patch.
  - `..*x` is a prefix range over a dereference instead of `(..) * x`. Fix by Djamel BOUGOUFFA (upstream PR 305).
  - Integer and float literals consume any identifier suffix, as rustc's lexer does: `123c"foo"` is the literal
    `123c` followed by a string, not `123` and a C string. Fix by Dnreikronos (upstream PR 304). Suffixes may start
    with a non-ASCII XID_Start character (Reference: tokens, SUFFIX).
  - A metavariable's name is any identifier or keyword, including non-ASCII and raw identifiers (`$é`, `$r#type`);
    such names were split into `$` and other tokens (Reference: macros-by-example, MacroMatch).

  Migration: re-check queries and tools that rely on the old shapes of these constructs.
- `function_modifiers` has at most one `extern_modifier` child (node types: its children lost multiplicity), because an
  `extern` modifier now comes last, as in Rust (upstream PR 256). Valid Rust has at most one.

Apart from `"macro_rules!"`, no node kind is removed, and no field is removed or renamed (node types contract against
v0.24.2).

### Fixes

Inputs that were errors and now parse:

- A `/*` right after a `/` inside a block comment (as in `//*`) opens a nested comment, as in rustc. Fix by kofta999
  (upstream PR 275).
- `1._method()` is a method call on an integer literal (Reference: tokens, FLOAT_LITERAL). Fix by may (upstream PR
  294).
- `i as T <= f` is a comparison; `<=` no longer starts type arguments after a cast. Fix by Per Larsen (upstream PR
  312).
- `~` in macro token trees. Fix by mrorigo (upstream PR 317).
- Attributes on struct pattern fields (`S { #[cfg(x)] a, .. }`). Fix by nrohilla-fibonacci (upstream PR 319).
- Unit structs with a where clause (`struct S<T> where T: Copy;`). Fix by may (upstream PR 271).
- Rust 2024 `unsafe extern` blocks with `safe` and `unsafe` functions and statics. Fix by may (upstream PR 256);
  `safe` stays usable as an identifier (weak keyword).
- A trailing comma in closure parameters (`|a, b,| a`). Fix by Antonin Delpeuch (upstream PR 282).
- Underscores in `\u{...}` escapes (`'\u{1_F600}'`). Fix by Antonin Delpeuch (upstream PR 283).
- Generic arguments in struct pattern paths (`let Foo::<T> { a } = x;`) (Reference: patterns, struct patterns).
- Whitespace is the Reference's Pattern_White_Space set: U+0085, U+200E, U+200F, U+2028 and U+2029 separate tokens.

Invalid inputs that were accepted and are now errors (Reference: tokens, UNICODE_ESCAPE):

- `\u{...}` escapes that do not start with a hex digit, have more than six hex digits, or are not Unicode scalar values
  (above U+10FFFF or a surrogate).
- The braceless `\uXXXX` escape.

Platform independence: the external scanner classifies digits, identifier characters and whitespace itself instead of
with the C library's locale-dependent `isw*` functions, so Linux, macOS and Windows produce the same trees.

### Node types

- `_declaration_statement` is listed as in v0.24.2 and is now also queryable as a supertype: it is no longer inlined,
  so CLI 0.27.2 keeps it. By Antonin Delpeuch (upstream PR 295).
- Additions: the named `repetition_separator`; the anonymous `"macro_rules"`, `"safe"` and `"~"`; `generic_type` in
  `struct_pattern.type`; `attribute_item` children in `field_pattern`; visibility and modifiers in `foreign_mod_item`.

### Documentation

- `AGENTS.md`, `NOTICE` and ADR-0001 describe the continuation from upstream v0.24.2.
- `docs/upstream-prs.md` records the decision on every upstream pull request open on 2026-12-02.
- `docs/limitations.md`, linked from the README, lists where the grammar knowingly differs from the Rust Reference:
  the external scanner treats every non-ASCII non-whitespace character as an identifier character, and some invalid
  escapes are accepted.
- The README says how to use the grammar from Rust and what is tested.

### Build and CI

- tree-sitter CLI pinned to 0.27.2 (`devDependencies.tree-sitter-cli`), ABI 15 (`ci/tree-sitter-abi.txt`).
  Regenerating v0.24.2 with this CLI left every corpus tree unchanged.
- CI checks that the generated sources match the pin and ABI, runs the binding tests, fuzzes the corpus, parses the
  pinned real-world examples and checks the node types contract against the pull request's base.
- The Rust binding's `tree-sitter` dev-dependency is 0.27.
- Package paths point at this repository (Go module `github.com/wotjr1649/tree-sitter-rust`, CMake and Make homepage).
- The upstream publishing workflow, funding file and issue templates are removed. Registry publishing is disabled.
