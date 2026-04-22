# Playbook: Implementation Start

## Preconditions
- Triage is complete.
- Edit boundary is clear.

## Commands
```bash
cd /Users/kgadireddy/Develop/VaultaraHQ/connectors
git status --short --branch
rg -n "<target-symbol-or-flow>" .
```

## Expected Outputs
- Concrete files/modules to edit.
- Validation command list prepared.

## Abort Criteria
- Editing starts before validation list exists.
- Contract surfaces are changed without downstream impact note.
