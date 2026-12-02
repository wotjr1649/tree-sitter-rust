# Known limitations

The grammar follows [The Rust Reference](https://doc.rust-lang.org/reference/) and rustc. These are the places where it
knowingly does not. None of them changes the tree of valid Rust; each only affects how invalid input is parsed.

## Identifier characters in the external scanner

Where the external scanner (`src/scanner.c`) needs to know whether a character can start or continue an identifier, it
treats every non-ASCII character that is not whitespace as both XID_Start and XID_Continue. rustc uses the Unicode
XID_Start and XID_Continue properties ([identifiers](https://doc.rust-lang.org/reference/identifiers.html)). This
affects two decisions:

- whether a period after an integer literal belongs to a float literal (`1.` followed by `_` or an XID_Start
  character is an integer followed by `.`; FLOAT_LITERAL in [tokens](https://doc.rust-lang.org/reference/tokens.html));
- where a float literal's suffix ends (SUFFIX in [tokens](https://doc.rust-lang.org/reference/tokens.html)).

Valid Rust has no non-ASCII characters outside identifiers, literals and comments except whitespace, so valid code gets
the same tokens as with rustc. For a non-ASCII character that is neither whitespace nor XID (for example `1.€` or
`1.0€`), the error tree can differ from rustc's tokenization. The scanner does not use the C library's `isw*`
functions because their results depend on the platform and the locale. The grammar's own rules (identifiers, integer
literal suffixes) use the exact XID properties.

## Literals

- The value of a `\u{...}` escape is not checked: escapes above U+10FFFF and surrogates are accepted
  ([tokens](https://doc.rust-lang.org/reference/tokens.html), UNICODE_ESCAPE).
- The form `\uXXXX` without braces, which Rust does not have, is accepted in character and string literals.

## Macros

- A metavariable's name matches ASCII `[a-zA-Z_][a-zA-Z0-9_]*`. The Reference allows any identifier or keyword except
  `crate`, and raw identifiers ([macros-by-example](https://doc.rust-lang.org/reference/macros-by-example.html),
  MacroMatch).
