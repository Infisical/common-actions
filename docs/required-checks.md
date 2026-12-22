# Required checks

[`required-checks.yml`](../.github/workflows/required-checks.yml) runs every shared check with its default
config. An organization ruleset runs it on pull requests, so repositories need no workflow of their own:

- [Check GitHub Action pins](check-action-pins.md)
- [Check workflow security](check-workflow-security.md)

## Set up the ruleset

Under **Require workflows to pass before merging**, add only `required-checks.yml` from this repository, on
`main`. Target branches that change through pull requests, because the rule blocks direct pushes. Use
**Evaluate** mode first to see what would fail.

## Change or add a check

1. Edit or add a `check-*.yml`. For a new check, also add a job to
   [`self-test.yml`](../.github/workflows/self-test.yml), which runs the pull request's version of each
   check on this repository before release.
2. Merge and tag a release.
3. In `required-checks.yml`, update the SHA and version comment, or add a job for the new check. Other
   repositories get the change once this is merged.

Use the full path and SHA in `required-checks.yml`. `$/` and `./` fail in ruleset runs with "workflow was
not found".
