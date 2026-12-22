# common-actions
Shared CI/CD actions and configurations for Infisical repositories

## Workflows

| Workflow | Purpose |
| -------- | ------- |
| [Required checks](docs/required-checks.md) | Runs all the checks below, pinned to a release. Used by the organization ruleset. |
| [Check GitHub Action pins](docs/check-action-pins.md) | Fails when actions are not pinned to a verified SHA, or are newer than the minimum age. |
| [Check workflow security](docs/check-workflow-security.md) | Fails on security issues in workflows and actions found by zizmor, such as template injection or excessive permissions. |

## Layout

```
.github/
  workflows/   required-checks.yml, one reusable check-*.yml per check, and self-test.yml,
               which runs the checks on this repository's own pull requests. GitHub
               does not load workflows from subfolders.
  actions/     Composite actions, one folder per action with an action.yml. Shared
               configs live next to the action that serves them.
docs/          One page per workflow.
```
