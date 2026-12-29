# Governance

This document describes how the TF Scaleway Modules project is run. It is deliberately light and
will grow with the community.

## Roles

| Role | Who | Can |
|---|---|---|
| Contributor | Anyone | Open issues, discussions and pull requests, review pull requests |
| Triager | Team `triage` | Label, assign and close issues and pull requests |
| Maintainer | Team `maintainers`, see [MAINTAINERS.md](MAINTAINERS.md) | Review as code owner and merge |
| Owner | Organization owners | Manage settings, secrets and roles, tag releases, handle security and conduct reports |

## Decisions

- **Everyday changes** are decided in the pull request: a code owner approves, the checks pass, it is
  merged.
- **Larger changes** (new module, breaking change, new convention) start as an issue or a discussion.
  Without a reasoned objection from a maintainer after 5 business days, the proposal is accepted.
- **Disagreements** are settled by a simple majority of the maintainers; the owners break a tie.
- **Security fixes** are prepared privately, as described in the [security policy](SECURITY.md), and
  explained once published.

An owner may merge without a second review when no other maintainer is available, or in an emergency.
This exception is meant to disappear as the team grows.

## Becoming a triager or a maintainer

Nobody needs to write a lot of code to help: reviews, answers and documentation count as much.

- **Triager**: a few useful contributions of any kind. Ask in the
  [discussions](https://github.com/orgs/tf-scaleway-modules/discussions), or a maintainer invites you.
- **Maintainer**: sustained, good-quality contributions and reviews over about three months. A
  maintainer proposes the person and the other maintainers agree as for any larger change.

Two-factor authentication is mandatory for every member. After 6 months without activity a member may
be moved to emeritus status, and is welcome back on request.

## Releases

Every module follows [Semantic Versioning](https://semver.org/) and has its own version. An owner tags
`main`; the GitHub release and the registry version follow. Published releases are immutable: a
mistake is fixed by a new version, never by moving a tag.

## Changing this document

By pull request, as a larger change.
