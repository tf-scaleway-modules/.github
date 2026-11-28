<p align="center">
  <img src="https://raw.githubusercontent.com/tf-scaleway-modules/.github/main/profile/assets/tf-scaleway-modules-logo.png" alt="TF Scaleway Modules" width="720">
</p>

<p align="center">
  <a href="https://www.scaleway.com/"><img src="https://img.shields.io/badge/Scaleway-Cloud-4F0599" alt="Scaleway"></a>
  <a href="https://opentofu.org/"><img src="https://img.shields.io/badge/OpenTofu%20%7C%20Terraform-%E2%89%A5%201.11-7B42BC" alt="OpenTofu | Terraform >= 1.11"></a>
  <a href="https://github.com/orgs/tf-scaleway-modules/repositories"><img src="https://img.shields.io/badge/Modules-14%20released-success" alt="14 modules released"></a>
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

**Open source** and **community-maintained** Terraform & OpenTofu modules for **Scaleway**.

This organization provides **reusable infrastructure modules** to help teams build, deploy, and operate workloads on **Scaleway** using Infrastructure as Code best practices. Each repository is mirrored from [GitLab](https://gitlab.com/leminnov/terraform/modules), where development and CI happen.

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

---

### 🧪 Coming Soon

| Module | Description |
|--------|-------------|
| terraform-scaleway-load-balancer | Load Balancers with frontends, backends, health checks, certificates, and ACLs. |
| terraform-scaleway-container-registry | Container Registry namespaces with privacy settings and image retention. |
| terraform-scaleway-observability | Cockpit observability: data sources, alert managers, contact points, and tokens. |
| terraform-scaleway-messaging | Messaging and Queuing: NATS accounts, Queues, and Topics & Events. |

## 🤝 Contributing

Contributions are **welcome and encouraged**.

You can help by:

- 🐞 Reporting bugs or requesting features via GitHub Issues  
- 🔧 Submitting pull requests with clear descriptions  
- 📚 Improving documentation or examples  

Please follow existing conventions and keep changes focused and well-scoped.

---

## 📄 License

Unless stated otherwise, all modules are licensed under the Apache License, Version 2.0. See each repository's LICENSE for details.

These modules are independently maintained and not affiliated with Scaleway.

## Disclaimer

These modules are provided "as is" without warranty of any kind. Always test in non-production environments first.
