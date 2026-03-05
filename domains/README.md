# Competency Domain Catalogue

This directory contains structured YAML definitions for all competency domains in the Scalyz Competency Matrix Framework.

## Core Domains (v1.1)

Each file defines one domain with:

- **Metadata:** name, ID, version, status, decay classification
- **Description:** what the domain covers and its boundaries
- **Representative technologies:** key technologies associated with the domain
- **Proficiency expectations:** what L1 through L5 capability looks like in this domain
- **Role relevance:** which roles require this domain and at what minimum level

## Domain Decay Classifications

| Tier | Validity | Description | Domains |
|---|---|---|---|
| Tier 1 | 36 months | Slow decay — fundamentals change slowly | Linux, Networking, Incident Management, Database (fundamentals) |
| Tier 2 | 24 months | Moderate decay — meaningful evolution over 1-2 year cycles | Kubernetes, IaC, CI/CD, GitOps, Monitoring, Security, IAM, Messaging, Service Mesh, API Gateway, FinOps, Chaos Engineering, Serverless |
| Tier 3 | 18 months | Fast decay — rapid technology changes | AWS, Azure, GCP, AI/ML, Edge Computing |

## Files

| File | Domain | Tier |
|---|---|---|
| `linux-systems-administration.yaml` | Linux Systems Administration | 1 |
| `networking-and-protocols.yaml` | Networking and Protocols | 1 |
| `containerisation.yaml` | Containerisation | 2 |
| `container-orchestration-kubernetes.yaml` | Container Orchestration (Kubernetes) | 2 |
| `cloud-computing-aws.yaml` | Cloud Computing — AWS | 3 |
| `cloud-computing-azure.yaml` | Cloud Computing — Azure | 3 |
| `cloud-computing-gcp.yaml` | Cloud Computing — GCP | 3 |
| `infrastructure-as-code.yaml` | Infrastructure as Code | 2 |
| `cicd-pipelines.yaml` | CI/CD Pipelines | 2 |
| `gitops-and-source-control.yaml` | GitOps and Source Control | 2 |
| `monitoring-and-observability.yaml` | Monitoring and Observability | 2 |
| `security-hardening-and-compliance.yaml` | Security Hardening and Compliance | 2 |
| `identity-and-access-management.yaml` | Identity and Access Management | 2 |
| `incident-management.yaml` | Incident Management | 1 |
| `database-administration.yaml` | Database Administration | 2 |
| `messaging-and-event-streaming.yaml` | Messaging and Event Streaming | 2 |
| `service-mesh.yaml` | Service Mesh | 2 |
| `api-gateway-and-management.yaml` | API Gateway and Management | 2 |
| `cost-engineering-finops.yaml` | Cost Engineering (FinOps) | 2 |
| `chaos-engineering-and-resilience.yaml` | Chaos Engineering and Resilience | 2 |
| `serverless-and-event-driven.yaml` | Serverless and Event-Driven Architecture | 2 |
| `edge-computing-and-cdn.yaml` | Edge Computing and CDN | 3 |
| `ai-ml-infrastructure-and-operations.yaml` | AI/ML Infrastructure and Operations | 3 |

## Industry-Specific Domains

Industry-specific domains are defined in their respective module directories. See [`modules/financial-services/domains.yaml`](../modules/financial-services/domains.yaml) for Financial Services domains.

## Proposing a New Domain

To propose a new domain, use the [Domain Nomination template](../templates/domain-nomination-template.md) or open an Issue using the domain nomination issue template.
