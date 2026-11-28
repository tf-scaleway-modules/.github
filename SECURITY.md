# Security policy

## Reporting a vulnerability

**Do not open a public issue, pull request or discussion for a security problem.**

Report it privately with GitHub private vulnerability reporting, in the affected module's
repository: **Security** tab, then **Report a vulnerability**
(`https://github.com/tf-scaleway-modules/<repository>/security/advisories/new`).

Please include the module and version, the configuration that triggers it (with secrets
removed), the impact and, if you have one, a suggested fix.

## What to expect

- Acknowledgement within 5 business days.
- An assessment and a fix plan, discussed with you in the private advisory.
- A patched release, then a published GitHub Security Advisory crediting you (unless you
  prefer not to be named).

This is a community project maintained on a best-effort basis; there is no bug bounty.

## Scope

In scope: the Terraform/OpenTofu code of the modules in this organization, for example
insecure defaults, secrets written to state or outputs unexpectedly, over-broad IAM or
network exposure, and the CI/release workflows of these repositories.

Out of scope: vulnerabilities in Scaleway services, the Scaleway provider, OpenTofu or
Terraform themselves (report them to their maintainers), and issues that require an attacker
who already controls your state, credentials or CI.

## Supported versions

Only the latest release line (latest major version) of each module receives security fixes.

## Module security notes

Several modules ship their own `SECURITY.md` describing what lands in state and how to deploy
them safely; read it before using the module in production.
