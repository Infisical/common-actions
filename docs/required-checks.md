# Required checks

An organization ruleset can run the shared checks on pull requests, so repositories need no workflow of
their own. Each check has its own entry point, so checks can be rolled out one at a time:

| Check | Workflow to select in the ruleset |
| ----- | --------------------------------- |
| [Check GitHub Action pins](check-action-pins.md) | [`required-check-action-pins.yml`](../.github/workflows/required-check-action-pins.yml) |
| [Check workflow security](check-workflow-security.md) | [`required-check-workflow-security.yml`](../.github/workflows/required-check-workflow-security.yml) |

Each entry point runs its check with the default config, pinned to a release.

## Set up a ruleset

1. Create a ruleset for the check in **Evaluate** mode. Target branches that change through pull requests,
   because the rule blocks direct pushes.
2. Under **Require workflows to pass before merging**, add the check's `required-*.yml` from this repository,
   on `main`.
3. Fix what it reports, then set the ruleset to **Active**.

Use a separate ruleset for each check while rolling out, because the enforcement mode applies to the whole
ruleset.

## Change or add a check

1. Edit or add a `check-*.yml`. For a new check, also add a job to
   [`self-test.yml`](../.github/workflows/self-test.yml), which runs the pull request's version of every
   check on this repository before release.
2. Merge and tag a release.
3. Update the SHA and version comment in the check's `required-*.yml`, or add that file for a new check.
   Repositories covered by the ruleset get the change once this is merged. A new check also needs adding to
   a ruleset.

Use the full path and SHA in `required-*.yml`. `$/` and `./` fail in ruleset runs with "workflow was not
found".
