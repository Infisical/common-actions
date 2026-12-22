# common-actions
Shared CI/CD actions and configurations for Infisical repositories

## Layout

```
.github/
  workflows/   Reusable workflows (on: workflow_call). GitHub only loads them from here.
  actions/     Composite actions, one folder per action with an action.yml. Shared
               configs live next to the action that serves them.
docs/          One page per shared workflow or action.
```

## Workflows

| Workflow | Purpose |
| -------- | ------- |
| [Check GitHub Action pins](docs/check-action-pins.md) | Fails when actions are not pinned to a verified SHA, or are newer than the minimum age. |
| [Check workflow security](docs/check-workflow-security.md) | Fails on security issues in workflows and actions found by zizmor, such as template injection or excessive permissions. |
