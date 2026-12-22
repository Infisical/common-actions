# Check workflow security

[`check-workflow-security.yml`](../.github/workflows/check-workflow-security.yml) runs
[zizmor](https://docs.zizmor.sh), a static analyser for GitHub Actions, over the caller's workflows and
actions. It fails on any finding, such as template injection, credentials persisted by
`actions/checkout`, excessive permissions, dangerous triggers or unpinned actions, and reports each one
as an annotation on the PR.

## Use it

Repositories covered by the organization ruleset already run this through
[Required checks](required-checks.md) and need no setup. To run it in another repo, or with your own
inputs, add a workflow to the calling repo:

```yaml
name: "Check workflow security"

on:
    pull_request:

permissions:
    contents: read

jobs:
    check-workflow-security:
        uses: Infisical/common-actions/.github/workflows/check-workflow-security.yml@<sha> # vX.Y.Z
```

Pin the reference to a SHA with its tag comment, like any other action.

Leave out a `paths` filter if you make this a required status check. GitHub never reports a check that
a filter skipped, so PRs that touch no workflow files would wait for it forever. The job is light. It also catches upstream changes, such as a newly published advisory for an action you use, without waiting for a PR that touches workflows.

## Override the config

| Input          | Default         | Purpose                                                                                     |
| -------------- | --------------- | ------------------------------------------------------------------------------------------- |
| `config`       | (none)          | Optional override: path to a zizmor config in the caller repo. If set, the file must exist. |
| `persona`      | `regular`       | Auditing persona: `regular`, `pedantic` or `auditor`.                                       |
| `min-severity` | (none)          | Minimum severity to report: `informational`, `low`, `medium` or `high`.                     |
| `runs-on`      | `ubuntu-latest` | Runner label.                                                                               |

Without `config`, the workflow uses the shared default,
[`zizmor.yml`](../.github/actions/zizmor-default-config/zizmor.yml) in the `zizmor-default-config`
action, even if the caller repo has a `zizmor.yml` or `.github/zizmor.yml` of its own. It keeps zizmor's
default audits and requires every action, including `actions/*` and `github/*`, to be pinned to a SHA,
matching [Check GitHub Action pins](check-action-pins.md).

The workflow loads that action with `uses: $/...`, which GitHub resolves to this repository at the
commit the workflow is running from. The default config therefore always comes from the same SHA you
pinned, and updates only when you bump the pin. 

To silence one finding, prefer an inline comment on the offending line, which works with any config:

```yaml
on:
    pull_request_target: # zizmor: ignore[dangerous-triggers] only labels PRs, never checks out code
```

For anything broader, such as ignoring a rule for a whole file, commit your own config and point at it.
A caller config replaces the shared default completely, so start from a copy of
the [shared default](../.github/actions/zizmor-default-config/zizmor.yml):

```yaml
        with:
            config: .github/zizmor.yml
```

If the file is missing, the job fails instead of falling back to the shared default.

The job summary of each run names the config it used: the shared default or the override path.

See the [zizmor configuration reference](https://docs.zizmor.sh/configuration/) for the format.
