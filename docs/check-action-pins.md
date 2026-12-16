# Check GitHub Action pins

[`check-action-pins.yml`](../.github/workflows/check-action-pins.yml) runs
[pinact](https://github.com/suzuki-shunsuke/pinact) in check-only mode. It fails when an action:

- is not pinned to a full commit SHA,
- has a version comment that is not the tag of that SHA, or
- was released more recently than the minimum age (7 days by default).

## Use it

Add a workflow to the calling repo:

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

Pin the reference to a SHA with its tag comment, like any other action. The check applies to this line too.

Leave out a `paths` filter if you make this a required status check. GitHub never reports a check that
a filter skipped, so PRs that touch no workflow files would wait for it forever. The job is light (a
shallow checkout and a few GitHub API calls per pinned action), so running it on every PR costs little.
It also catches upstream changes, such as a tag being moved to a different commit, without waiting for
a PR that touches workflows.

## Override the config

| Input        | Default         | Purpose                                                                         |
| ------------ | --------------- | ------------------------------------------------------------------------------- |
| `config`     | (none)          | Optional override: path to a pinact config in the caller repo. If set, the file must exist. |
| `config-ref` | `main`          | Ref of this repo to read the shared default config from.                        |
| `min-age`    | (from config)   | Minimum release age in days, passed as pinact's `--min-age`. See below.          |
| `runs-on`    | `ubuntu-latest` | Runner label.                                                                   |

Without `config`, the workflow uses the shared default, [`configs/pinact.yaml`](../configs/pinact.yaml),
even if the caller repo has a `.pinact.yaml` of its own. It checks `.github/workflows/*` and
`.github/actions/*/action.y{a,}ml`, requires actions to be at least 7 days old on every run, and skips
`aquasecurity/*` actions, which pinact cannot verify from Actions runners.

A reusable workflow cannot see the ref it was called at, so the default config is read from `main`
unless you say otherwise. To keep the config in step with the workflow, set `config-ref` to the same
SHA you pin:

```yaml
jobs:
    check-action-pins:
        uses: Infisical/common-actions/.github/workflows/check-action-pins.yml@<sha> # vX.Y.Z
        with:
            config-ref: <sha>
```

To change only the cooldown:

```yaml
        with:
            min-age: 14
```

`min-age` takes precedence over every `min_age` in the config, including per-action `rules[].min_age`
overrides. `0` counts as unset, so it cannot turn the check off. To exempt one action, use a rule in
your own config and leave `min-age` empty.

For anything else, such as extra file patterns or ignore rules, commit your own config and point at it.
A caller config replaces the shared default completely, so start from a copy of
[`configs/pinact.yaml`](../configs/pinact.yaml):

```yaml
        with:
            config: .github/pinact.yaml
```

If the file is missing, the job fails instead of falling back to the shared default.

The job summary of each run names the config it used: the shared default and its ref, or the override path.

See the [pinact config reference](https://github.com/suzuki-shunsuke/pinact#configuration) for the format.
