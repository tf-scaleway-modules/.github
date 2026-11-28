<!--
The PR title becomes the squash commit and the changelog entry: use Conventional Commits,
e.g. "fix(volumes): accept empty additional_volumes" or "feat!: rename input x" (breaking).
See https://github.com/tf-scaleway-modules/.github/blob/main/CONTRIBUTING.md
-->

## What and why

<!-- What does this change and why? Link the issue: "Closes #123". -->

## Breaking change

<!-- "None", or what breaks and how users migrate. -->

## How it was tested

<!-- e.g. `tofu test`, `pre-commit run -a`, example plan/apply in your account. -->

## Checklist

- [ ] PR title follows Conventional Commits
- [ ] Unit tests added or updated (`tests/*.tftest.hcl`)
- [ ] README inputs/outputs regenerated (`pre-commit run -a`)
- [ ] No secrets, state, `*.tfvars` or plan files committed
- [ ] `CHANGELOG.md` not edited (generated at release time)
