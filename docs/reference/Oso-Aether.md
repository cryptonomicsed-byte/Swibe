# Reference: Oso-Aether → Swibe

Status: reference-only (absorbed). Per `canonical-repos.md` / `canonical-map.json`.
Do not develop the source repo; port work happens here.

- Source: https://github.com/cryptonomicsed-byte/Oso-Aether
- Pinned SHA: `6e49bbf` (verify: `git -C <checkout> cat-file -t 6e49bbf`)
- Priority: HIGHEST of the Swibe family — canonical-repos.md: "Oso-Aether's Rust
  parser is the piece worth merging first."
- License: source README claims MIT; ECC license field is unset. CONFLICT — do not
  port anything outside the repo until Bino confirms the license (same conflict as
  The-Aether).

## Take

- The Rust parser/interpreter, path to WASM as the integration target.
- The strict birth/think/act surface (the lifecycle API contract).
- The parser/interpreter test suite.

## Do not take

- The Next.js/Sui/Walrus application wholesale — it duplicates infrastructure Swibe
  already has; take the engine, not the app shell.
- Sui/Walrus client code and network config until the settlement decision (D-65) lands.
- Anything under a path whose license cannot be shown (see conflict above).

## Known ECC conflict (flagged, not fixed here)

- Oso-Aether's ECC entry says `canonical:true` AND `merged_into:Swibe` — mutually
  inconsistent. The canonical map is the authority: Oso-Aether is absorbed into Swibe.
  ECC disposition needs reconciliation in the ECC gap audit.
