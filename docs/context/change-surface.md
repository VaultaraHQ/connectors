# Connectors Change Surface

## 1) SDK/WIT Coupling to `vaultara`
High-risk dependencies from `Cargo.toml`:
- `connector = { path = "../vaultara/connector/connector" }`
- `fluxus = { path = "../vaultara/fluxus/fluxus" }`
- `wasix = { path = "../vaultara/wasix/wasix" }`

Any API/signature/metadata expectations changed in those crates can break this repo.

## 2) Packaging Coupling
- Packaging path: `scripts/xtask.sh`
- Required env: `VAULTARA_CONNECTORS_DIR`
- Upstream tool source: `xtask` from `VaultaraHQ/vaultara`

## 3) CI Gate Coupling
Current CI pipeline enforces:
- `cargo fmt -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
- nightly + `wasm32-wasip2`
- `./scripts/xtask.sh package --kind connector --out dist`

## 4) Runtime Metadata Coupling
Connector metadata and outputs must stay compatible with host expectations in `vaultara`.

## Risk Levels
- Critical: SDK/WIT contract changes.
- High: packaging flow or metadata schema changes.
- Medium: CI gate changes.
- Low: non-contract docs or comments.
