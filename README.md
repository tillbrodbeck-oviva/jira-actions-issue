# Minimal Reproduction Case for act Composite Action Parsing Issue

## Issue

`act` fails to parse composite actions that contain:
1. `uses:` statements within composite action steps
2. `${{ secrets.GITHUB_TOKEN }}` references

## Error

When running `act workflow_dispatch -W .github/workflows/test.yml -j test`, the following error occurs:

```
Line: 5 Column 3: Failed to match container-runs: Line: 6 Column 3: Unknown Property steps
Line: 5 Column 3: Failed to match node-runs: Line: 6 Column 3: Unknown Property steps
Line: 5 Column 3: Failed to match plugin-runs: Line: 5 Column 3: Unknown Property using
Line: 6 Column 3: Unknown Property steps
Line: 5 Column 3: Failed to match composite-runs: Line: 7 Column 7: Failed to match run-step: Line: 8 Column 7: Unknown Property uses
Line: 9 Column 7: Unknown Property with
Line: 7 Column 7: Failed to match uses-step: Line: 10 Column 16: Unknown Variable Access secrets
```

## Reproduction Steps

1. Install `act` (tested with version 0.2.82)
2. Initialize git repository: `git init && git add . && git commit -m "init"`
3. From this directory, run:
   ```bash
   act workflow_dispatch -W .github/workflows/test.yml -j test
   ```

## Expected Behavior

The composite action should be parsed and executed successfully.

## Actual Behavior

`act` fails to parse the action with errors about:
- Unknown Property `uses` at line 53
- Unknown Variable Access `secrets` at line 55

## Files

- `minimal-action/action.yml` - Minimal composite action that reproduces the issue
- `.github/workflows/test.yml` - Workflow that uses the composite action
