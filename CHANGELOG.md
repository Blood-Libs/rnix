# Changelog

All notable changes to `rnix` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Lexer (`token.blood`, `lexer.blood`, `error.blood`):**
  - Complete Nix Expression Language tokenizer with lossless whitespace/comment preservation (`# ...`, `/* ... */`), exact byte spans, and 1-based `(line, col)` coordinates.
  - Full interpolation context stack supporting nested `${...}` inside `"..."`, indented `''...''` strings (with `'''`, `''$`, `''\<char>` escapes), and interpolated paths (`./foo/${bar}/baz`, `/${foo}`, `~/${foo}`).
  - Relative, absolute, home, and `<search>` paths, Nix URIs, leading-zero integer/float edge cases, identifiers `[a-zA-Z_][a-zA-Z0-9_'-]*`, all Nix keywords, and all operators including `|>` and `<|`.
  - Pathological nesting guard (`MAX_DEPTH = 128`) without traps.
- **Parser & Lossless Arena AST (`ast.blood`, `parser.blood`):**
  - Arena-backed lossless AST (`NixTree`, `ExprId`, `ExprNode`, `ExprKind`) covering every Nix expression construct with exact Nix `parser.y` / `rnix-parser` precedence and associativity.
  - Resilient parsing (`parse`, `parse_with_depth`, `parse_bytes`) returning partial AST + `Vec<NixError>`, plus `parse_strict` failing on the first error.
  - Nix `or`-as-identifier contextual rule, `__curPos`, duplicate formal argument detection (`DuplicatedArgs`), and double `@`-bind detection (`UnexpectedDoubleBind`).
  - Exact Nix indented-string dedent and escape unescaping (`dedent_indented_string`, `unescape_string`, `normalize_str_parts`).
- **Canonical Formatter & JSON Export (`format.blood`):**
  - Precedence-aware canonical Nix formatter (`format_nix`, `format_with_options`, `format_expr`) preserving round-trip AST equivalence and idempotence.
  - Compact RFC 8259 JSON AST export (`to_json`, `parse_result_to_json`) backed by `std.json.Writer`.
- **Static Linter (`lint.blood`):**
  - Lexical-scope static analysis implementing `NIX001`–`NIX008` (unused `let`, unused function parameter, redundant/nested `with`, boolean `if` simplification, duplicate attrset keys, unnecessary `rec`, legacy `let { ... }`, empty `inherit;`).
- **Test Suite (`lexer_tests.blood`, `parser_tests.blood`, `format_lint_tests.blood`, `property_tests.blood`):**
  - Upstream tokenizer & parser fixtures from `NixOS/rnix-parser`, indented-string dedent parity tests, all 8 static lint rules, and `std.Tape` property/fuzz tests.
