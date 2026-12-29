# .github

Shared files of the [tf-scaleway-modules](https://github.com/tf-scaleway-modules) organization.

| Path | Purpose |
|---|---|
| `profile/` | Organization profile page |
| `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, issue and pull request templates | [Default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) of every repository |
| `GOVERNANCE.md`, `MAINTAINERS.md` | How decisions are made and by whom |
| `.github/workflows/module-*.yml`, `pr-title.yml` | Shared workflows called by every module |
| `updatecli/` | Dependency updates of every repository |

## Shared workflows

Each module only keeps short workflows that call these. Tool versions come from the `mise.toml` of
the module.

| Workflow | Called on | What it does |
|---|---|---|
| `pr-title.yml` | pull requests | Conventional Commits title |
| `module-ci.yml` | pull requests, `main` | pre-commit, OpenSpec, OpenTofu (validate and unit tests), Terraform, examples, TFLint, Trivy, OSV Scanner |
| `module-release.yml` | `v*` tags | the same CI, the changelog check, then the GitHub release. `dry-run: true` publishes nothing |
| `module-integration.yml` | `main`, `v*` tags, weekly | tests against a Scaleway sandbox; shown as skipped, with a warning, when the keys are missing |
| `module-mirror-gitlab.yml` | `main`, `v*` tags | push to the read-only GitLab backup |

```yaml
jobs:
  ci:
    name: CI
    permissions:
      contents: read
    uses: tf-scaleway-modules/.github/.github/workflows/module-ci.yml@<commit SHA> # vX.Y.Z
```

The rulesets require `CI / Required`, which fails unless every other job of `module-ci.yml` succeeds
(except OSV Scanner, informative). A check added there applies to every module without touching the rulesets.

**Releasing a change:** merge it, tag `main` with `vX.Y.Z`, publish the GitHub release. Updatecli
then proposes the new version in every module. Renaming a job, or removing an input, is a major version.

## Dependency updates

[Updatecli](https://www.updatecli.io/) runs every Monday (`updatecli.yml`). It opens one pull request
per module, with the shared workflows, the pre-commit hooks and the `mise.toml` tools together
(`modules.yaml`). GitHub Actions used directly in a workflow, the tools of this repository and
`github-settings` have their own. A third-party version must be 7 days old.

Try it locally, without changing anything:

```sh
mise install
cd updatecli
UPDATECLI_GITHUB_TOKEN=$(gh auth token) mise exec -- updatecli pipeline diff --config updatecli.d --values values.yaml
```

Setup, once, by an organization owner:

1. Create a GitHub App owned by the organization, without webhook, with the repository permissions
   **Contents**, **Pull requests** and **Workflows** set to *Read and write*.
2. Install it on all the repositories of the organization.
3. In this repository, add the secrets `UPDATECLI_APP_CLIENT_ID` and `UPDATECLI_APP_PRIVATE_KEY` to
   the environment `updatecli` (restricted to `main`).

Until then the workflow fails with an explicit message.
