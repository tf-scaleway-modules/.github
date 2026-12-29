# Contributing to TF Scaleway Modules

Thanks for helping. Every module in this organization follows the same workflow, described
here once. A module's own `README.md`, `AGENTS.md` or `TESTING.md` may add specifics.

New here? Pick a [good first issue](https://github.com/search?q=org%3Atf-scaleway-modules+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues).
How decisions are made and how to become a maintainer: [governance](GOVERNANCE.md).

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Security issues
never go in public issues: see the [security policy](SECURITY.md).

## Where things go

| You want to | Go to |
|---|---|
| Ask a question, share a use case, propose a new module | [Organization discussions](https://github.com/orgs/tf-scaleway-modules/discussions) |
| Report a bug in a module | That module's **Issues** tab, "Bug report" form |
| Ask for a feature in a module | That module's **Issues** tab, "Feature request" form |
| Report a vulnerability | That module's **Security** tab, "Report a vulnerability" |
| Fix or improve something | A pull request (below) |

For anything bigger than a small fix (new input, behaviour change, breaking change), open an
issue or discussion first so the design can be agreed before you write the code.

## Pull request workflow

1. Fork the module repository and create a branch from `main`
   (`fix/short-description`, `feat/short-description`, ...).
2. Make your change, with tests and docs (see the checklist below).
3. Open a pull request **into `main`**. `main` is the only long-lived branch.
4. CI runs on your pull request, once a maintainer has approved the run (required for outside
   contributors). Your commits do not need to be signed.
5. A code owner reviews it. When it is approved and green, it is **squash-merged**: your
   pull request becomes one commit on `main` whose message is the pull request title.
6. Releases are cut by maintainers by tagging `main` (`vX.Y.Z`); the GitHub release and the
   [Terraform Registry](https://registry.terraform.io/namespaces/tf-scaleway-modules)
   version follow automatically.

### Pull request title: Conventional Commits

Because the title becomes the commit message and the changelog is generated from it with
[git-cliff](https://git-cliff.org/), it must follow
[Conventional Commits](https://www.conventionalcommits.org/). The `PR title` check enforces it.

```
<type>(<optional scope>)<optional !>: <description>
```

| Type | Use for | Release impact |
|---|---|---|
| `feat` | a new input, output, resource or capability | minor |
| `fix` | a bug fix | patch |
| `docs` | documentation only | none |
| `refactor`, `perf`, `style`, `test`, `build`, `ci`, `chore`, `security`, `revert` | as named | patch or none |
| any type with `!` (e.g. `feat!:`) | a **breaking change** (removed/renamed input, changed default, resource replacement) | major |

Examples: `fix(volumes): accept empty additional_volumes`, `feat: add placement group policy`,
`feat(network)!: rename private_network_id to private_network_ids`.

Describe a breaking change and its migration path in the pull request description.

## Development setup

Tools are pinned per repository in `mise.toml`. With [mise](https://mise.jdx.dev/):

```sh
mise install              # OpenTofu, Terraform, TFLint, terraform-docs, trivy, pre-commit, ...
pre-commit install        # run the same hooks as CI on every commit
```

Before pushing:

```sh
pre-commit run -a         # fmt, validate, tflint, terraform-docs, trivy, ...
tofu init -backend=false && tofu test   # unit tests (no cloud access needed)
```

Integration tests against a real Scaleway account are run by maintainers only (on `main`,
release tags and a schedule); they never run on pull requests. You do not need Scaleway
credentials to contribute.

## Checklist

- [ ] Works with both OpenTofu and Terraform at the versions in `versions.tf`.
- [ ] New or changed inputs have a description, a type and, where relevant, a `validation`.
- [ ] Unit tests (`tests/*.tftest.hcl`) cover the change.
- [ ] `README.md` inputs/outputs regenerated (`pre-commit run -a` does it with terraform-docs).
- [ ] An example under `examples/` still validates; add one for a new feature if useful.
- [ ] No secrets, state, `*.tfvars` or plan files committed.
- [ ] Do **not** edit `CHANGELOG.md`; maintainers regenerate it at release time.

## Spec-driven changes (optional)

Modules carry their behaviour contract in `openspec/` ([OpenSpec](https://github.com/Fission-AI/OpenSpec)).
For a behaviour change, updating the matching spec under `openspec/specs/` (or adding a change
proposal under `openspec/changes/`) is welcome; `openspec validate --all --strict` runs in CI.
If you are unsure, skip it and a maintainer will help.

## License

Modules are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
By submitting a contribution you agree that it is licensed under the same terms
(section 5 of the license).
