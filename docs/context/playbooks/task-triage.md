# Playbook: Task Triage

## Preconditions
- Task outcome is defined.
- You are in this repo.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/connectors
git status --short --branch
rg -n "<feature-or-symbol>" .
```

## Expected Outputs
- Target crate/files are identified.
- Coupling risk to `vaultara` is identified.

## Abort Criteria
- Scope cannot be bounded to this repo.
- Contract coupling is likely but not reviewed in `change-surface.md`.
