# common-actions
Shared CI/CD actions and configurations for Infisical repositories

## Workflows

| Workflow | Purpose |
| -------- | ------- |
| [Required checks](docs/required-checks.md) | Entry points that run the checks below from an organization ruleset, one per check. |
| [Check GitHub Action pins](docs/check-action-pins.md) | Fails when actions are not pinned to a verified SHA, or are newer than the minimum age. |
| [Check workflow security](docs/check-workflow-security.md) | Fails on security issues in workflows and actions found by zizmor, such as template injection or excessive permissions. |

## Layout

```
.github/
  workflows/   GitHub does not load workflows from subfolders, so the prefix shows the role:
                 check-*.yml      Reusable workflow, one per check.
                 required-*.yml   Entry point for an organization ruleset, one per check.
                 self-test.yml    Runs every check on this repository's own pull requests.
  actions/     Composite actions, one folder per action with an action.yml. Shared
               configs live next to the action that serves them.
docs/          One page per workflow.
```
