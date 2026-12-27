# AGENTS.md; crdts-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: RGA CRDT; crdt-demo exercises it, no estate suite.

| Registry | |
|---|---|
| area | data |
| status | support |
| crates.io | `crdts-kit` |
| site | https://crdts-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Requirements | `REQUIREMENTS.md` |
| CRDT document implementation | `src/document.rs` |
| Text CRDT implementation | `src/text.rs` |
| Property-based tests | `tests/proptest.rs` |
| Kani proofs | `tests/kani.rs` |
| Threat model | `THREAT-MODEL.md` |
| Release history | `CHANGELOG.md` |
