# Third-Party Notices and Upstream Attribution

`rnix` (`github:Blood-Libs/rnix`) is an independent, clean-room port written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### NixOS/rnix-parser
- **Repository:** <https://github.com/NixOS/rnix-parser>
- **Studied Commit SHA:** `2be25102e0016e4433d54b762eaccd14da9a0a1b` (crate version `0.15.1`)
- **Original License:** MIT License
- **Original Author / Copyright:** Copyright (c) 2018 jD91mZM2 (`me@krake.one`) and the `NixOS/rnix-parser` contributors
- **Scope Ported & Adapted:**
  - Complete Nix tokenizer context stack (strings, indented `''...''` strings, `${...}` nested interpolation, relative, absolute, home, and search paths with interpolation, URIs, leading-zero integer/float edge cases, comments, trivia preservation)
  - Recursive-descent Nix expression parser matching `rnix-parser` and Nix `parser.y` precedence, associativity, `or`-as-identifier quirk, `__curPos`, pipe operators (`|>`, `<|`), and error recovery
  - Indented string dedent and escape-sequence normalization algorithm (`ast/str_util.rs`)
  - Test fixture suite adapted from `test_data/tokenizer/` and `test_data/parser/`

## Additional Specifications & Tooling References

### Nix Expression Language Grammar
- **Reference:** Nix Manual — Nix Expression Language (`parser.y` / `lexer.l`), <https://nix.dev/manual/nix/>
- **Scope:** Expression precedence table, indented string indentation stripping, path/URI lexing rules, and attribute set / `let` / `rec` / `with` lexical scoping semantics.

### Static Lint Rules (`NIX001`–`NIX008`)
- **Inspiration:** Common Nix static analysis rules popularized by `deadnix` (unused `let` bindings and unused function parameters) and `statix` (redundant/nested `with`, boolean `if` simplification, duplicate attribute keys, unnecessary `rec`, legacy `let { ... }`, empty `inherit;`). Implemented cleanly from scratch over the `rnix` arena AST.

## Independence Notice

This repository contains no Rust source code from `NixOS/rnix-parser`; all `.blood` modules were written independently in idiomatic Blood `v0.0.26` while preserving MIT license compatibility and upstream attribution. This project is not affiliated with or endorsed by the NixOS Foundation.
