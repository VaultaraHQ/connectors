# Playbook: Release and Packaging Flow

## Preconditions
- Release target is clear.
- `xtask` is installed.

## Commands
```bash
cargo install xtask --git https://github.com/VaultaraHQ/vaultara --branch main --locked

cd /Users/kgadireddy/Develop/VaultaraHQ/connectors
./scripts/xtask.sh package --kind connector --out dist
```

## Expected Outputs
- `dist/` contains connector artifacts.
- Artifacts are generated with expected metadata.

## Abort Criteria
- `xtask` missing.
- Nightly target/setup required but unavailable.
- `dist` generation fails.
