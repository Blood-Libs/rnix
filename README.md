# rnix (Pure Blood `v0.0.26`)

Pure Blood implementation of a lossless **Nix Expression Language** lexer, arena AST parser, canonical formatter, indented-string normalizer, RFC 8259 JSON exporter, and static analyzer/linter (`NIX001`–`NIX008`), ported from [`NixOS/rnix-parser`](https://github.com/NixOS/rnix-parser).

- **100% pure:** `caps: []`, zero `unsafe`, zero `extern service`, zero OS/disk I/O, zero external dependencies (only `std`).
- **Portable:** runs identically on native LLVM targets, the Blood BIR VM (`--engine vm`), and freestanding `wasm32-unknown-unknown`.
- **Resilient & DoS-safe:** bounded nesting depth (`MAX_DEPTH = 128`), `std.SecureMap` for untrusted identifier/attrset tables, lossless token reconstruction (`tree.reconstruct() == src`), and trap-free error recovery on arbitrary byte streams.

## Installation

Add `rnix` to your `package.blood` via Git:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "rnix"
            source: .Git { url: "https://github.com/Blood-Libs/rnix.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Parse, Format, and Export AST JSON

```blood
namespace example

pub fn demo() -> str fails { rnix.NixError } {
    let src: str = "{ pkgs, lib }: let x = 1 + 2 * 3; in pkgs.hello // { inherit x; }"
    let tree: rnix.NixTree = rnix.parse_strict(src)?

    // Byte-for-byte lossless reconstruction (preserves comments & whitespace)
    assert tree.reconstruct() == src

    // Canonical round-trip formatting
    let formatted: str = rnix.format_nix(tree)
    let reparsed: rnix.NixTree = rnix.parse_strict(formatted)?
    assert rnix.ast_equiv(tree, reparsed)

    // RFC 8259 JSON AST export via std.json.Writer
    rnix.to_json(tree)
}
```

### Resilient Parsing & Indented Strings (`'' ... ''`)

```blood
namespace example

pub fn inspect_partial(src: str) -> u64 {
    // Returns partial arena AST plus all recovered lexical/syntactic errors
    let res: rnix.ParseResult = rnix.parse(src)
    res.errors.len()
}

pub fn dedent_example() -> str {
    rnix.dedent_indented_string("''\n  hello\n    world\n''")
    // => "hello\n  world\n"
}
```

### Static Linter (`NIX001`–`NIX008`)

```blood
namespace example

pub fn check_nix(src: str) -> Vec<rnix.LintDiagnostic> {
    rnix.lint_source(src)
}
```

| Code | Severity | Description |
|---|---|---|
| `NIX001` | Warning | Unused `let` binding (respects mutual recursion, shadowing, `inherit`, dynamic keys; ignores `_`-prefixed names) |
| `NIX002` | Warning | Unused function parameter (`x:`, `{ a, b }:`, `@args`; ignores `_`-prefixed names; tracks defaults referencing sibling params) |
| `NIX003` | Warning | Redundant `with` (no free variables resolved through it) or nested `with` shadowing an enclosing `with` scope |
| `NIX004` | Warning | Boolean `if` simplification (`if cond then true else false` / `if cond then false else true`, skipping locally shadowed `true`/`false`) |
| `NIX005` | Error | Duplicate static attribute key in the same attrset or `let` block (`{ a = 1; a = 2; }`, `{ a.b = 1; a.b = 2; }`, `{ inherit a; a = 1; }`) |
| `NIX006` | Warning | Empty `rec { }` or `rec { ... }` with zero self-references |
| `NIX007` | Warning | Obsolete legacy `let { body = ...; }` expression |
| `NIX008` | Warning | Empty `inherit;` or `inherit (src);` statement |

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `error.blood` | `Span`, `LineCol`, `line_col_at`, `NixErrorKind`, `NixError` |
| `token.blood` | All 59 Nix `TokenKind` variants (`TOKEN_*`), `Token`, trivia/literal/fn-arg predicates |
| `lexer.blood` | Context-stack Nix lexer (`StringBody`, `StringEnd`, `Interpol`, `InterpolStart`, `Path`), `MAX_DEPTH = 128`, `tokenize`, `tokenize_with_errors`, `tokenize_strict` |
| `ast.blood` | Arena AST (`NixTree`, `ExprId`, `ExprNode`, `ExprKind`, `BinOpKind`, `UnaryOpKind`, `PathKind`, `Attr`, `Entry`, `Pattern`, `Param`), `unescape_string`, `dedent_indented_string`, `normalize_str_parts`, `parse_nix_int`, `parse_nix_float`, `ast_equiv` |
| `parser.blood` | Recursive-descent Nix parser with exact `parser.y` / `rnix-parser` precedence, iterative right-assoc/unary folding, `or`-as-ident quirk, `__curPos`, pipe ops, error recovery (`parse`, `parse_strict`, `parse_bytes`, `parse_with_depth`) |
| `format.blood` | Canonical Nix formatter (`format_nix`, `format_with_options`, `format_expr`) and RFC 8259 JSON export (`to_json`, `parse_result_to_json`) via `std.json.Writer` |
| `lint.blood` | Lexical-scope static analyzer implementing `NIX001`–`NIX008` (`lint`, `lint_source`) |

## Parity vs Upstream (`NixOS/rnix-parser` `2be25102`)

| Area | Status | Notes |
|---|---|---|
| Full Nix tokenizer & context stack | Full | Strings, `''...''` escapes, nested `${...}`, absolute, relative, home, and search paths, interpolated paths, URIs, `#` and `/* */` comments, leading-zero int/float rules |
| Full Nix expression grammar & precedence | Full | Lambdas, `@` patterns (`args@{...}` / `{...}@args`), defaults `?`, `...`, `let/in`, legacy `let`, `with`, `assert`, `if/then/else`, `rec`, `inherit`, dynamic attrpaths, `Select`/`or`, `HasAttr`, `Apply`, `List`, `__curPos`, `|>`/`<|`, all unary & binary ops |
| Lossless source preservation | Full | Complete token stream with byte spans & line/col; `tree.reconstruct() == src` verified across valid, comment-heavy, and malformed inputs |
| Error recovery & recursion guard | Full | `parse()` collects partial AST + `Vec<NixError>`; `parse_strict()` fails on first error; `MAX_DEPTH = 128` prevents stack exhaustion |
| Indented string dedent & unescape | Full | Matches Nix spec and `rnix-parser/src/ast/str_util.rs` test suite |
| Rowan green/red incremental reparsing tree | Adapted | Replaced with a pure Blood arena (`Vec<ExprNode>` + `Vec<Token>`) tailored to Blood's ownership model (no RC/Arc pointers) |
| Canonical formatter & JSON AST export | Added | Round-trip AST-equivalent formatter (`format_nix`) + `std.json.Writer` export (`to_json`) |
| Static analyzer (`NIX001`–`NIX008`) | Added | `deadnix`/`statix`-inspired lexical-scope linter over the arena AST |

## Known Limitations

- **Formatting comments:** `format_nix` formats the semantic AST canonically (round-trip AST-equivalent); preserving inline comments during pretty-printing is left for a future release (comments remain accessible via `tree.comments()` and `tree.reconstruct()`).
- **Non-UTF-8 byte inputs:** `parse_bytes` decodes invalid UTF-8 lossily and emits `.InvalidUtf8` rather than supporting raw non-UTF-8 bytes inside Nix string literals.
- **No Nix evaluator:** `rnix` is a parser, formatter, and static analyzer (like upstream `NixOS/rnix-parser`), not a Nix runtime evaluator.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Dual-attributed under the **MIT License** — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
Independent Blood port inspired by and aligned with [`NixOS/rnix-parser`](https://github.com/NixOS/rnix-parser) (commit `2be25102e0016e4433d54b762eaccd14da9a0a1b`, Copyright © 2018 jD91mZM2 & contributors).
