# Check GitHub Action pins

[`check-action-pins.yml`](../.github/workflows/check-action-pins.yml) runs
[pinact](https://github.com/suzuki-shunsuke/pinact) in check-only mode. It fails when an action:

- is not pinned to a full commit SHA,
- has a version comment that is not the tag of that SHA, or
- was released more recently than the minimum age (14 days by default).

## Use it

Repositories covered by the organization ruleset already run this through
[Required checks](required-checks.md) and need no setup. To run it in another repo, or with your own
inputs, add a workflow to the calling repo:

```yaml
name: "Check GitHub Action pins"

on:
    pull_request:

permissions:
    contents: read

jobs:
    check-action-pins:
        uses: Infisical/common-actions/.github/workflows/check-action-pins.yml@<sha> # vX.Y.Z
```

Pin the reference to a SHA with its tag comment, like any other action.

Leave out a `paths` filter if you make this a required status check. GitHub never reports a check that
a filter skipped, so PRs that touch no workflow files would wait for it forever. The job is light (a
shallow checkout and a few GitHub API calls per pinned action), so running it on every PR costs little.
It also catches upstream changes, such as a tag being moved to a different commit, without waiting for
a PR that touches workflows.

## Override the config

| Input        | Default         | Purpose                                                                         |
| ------------ | --------------- | ------------------------------------------------------------------------------- |
| `config`     | (none)          | Optional override: path to a pinact config in the caller repo. If set, the file must exist. |
| `min-age`    | (from config)   | Minimum release age in days, passed as pinact's `--min-age`. See below.          |
| `runs-on`    | `ubuntu-latest` | Runner label.                                                                   |

Without `config`, the workflow uses the shared default,
[`pinact.yaml`](../.github/actions/pinact-default-config/pinact.yaml) in the `pinact-default-config` action,
even if the caller repo has a `.pinact.yaml` of its own. It has no `files:` block, so pinact uses its
built-in patterns from the caller's checkout: `.github/workflows/*.y{a,}ml`, and `action.y{a,}ml` at the
root and up to three directories deep (which covers `.github/actions/<name>/action.y{a,}ml`). It requires
actions to be at least 14 days old on every run, and skips
`aquasecurity/*` actions, which pinact cannot verify from Actions runners, as well as references to
`Infisical/common-actions` itself.

The workflow loads that action with `uses: $/...`, which GitHub resolves to this repository at the
commit the workflow is running from. The default config therefore always comes from the same SHA you
pinned, and updates only when you bump the pin. This needs runner 2.336.0 or newer and is not
available on GitHub Enterprise Server.

To change only the cooldown:

```yaml
        with:
            min-age: 30
```

`min-age` takes precedence over every `min_age` in the config, including per-action `rules[].min_age`
overrides. `0` counts as unset, so it cannot turn the check off. To exempt one action, use a rule in
your own config and leave `min-age` empty.

For anything else, such as extra file patterns or ignore rules, commit your own config and point at it.
A caller config replaces the shared default completely, so start from a copy of
the [shared default](../.github/actions/pinact-default-config/pinact.yaml):

```yaml
        with:
            config: .github/pinact.yaml
```

If the file is missing, the job fails instead of falling back to the shared default.

pinact reads `files[].pattern` relative to the directory of the config file, not the repo root. With a
config at `.github/pinact.yaml`, write `workflows/*.yml`, not `.github/workflows/*.yml`:

```yaml
# .github/pinact.yaml
files:
  - pattern: workflows/*.yml     # matches .github/workflows/*.yml
  - pattern: actions/*/action.yml
```

The simplest option is to leave `files:` out, as the shared default does, and let pinact use its
built-in patterns.

The job summary of each run names the config it used: the shared default or the override path.

See the [pinact config reference](https://github.com/suzuki-shunsuke/pinact#configuration) for the format.
