# R-Swibe-01 core-language plan

Plan only. This pull request does not port the parser, does not rewrite the npm package, and does not tick the checklist row. Bino still has to approve the plan. The row's acceptance line is "Plan follows the polyglot rules; Bino approves."

## What the row asks

Port the parser and the intermediate representation to Èṣù Rust, emit WebAssembly, and keep JavaScript as a thin wrapper. The eco map's one-line plan is "Port the parser/IR to Rust; keep JS as a thin wrapper." The row records the mix as JavaScript 76%, TypeScript 11%, JSX 10%, CSS 1% (GitHub's language scan).

A whole-tree byte count of this checkout on 2026-12-08, docs included, is JavaScript 47%, JSON 15%, Markdown 15%, TypeScript 7%, JSX 6%. Line count of the `.js` files is 34,131. The eco note still says "26k JS, published on npm." The package on `main` is `@bino-elgua/swibe` version 3.4.3, and the `swibe` command is `src/index.js`.

## What the compiler is today

The language pipeline is JavaScript:

- `src/lexer.js` tokenizes source (keywords include `fn`, `spawn`, `struct`, `match`, and the rest of the core set).
- `src/parser.js` (`Parser`, `ASTNode`, 2,236 lines) builds the AST.
- `src/ir-generator.js` (`IRGenerator`) turns that AST into a small IR: `version`, `module`, `functions`, `types`, `constants`.
- `src/compiler.js` walks the AST and calls one backend per target. It already imports `genRust` from `src/backends/rust.js` and a WASM backend.
- `src/index.js` is the command. With no args it starts a REPL. `swibe compile` defaults the target to `javascript`.

Two files are easy to confuse with this port, and they are not it:

- `src/backends/rust.js` prints Rust source as one compile target. The compiler that prints it is still JavaScript. Porting the parser does not mean "turn on the Rust backend."
- `src/backends/wasm.js` prints WebAssembly text (WAT) from the JavaScript AST. That is a sketch of an output, not a Rust compiler.
- `src/intent-parser.js` is a REPL shortcut from loose wording to Swibe source. It is not `src/parser.js`.
- `examples/Cargo.toml` is a sample Rust agent binary. It is not the Swibe compiler.

## Polyglot rules this plan follows

From the eco overview on ECC main `453ee7b8`:

- Èṣù is Rust. It is the steward and the gate. Another language's client must not bypass it.
- Àṣẹ is the Rust-to-WebAssembly sandbox target. It must not be treated as a source language.
- The human layer (TypeScript, and the JavaScript command people type) may present and receive. It must not control the agent.

So Rust becomes the compiler (lexer, parser, IR). WebAssembly is something that compiler emits later. JavaScript does not stay the thing that decides the program.

## What moves, later, after this plan is approved

1. Treat the IR in `src/ir-generator.js` as the contract: `version`, `module`, `functions`, `types`, `constants`. Write that shape down with one fixture program. No behavior change in that step.
2. A Rust lexer and parser accept the same programs `src/parser.js` accepts, and they produce the same IR `IRGenerator.generate` produces.
3. `src/index.js` stays the `swibe` command people already have, but `compile` calls that Rust tool. JavaScript becomes the wrapper. The default target stays explicit. This row does not flip the default to WASM.
4. Only after the parser and IR match, WASM emission moves behind the Rust compiler. `src/backends/wasm.js` can stay as a comparison until the bytes match. WASM is an output, not a new source language.
5. Leave the other backends, including `src/backends/rust.js`, in JavaScript for this row. They are code generators. Rewriting them is not the parser port. The npm package stays published as it is until the wrapper is the only JavaScript on the compile path.

## What stays out

- A rewrite of the 34,131 lines of JavaScript.
- Signing, wallets, and chain calls inside the compiler core. The Rust backend already sketches those. They are not Èṣù's compiler job, and they are not part of this row.
- Checklist ticks, ECC gate files, and any deploy.

## What this pull request does not do

It adds this document and nothing else. No parser change, no package change, no checklist edit.
