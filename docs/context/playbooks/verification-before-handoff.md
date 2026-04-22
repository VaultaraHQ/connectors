# Playbook: Verification Before Handoff

## Preconditions
- Edits are complete.
- CI-equivalent checks are known.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/connectors
cargo fmt -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Optional packaging parity:
```bash
rustup toolchain install nightly --component rust-src
rustup +nightly target add wasm32-wasip2
./scripts/xtask.sh package --kind connector --out dist
```

## Expected Outputs
- Command results captured.
- Any skipped checks explicitly listed.

## Abort Criteria
- Completion claimed without command evidence.
