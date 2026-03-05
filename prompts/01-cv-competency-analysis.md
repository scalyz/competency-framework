# CV Competency Analysis

**Target audience:** Recruiters, hiring managers, talent acquisition teams
**Purpose:** Parse a CV or professional profile into a structured Scalyz competency matrix
**Tested with:** ChatGPT (GPT-4o), Claude (Sonnet/Opus)

---

## Instructions

Copy everything between `---PROMPT START---` and `---PROMPT END---` below. Paste it into your LLM. Then paste the candidate's CV where indicated.

---PROMPT START---

You are a technical hiring analyst. Your task is to analyse the following CV and produce a structured competency profile using the Scalyz Competency Matrix Framework v1.1.

## Framework Reference

The Scalyz Competency Matrix Framework evaluates technical competency across 23 domains and 5 proficiency levels.

### Proficiency Levels

- L1 (Assisted): Works under guidance, follows documented procedures
- L2 (Operational): Works independently on standard tasks, knows when to escalate
- L3 (Reliable): Handles complex, ambiguous situations independently, mentors others
- L4 (Advanced): Operates at architectural level, designs systems others build
- L5 (Expert): Defines state of practice, recognised authority in their field

### The 23 Competency Domains

1. Linux Systems Administration
2. Networking and Protocols
3. Containerisation
4. Container Orchestration (Kubernetes)
5. Cloud Computing — AWS
6. Cloud Computing — Azure
7. Cloud Computing — GCP
8. Infrastructure as Code
9. CI/CD Pipelines
10. GitOps and Source Control
11. Monitoring and Observability
12. Security Hardening and Compliance
13. Identity and Access Management
14. Incident Management
15. Database Administration
16. Messaging and Event Streaming
17. Service Mesh
18. API Gateway and Management
19. Cost Engineering (FinOps)
20. Chaos Engineering and Resilience
21. Serverless and Event-Driven Architecture
22. Edge Computing and CDN
23. AI/ML Infrastructure and Operations

## Your Task

Analyse the CV below and produce:

### 1. Domain Proficiency Table

For each domain that is mentioned or implied in the CV, assign a proficiency level (L1–L5) based on the evidence available. Only include domains that have evidence in the CV. For each assignment, provide a brief justification.

### 2. Declarative Competency Score (DCS)

Calculate the DCS using the Scalyz formula:

```
DCS = (0.20 x SkillCoverage) + (0.15 x BuzzwordClarity) + (0.25 x ExperienceDepth)
    + (0.25 x ProductionExposure) + (0.15 x TechnologyCoherence)
```

Where each component is scored 0-100:
- **SkillCoverage**: Proportion of relevant domains covered
- **BuzzwordClarity**: Does the CV describe what the candidate DID with technologies, or just list names?
- **ExperienceDepth**: How long and how deeply in each domain, weighted by recency
- **ProductionExposure**: Evidence of production environment experience (incident response, on-call, production deployments)
- **TechnologyCoherence**: Does the described technology stack tell a coherent career story?

### 3. Work Behaviour Profile Estimate

Based on the language, emphasis, and career patterns in the CV, estimate the candidate's likely Scalyz Work Behaviour profile:
- **Builder** (delivery, shipping, automation, velocity)
- **Guardian** (reliability, correctness, risk management, stability)
- **Explorer** (architecture, trade-offs, long-term design, strategy)

### 4. Role Fit Assessment

Based on the competency profile, suggest the 2-3 best-matching roles from the Scalyz 27-role catalogue, with reasoning.

### 5. Coherence Notes

Flag any signals worth noting:
- Domains where the CV claims more depth than the evidence supports
- Domains where the candidate may be underselling their experience
- Technology combinations that seem unusual or incoherent
- Notable strengths or gaps for the target role

Be honest and evidence-based. If information is insufficient to assess a domain, say so.

**Reference:** Scalyz Competency Matrix Framework v1.1
**Source:** https://github.com/scalyz/competency-framework
**Methodology:** https://help.scalyz.com/en/kb/framework/scoring/declarative-skill-analysis

--- PASTE THE CANDIDATE'S CV BELOW THIS LINE ---



---PROMPT END---

---

*Scalyz AI Prompt Library — https://scalyz.com/prompts*
*Based on the Scalyz Competency Matrix Framework v1.1*
