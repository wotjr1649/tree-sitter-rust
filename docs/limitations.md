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

- Escapes are not checked against the literal's kind ([tokens](https://doc.rust-lang.org/reference/tokens.html),
  QUOTE_ESCAPE, ASCII_ESCAPE, BYTE_ESCAPE): a backslash may be followed by any character (`'\q'`), `\x` escapes up to
  `\xFF` are accepted in character and string literals (Rust allows `\x00` to `\x7F` there), and `\u{...}` escapes are
  accepted in byte and byte string literals.
