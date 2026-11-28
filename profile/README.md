<p align="center">
  <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/tf-scaleway-modules-logo.png" alt="TF Scaleway Modules" width="720">
</p>

<p align="center">
  <a href="https://www.scaleway.com/"><img src="https://img.shields.io/badge/Scaleway-Cloud-4F0599" alt="Scaleway"></a>
  <a href="https://opentofu.org/"><img src="https://img.shields.io/badge/OpenTofu%20%7C%20Terraform-%E2%89%A5%201.11-7B42BC" alt="OpenTofu | Terraform >= 1.11"></a>
  <a href="https://github.com/orgs/tf-scaleway-modules/repositories"><img src="https://img.shields.io/badge/Modules-20%20released-success" alt="20 modules released"></a>
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

**Open source** and **community-maintained** Terraform & OpenTofu modules for **Scaleway**.

This organization provides **reusable infrastructure modules** to help teams build, deploy, and operate workloads on **Scaleway** using Infrastructure as Code best practices.

## 🧱 What you'll find here

✔️ Production-ready **Terraform modules**, validated in CI on every change  
✔️ Fully compatible with **OpenTofu** and **Terraform** (≥ 1.11)  
✔️ Secure by default: private networks first, public exposure opt-in, secrets sent write-only where the provider allows it  
✔️ Modular, composable, and opinionated design  
✔️ Examples with sane defaults and automated tests  
✔️ Clear and consistent documentation  

## 📦 List of Modules

### ✅ Released

| Module | Description | Latest |
|--------|-------------|--------|
| [terraform-scaleway-iam](https://github.com/tf-scaleway-modules/terraform-scaleway-iam) | Manage Scaleway IAM users, applications, groups, policies, and API keys. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-iam?label=) |
| [terraform-scaleway-secrets-and-keys](https://github.com/tf-scaleway-modules/terraform-scaleway-secrets-and-keys) | Manage Scaleway Secret Manager secrets and Key Manager keys. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-secrets-and-keys?label=) |
| [terraform-scaleway-domains](https://github.com/tf-scaleway-modules/terraform-scaleway-domains) | Manage Scaleway domains, DNS zones, and records. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-domains?label=) |
| [terraform-scaleway-network](https://github.com/tf-scaleway-modules/terraform-scaleway-network) | Manage VPCs, Private Networks, Public Gateways, routes, and IPAM. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-network?label=) |
| [terraform-scaleway-storage](https://github.com/tf-scaleway-modules/terraform-scaleway-storage) | Manage Object Storage buckets, policies, encryption, and Block Storage volumes. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-storage?label=) |
| [terraform-scaleway-compute](https://github.com/tf-scaleway-modules/terraform-scaleway-compute) | Provision and manage Scaleway Instances, volumes, IPs, and security groups. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-compute?label=) |
| [terraform-scaleway-kubernetes](https://github.com/tf-scaleway-modules/terraform-scaleway-kubernetes) | Create and manage Scaleway Kubernetes (Kapsule) clusters and pools. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-kubernetes?label=) |
| [terraform-scaleway-rdb](https://github.com/tf-scaleway-modules/terraform-scaleway-rdb) | Provision Managed PostgreSQL and MySQL databases, users, backups, and read replicas. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-rdb?label=) |
| [terraform-scaleway-elastic-metal](https://github.com/tf-scaleway-modules/terraform-scaleway-elastic-metal) | Provision and manage Scaleway Elastic Metal (bare-metal) servers. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-elastic-metal?label=) |
| [terraform-scaleway-redis](https://github.com/tf-scaleway-modules/terraform-scaleway-redis) | 🆕 Managed Database for Redis clusters with TLS, a write-only admin password, and a private network or ACL-guarded public endpoint. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-redis?label=) |
| [terraform-scaleway-mongodb](https://github.com/tf-scaleway-modules/terraform-scaleway-mongodb) | 🆕 Managed MongoDB instances with write-only passwords, users, snapshots, and restore. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-mongodb?label=) |
| [terraform-scaleway-serverless](https://github.com/tf-scaleway-modules/terraform-scaleway-serverless) | 🆕 Serverless Containers, Functions, and Jobs, private by default, with crons, triggers, and custom domains. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-serverless?label=) |
| [terraform-scaleway-opensearch](https://github.com/tf-scaleway-modules/terraform-scaleway-opensearch) | 🆕 Managed OpenSearch deployments on a Private Network, public endpoint opt-in. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-opensearch?label=) |
| [terraform-scaleway-gen-ai](https://github.com/tf-scaleway-modules/terraform-scaleway-gen-ai) | 🆕 Managed Inference deployments, custom models, and least-privilege Generative APIs access. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-gen-ai?label=) |
| [terraform-scaleway-load-balancer](https://github.com/tf-scaleway-modules/terraform-scaleway-load-balancer) | 🆕 Load Balancers, private by default, with backends, frontends, Let's Encrypt certificates, ACLs, and routes. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-load-balancer?label=) |
| [terraform-scaleway-container-registry](https://github.com/tf-scaleway-modules/terraform-scaleway-container-registry) | 🆕 Private Container Registry namespaces with optional least-privilege pull and push keys in Secret Manager. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-container-registry?label=) |
| [terraform-scaleway-project](https://github.com/tf-scaleway-modules/terraform-scaleway-project) | 🆕 Projects with an optional organization billing budget, alerts, and notifications. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-project?label=) |
| [terraform-scaleway-edge-services](https://github.com/tf-scaleway-modules/terraform-scaleway-edge-services) | 🆕 Edge Services (CDN, managed TLS, WAF on by default) in front of a bucket or a Load Balancer. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-edge-services?label=) |
| [terraform-scaleway-observability](https://github.com/tf-scaleway-modules/terraform-scaleway-observability) | 🆕 Cockpit data sources, least-privilege tokens in Secret Manager, and the alert manager. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-observability?label=) |
| [terraform-scaleway-transactional-email](https://github.com/tf-scaleway-modules/terraform-scaleway-transactional-email) | 🆕 Transactional Email domains with SPF, DKIM, and DMARC records, validation, and an optional sending key. | ![release](https://img.shields.io/github/v/release/tf-scaleway-modules/terraform-scaleway-transactional-email?label=) |

---

### 🧪 Coming Soon

| Module | Description |
|--------|-------------|
| terraform-scaleway-messaging | Messaging and Queuing: NATS accounts, Queues, and Topics & Events. |
| terraform-scaleway-autoscaling | Instance groups, templates, and scaling policies behind a Load Balancer. |
| terraform-scaleway-hybrid-connectivity | Site-to-site VPN and InterLink to on-premises networks. |
| terraform-scaleway-file-storage | Shared NFS file systems for Instances and Kubernetes. |

## 🤝 Contributing

Contributions are **welcome and encouraged**: bug reports and feature requests in each module's Issues tab, questions and module proposals in the [organization discussions](https://github.com/orgs/tf-scaleway-modules/discussions), fixes and features as pull requests into `main` with a [Conventional Commits](https://www.conventionalcommits.org/) title.

Read the [contributing guide](https://github.com/tf-scaleway-modules/.github/blob/main/CONTRIBUTING.md) before opening a pull request, and report vulnerabilities privately as described in the [security policy](https://github.com/tf-scaleway-modules/.github/blob/main/SECURITY.md).

---

## 📄 License

Unless stated otherwise, all modules are licensed under the Apache License, Version 2.0. See each repository's LICENSE for details.

These modules are independently maintained and not affiliated with Scaleway.

## Disclaimer

These modules are provided "as is" without warranty of any kind. Always test in non-production environments first.
