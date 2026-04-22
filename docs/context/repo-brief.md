# Connectors Repo Brief

## Purpose and Non-Goals
**Purpose**
- Own Vaultara connector implementations as Wasm components.
- Automate institution login/data extraction and emit normalized account/transaction data via connector SDK.

**Non-goals**
- Does not own connector SDK/runtime contracts (owned by `vaultara`).
- Does not own credential-manager implementations.

## Entry Points and Safe Start Commands
**Primary files/directories**
- `README.md`
- `Cargo.toml`
- `scripts/xtask.sh`
- `.github/workflows/ci.yml`
- connector crates (`bank-of-america/`, `capitalone/`, `synchrony/`, etc.)

**Safe start commands**
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/connectors
git status --short --branch
cargo fmt -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Cross-Repo Dependencies and Coupling Points
- Depends on local sibling crates from `vaultara`:
  - `connector`
  - `fluxus`
  - `wasix`
- Packaging depends on `xtask` published from `vaultara` and `VAULTARA_CONNECTORS_DIR`.
- SDK/WIT changes in `vaultara` can break connector builds/runtime behavior.

## Active Change Surface
- Active in-flight tree across many connector crates and CI/workspace files.
- Highest churn currently appears in `wellsfargo`, `synchrony`, `capitalone`, `bank-of-america`.

## Common Tasks
- Add/update connector implementation crate.
- Update `[package.metadata.connector]` fields (domains, icons, inputs, browser settings).
- Build nightly `wasm32-wasip2` artifacts.
- Package artifacts with `scripts/xtask.sh`.

## Pitfalls
- Local path dependency mismatch if `vaultara` contracts changed.
- Metadata/domain/input mismatches can fail at runtime install/use.
- Stable checks passing does not guarantee nightly packaging success.

## Verification Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/connectors

cargo fmt -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

rustup toolchain install nightly --component rust-src
rustup +nightly target add wasm32-wasip2
./scripts/xtask.sh package --kind connector --out dist
```
