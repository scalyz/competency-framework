# Financial Services Module

**Industry vertical overlay for banking, insurance, capital markets, and payments.**

---

## Overview

The Financial Services module extends the core Scalyz Competency Matrix Framework with:

- **Regulatory alignment mappings** linking competency domains to specific DORA, NIS2, and PCI-DSS requirements
- **Industry-specific domains** covering Core Banking Platform Engineering, Regulatory Technology Infrastructure, and Trading System Reliability
- **Financial services scenario packs** for Scalyz Labs, featuring production-realistic incidents in banking and insurance infrastructure
- **Extended role profiles** for roles specific to financial services engineering

This module is not a separate framework. It is a set of overlays that sit on top of the core 23-domain, 27-role, 5-level framework and specialise it for the regulatory and operational context of financial services.

---

## Why Financial Services

Financial services has the highest concentration of factors that make structured competency validation critical:

1. **Regulatory obligation.** DORA, NIS2, PCI-DSS, and ECB cloud outsourcing guidelines create explicit or implied requirements for demonstrated technical competency.
2. **Cost of failure.** A misconfiguration in core banking infrastructure has systemic consequences — payment disruptions, regulatory reporting failures, customer impact at scale.
3. **Hiring volume.** Financial institutions are among the largest employers of cloud engineers, SREs, and platform engineers in Europe.
4. **Audit requirements.** Regulated institutions must demonstrate to supervisors that their technical teams have adequate capability. The framework provides the evidence structure for this.

---

## Contents

| File | Description |
|---|---|
| [`regulatory-alignment.yaml`](regulatory-alignment.yaml) | DORA, NIS2, and PCI-DSS article-to-domain mapping |
| [`domains.yaml`](domains.yaml) | Industry-specific domain definitions |
| [`roles.yaml`](roles.yaml) | Financial services extended role profiles |

---

## Regulatory Alignment

The regulatory alignment file maps specific regulatory articles to Scalyz competency domains. This enables organisations to:

- Demonstrate to regulators which competency domains cover which regulatory requirements
- Identify team-level gaps against specific regulatory obligations
- Structure assessment programmes around regulatory priorities

See [`regulatory-alignment.yaml`](regulatory-alignment.yaml) for the full mapping.

---

## Using This Module

The Financial Services module is used in conjunction with the core framework, not instead of it. When assessing a Financial Services role:

1. Use the core framework's three-layer evaluation model (DCS, BFS, PS)
2. Apply the Financial Services role profile (which includes both core and industry-specific domain requirements)
3. Use Financial Services scenario packs in Scalyz Labs
4. Map assessment results to regulatory requirements using the alignment table

---

*Scalyz Competency Matrix Framework v1.1 — Financial Services Module*
*Published by the Scalyz Technical Board*
