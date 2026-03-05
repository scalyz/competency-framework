# Role Profile Catalogue

This directory contains structured YAML definitions for all engineering role profiles in the Scalyz Competency Matrix Framework.

## What a Role Profile Defines

Each role file specifies:

- **Metadata:** name, ID, version, category (core or industry module)
- **Level range:** the typical proficiency level range for practitioners in this role
- **Behaviour profile:** the target Builder/Guardian/Explorer balance
- **Description:** what the role does and what is expected
- **Domain requirements:** which domains are required (must be assessed) and recommended (assessed if available), each with a minimum proficiency level

## Core Roles (27)

| File | Role | Level Range | Primary Behaviour |
|---|---|---|---|
| `junior-cloud-engineer.yaml` | Junior Cloud Engineer | L1-L2 | Builder |
| `cloud-engineer.yaml` | Cloud Engineer | L2-L3 | Builder |
| `senior-cloud-engineer.yaml` | Senior Cloud Engineer | L3-L4 | Builder/Guardian |
| `cloud-architect.yaml` | Cloud Architect | L4-L5 | Explorer |
| `junior-devops-engineer.yaml` | Junior DevOps Engineer | L1-L2 | Builder |
| `devops-engineer.yaml` | DevOps Engineer | L2-L3 | Builder |
| `senior-devops-engineer.yaml` | Senior DevOps Engineer | L3-L4 | Builder/Guardian |
| `platform-engineer.yaml` | Platform Engineer | L2-L3 | Builder |
| `senior-platform-engineer.yaml` | Senior Platform Engineer | L3-L4 | Builder/Guardian |
| `platform-architect.yaml` | Platform Architect | L4-L5 | Explorer |
| `sre.yaml` | SRE | L2-L3 | Guardian |
| `senior-sre.yaml` | Senior SRE | L3-L4 | Guardian |
| `principal-sre.yaml` | Principal SRE | L4-L5 | Guardian/Explorer |
| `infrastructure-engineer.yaml` | Infrastructure Engineer | L2-L3 | Builder |
| `senior-infrastructure-engineer.yaml` | Senior Infrastructure Engineer | L3-L4 | Builder/Guardian |
| `network-engineer.yaml` | Network Engineer | L2-L3 | Guardian |
| `senior-network-engineer.yaml` | Senior Network Engineer | L3-L4 | Guardian |
| `security-engineer.yaml` | Security Engineer | L2-L3 | Guardian |
| `senior-security-engineer.yaml` | Senior Security Engineer | L3-L4 | Guardian |
| `security-architect.yaml` | Security Architect | L4-L5 | Guardian/Explorer |
| `database-engineer.yaml` | Database Engineer | L2-L3 | Builder |
| `senior-database-engineer.yaml` | Senior Database Engineer | L3-L4 | Builder/Guardian |
| `finops-engineer.yaml` | FinOps Engineer | L2-L3 | Builder |
| `senior-finops-engineer.yaml` | Senior FinOps Engineer | L3-L4 | Builder/Explorer |
| `ml-ai-infrastructure-engineer.yaml` | ML/AI Infrastructure Engineer | L2-L3 | Builder/Explorer |
| `senior-ml-ai-infrastructure-engineer.yaml` | Senior ML/AI Infrastructure Engineer | L3-L4 | Builder/Explorer |
| `staff-distinguished-engineer.yaml` | Staff/Distinguished Engineer | L4-L5 | Explorer |

## Financial Services Extended Roles (5)

| File | Role | Level Range | Primary Behaviour |
|---|---|---|---|
| `fs-core-banking-platform-engineer.yaml` | Core Banking Platform Engineer | L3-L4 | Builder/Guardian |
| `fs-payment-system-sre.yaml` | Payment System SRE | L3-L4 | Guardian |
| `fs-trading-infrastructure-engineer.yaml` | Trading Infrastructure Engineer | L3-L5 | Builder |
| `fs-regulatory-technology-specialist.yaml` | Regulatory Technology Specialist | L3-L4 | Guardian |
| `fs-financial-cloud-architect.yaml` | Financial Cloud Architect | L4-L5 | Explorer/Guardian |

## How Roles Are Used

In the Scalyz evaluation model, a role profile defines:

1. **What to assess:** The required domains determine which domains are included in the assessment
2. **At what standard:** The minimum levels define the pass threshold per domain
3. **What behaviour fits:** The behaviour profile defines the target Builder/Guardian/Explorer balance for the Behavioural Fit Score (BFS)

## Proposing a New Role

To propose a new role or modify an existing role profile, submit a Framework Enhancement Proposal (FEP) following the [contribution guide](../CONTRIBUTING.md).
