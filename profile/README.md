<p align="center">
  <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/hero.png?v=2" alt="TF Scaleway Modules: Terraform &amp; OpenTofu modules for Scaleway" width="900">
</p>

<p align="center">
  <a href="https://www.scaleway.com/"><img src="https://img.shields.io/badge/Scaleway-Cloud-4F0599?style=flat-square" alt="Scaleway"></a>
  <a href="https://opentofu.org/"><img src="https://img.shields.io/badge/OpenTofu%20%7C%20Terraform-%E2%89%A5%201.11-7B42BC?style=flat-square" alt="OpenTofu | Terraform >= 1.11"></a>
  <a href="https://github.com/orgs/tf-scaleway-modules/repositories"><img src="https://img.shields.io/badge/Modules-20%20released-success?style=flat-square" alt="20 modules released"></a>
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <b>Open source, community-maintained infrastructure modules for <a href="https://www.scaleway.com/">Scaleway</a>.</b><br>
  Compose a secure, tested Scaleway platform from 20 modules that share one consistent interface.<br>
  <sub>Works with OpenTofu and Terraform &ge; 1.11 &middot; every module is v1.0.0 or later</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/divider.svg" alt="" width="100%">
</p>

## Why these modules

<table width="100%">
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/secure.svg" alt="Secure by default" width="72" height="72"><br>
      <b>Secure by default</b><br>
      <sub>Private networks first, public exposure is opt-in, write-only secrets, TLS and WAF on.</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/compatible.svg" alt="OpenTofu and Terraform" width="72" height="72"><br>
      <b>OpenTofu and Terraform</b><br>
      <sub>One codebase, both tools. Requires OpenTofu or Terraform 1.11 or later.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/tested.svg" alt="Tested for real" width="72" height="72"><br>
      <b>Tested for real</b><br>
      <sub>Unit tests, linting and security scans on every change; the newest modules also run integration tests on a real Scaleway account.</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/spec-driven.svg" alt="Spec-driven" width="72" height="72"><br>
      <b>Spec-driven</b><br>
      <sub>Changes are specified with OpenSpec before they are built, so behaviour stays documented.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/consistent.svg" alt="Consistent interface" width="72" height="72"><br>
      <b>Consistent interface</b><br>
      <sub>Same conventions and layout across modules, so learning one teaches you the rest.</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/principles/open-source.svg" alt="Open source" width="72" height="72"><br>
      <b>Open source</b><br>
      <sub>Apache-2.0 licensed. Issues, ideas and pull requests are welcome.</sub>
    </td>
  </tr>
</table>

## Modules

Twenty released modules, grouped by what you are building. Each name links to its repository; the badge shows the latest release.

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/found.svg?v=2" alt="Foundation &amp; Identity" width="100%">

<table width="100%">
  <tr>
    <td valign="top" width="50%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-project">Project</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-project?label=" alt="latest release"><br><sub>Projects with an optional organization billing budget.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-iam">IAM</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-iam?label=" alt="latest release"><br><sub>Users, applications, groups, policies, and API keys.</sub></td>
  </tr>
  <tr>
    <td colspan="2" valign="top" width="100%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-secrets-and-keys">Secrets &amp; Keys</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-secrets-and-keys?label=" alt="latest release"><br><sub>Secret Manager secrets and Key Manager keys.</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/net.svg?v=2" alt="Networking &amp; Delivery" width="100%">

<table width="100%">
  <tr>
    <td valign="top" width="50%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-network">Network</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-network?label=" alt="latest release"><br><sub>VPCs, Private Networks, Public Gateways, routes, and IPAM.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-load-balancer">Load Balancer</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-load-balancer?label=" alt="latest release"><br><sub>Private by default, with Let's Encrypt, ACLs, and routes.</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-edge-services">Edge Services</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-edge-services?label=" alt="latest release"><br><sub>CDN, managed TLS, and WAF on by default.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-domains">Domains</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-domains?label=" alt="latest release"><br><sub>Domains, DNS zones, and records.</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/comp.svg?v=2" alt="Compute &amp; Containers" width="100%">

<table width="100%">
  <tr>
    <td valign="top" width="50%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-compute">Compute</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-compute?label=" alt="latest release"><br><sub>Instances, volumes, IPs, and security groups.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-elastic-metal">Elastic Metal</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-elastic-metal?label=" alt="latest release"><br><sub>Elastic Metal bare-metal servers.</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-kubernetes">Kubernetes</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-kubernetes?label=" alt="latest release"><br><sub>Kubernetes (Kapsule) clusters and pools.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-serverless">Serverless</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-serverless?label=" alt="latest release"><br><sub>Containers, Functions, and Jobs, private by default.</sub></td>
  </tr>
  <tr>
    <td colspan="2" valign="top" width="100%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-container-registry">Container Registry</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-container-registry?label=" alt="latest release"><br><sub>Private namespaces with least-privilege pull and push keys.</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/data.svg?v=2" alt="Data &amp; Storage" width="100%">

<table width="100%">
  <tr>
    <td valign="top" width="50%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-storage">Storage</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-storage?label=" alt="latest release"><br><sub>Object Storage buckets and Block Storage volumes.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-rdb">RDB</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-rdb?label=" alt="latest release"><br><sub>PostgreSQL and MySQL, users, backups, and read replicas.</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-redis">Redis</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-redis?label=" alt="latest release"><br><sub>Managed Redis with TLS and a write-only admin password.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-mongodb">MongoDB</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-mongodb?label=" alt="latest release"><br><sub>Managed MongoDB with users, snapshots, and restore.</sub></td>
  </tr>
  <tr>
    <td colspan="2" valign="top" width="100%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-opensearch">OpenSearch</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-opensearch?label=" alt="latest release"><br><sub>OpenSearch on a Private Network, public endpoint opt-in.</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/ai.svg?v=2" alt="AI" width="100%">

<table width="100%">
  <tr>
    <td colspan="2" valign="top" width="100%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-gen-ai">Gen AI</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-gen-ai?label=" alt="latest release"><br><sub>Managed Inference, custom models, and least-privilege API access.</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/categories/ops.svg?v=2" alt="Operations &amp; Communication" width="100%">

<table width="100%">
  <tr>
    <td valign="top" width="50%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-observability">Observability</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-observability?label=" alt="latest release"><br><sub>Cockpit data sources, scoped tokens, and the alert manager.</sub></td>
    <td valign="top" width="50%"><b><a href="https://github.com/tf-scaleway-modules/terraform-scaleway-transactional-email">Transactional Email</a></b>&nbsp; <img src="https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-transactional-email?label=" alt="latest release"><br><sub>SPF, DKIM, and DMARC records, validation, and a sending key.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/divider.svg" alt="" width="100%">
</p>

## Quick start

Modules are published in the Terraform Registry under the `tf-scaleway-modules` namespace and work the same way with `tofu` or `terraform`:

```hcl
module "network" {
  source  = "tf-scaleway-modules/network/scaleway"
  version = "~> 3.0"

  # inputs: see the module's README for the full reference
}
```

```bash
tofu init && tofu plan      # or: terraform init && terraform plan
```

Browse the [Terraform Registry namespace](https://registry.terraform.io/namespaces/tf-scaleway-modules), or open a repository for its inputs, outputs and examples.

## Coming soon

<table width="100%">
  <tr>
    <th align="left" width="30%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt="">Module</th>
    <th align="left" width="70%">What it will cover</th>
  </tr>
  <tr>
    <td><code>messaging</code></td>
    <td>NATS accounts, Queues, and Topics &amp; Events</td>
  </tr>
  <tr>
    <td><code>autoscaling</code></td>
    <td>Instance groups, templates, and scaling policies behind a Load Balancer</td>
  </tr>
  <tr>
    <td><code>hybrid-connectivity</code></td>
    <td>Site-to-site VPN and InterLink to on-premises networks</td>
  </tr>
  <tr>
    <td><code>file-storage</code></td>
    <td>Shared NFS file systems for Instances and Kubernetes</td>
  </tr>
</table>

## Community

<table width="100%">
  <tr>
    <td width="28%"><img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/spacer.svg" width="1200" height="0" align="right" alt=""><b>Ask or propose</b></td>
    <td width="72%"><a href="https://github.com/orgs/tf-scaleway-modules/discussions">Organization discussions</a> for questions and new module ideas</td>
  </tr>
  <tr>
    <td width="28%"><b>Report or request</b></td>
    <td width="72%">The Issues tab of the module concerned</td>
  </tr>
  <tr>
    <td width="28%"><b>Contribute</b></td>
    <td width="72%">Pull requests into <code>main</code> with a <a href="https://www.conventionalcommits.org/">Conventional Commits</a> title. Start with the <a href="https://github.com/tf-scaleway-modules/.github/blob/main/CONTRIBUTING.md">contributing guide</a></td>
  </tr>
  <tr>
    <td width="28%"><b>Report a vulnerability</b></td>
    <td width="72%">Privately, as described in the <a href="https://github.com/tf-scaleway-modules/.github/blob/main/SECURITY.md">security policy</a></td>
  </tr>
</table>

---

## License

Unless stated otherwise, all modules are licensed under the Apache License, Version 2.0. See each repository's LICENSE for details.

These modules are independently maintained and not affiliated with Scaleway.

## Disclaimer

These modules are provided "as is" without warranty of any kind. Always test in non-production environments first.
