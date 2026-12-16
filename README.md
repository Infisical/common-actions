# common-actions
Shared CI/CD actions and configurations for Infisical repositories

## Layout

```
.github/
  workflows/   Reusable workflows (on: workflow_call). GitHub only loads them from here.
  actions/     Composite actions, one folder per action with an action.yml.
configs/       Shared default configs that the workflows read at run time.
docs/          One page per shared workflow or action.
```

## Workflows

| Workflow | Purpose |
| -------- | ------- |
| [Check GitHub Action pins](docs/check-action-pins.md) | Fails when actions are not pinned to a verified SHA, or are newer than the minimum age. |
