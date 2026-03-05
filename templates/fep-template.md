# Framework Enhancement Proposal (FEP) Template

**Instructions:** Use this template to propose changes to the Scalyz Competency Matrix Framework. Submit this proposal as a GitHub issue using the FEP issue template. All sections are required. The Framework Technical Board will review your proposal during the next applicable quarterly meeting.

---

## Proposal Metadata

| Field | Value |
|-------|-------|
| **FEP ID** | [Auto-assigned by reviewer, e.g., FEP-2026-001] |
| **Title** | [Brief, descriptive title for the proposal] |
| **Author(s)** | [Your name and organization] |
| **Email** | [Contact email for follow-up] |
| **Date Submitted** | [YYYY-MM-DD] |
| **FEP Type** | [Type A: Domain Addition / Type B: Framework Clarification / Type C: Scoring Methodology / Type D: Credential Standards] |
| **Status** | [Draft / Under Review / Under Board Review / Accepted / Rejected / Deferred] |

---

## Abstract

Provide a 1-2 paragraph executive summary of the proposal. This is typically read first by Board members; make it clear and compelling.

**Example:**
*This proposal requests addition of the "Kubernetes-Advanced" domain to the Cloud Architecture & Infrastructure pillar. The domain addresses the growing demand for advanced Kubernetes expertise in production cloud environments, as evidenced by 340% growth in Kubernetes job postings over the past 24 months. The domain specification includes learning objectives, assessment scenarios, and implementation requirements.*

---

## Motivation

Explain why this change is needed. Address the following questions:

- **What problem does this proposal solve?**
  - Is there a gap in the current framework that affects users?
  - Are stakeholders requesting this change?
  - Has market research identified this need?

- **Who benefits from this change?**
  - Which users (candidates, employers, assessment providers) would benefit?
  - What is the scope of impact (broad vs. niche)?

- **Is this aligned with the framework's goals?**
  - Does this change advance the framework's mission?
  - Does it support existing domains or introduce new territory?

- **What is the evidence for this change?**
  - Citation of market demand data, academic research, industry trends
  - Feedback from stakeholders (quote or summarize)
  - Competitive analysis (how other frameworks address this)

**Example:**
*The technology industry is experiencing rapid growth in container orchestration, with Kubernetes becoming the de facto standard for production container management. Job postings for Kubernetes expertise increased 340% from 2024 to 2026, while salary premiums for Kubernetes expertise average 18% above similar non-specialized roles. Current framework Cloud Architecture domain provides foundational container knowledge but lacks advanced Kubernetes specialization. Stakeholder surveys indicate that 62% of surveyed employers want more granular Kubernetes competency assessment. This proposal addresses a clear market need and fills a gap in the current framework.*

---

## Specification

Provide the complete technical specification of the proposed change. The level of detail should be sufficient for the Board to evaluate feasibility and for implementers to build the proposal without requiring clarification.

### For Domain Additions (Type A)

Include the following:

**Domain Name:** [Name of new domain]

**Pillar:** [Which pillar does this belong to? Or propose a new pillar if applicable]

**Definition:** [1-2 sentence definition of the domain and what it encompasses]

**Learning Objectives:** [List of 8-15 specific, measurable learning objectives in Bloom's taxonomy format, e.g., "Apply advanced Kubernetes patterns to design scalable microservices architectures"]

**Proficiency Levels:**
- *Foundation:* [Description of Foundation-level competency]
- *Intermediate:* [Description of Intermediate-level competency]
- *Advanced:* [Description of Advanced-level competency]
- *Expert:* [Description of Expert-level competency]

**Relationship to Existing Domains:**
- *Prerequisite Domains:* [List domains that should typically be mastered before this domain]
- *Related Domains:* [List domains that complement this domain]
- *Distinction from Related Domains:* [How does this domain differ from related domains?]

**Assessment Approach:**
- *Primary Modality:* [Scenario-based, Code Review, Knowledge Test, Portfolio, etc.]
- *Assessment Scenarios:* [Provide 2-3 example scenarios or describe scenario types]
- *Rubric Elements:* [Key evaluation criteria, typically 5-7 major criteria]

**Decay Classification:** [Core/Stable / Important/Evolving / Emerging/Rapid-Change]
- *Core/Stable:* Foundational domain that remains relevant over many years (e.g., SQL databases)
- *Important/Evolving:* Domain that evolves over 3-5 years with regular updates (e.g., Cloud platforms)
- *Emerging/Rapid-Change:* Domain that evolves rapidly, requires annual reassessment (e.g., Generative AI)

**Domain Maintenance Requirements:**
- *Update Frequency:* [Annual / Biennial / As-Needed]
- *Responsible Parties:* [Who will maintain and update this domain?]
- *Version History:* [How will versions be managed?]

**Example Specification (Type A - Domain Addition):**

*Domain Name:* Kubernetes-Advanced

*Pillar:* Cloud Architecture & Infrastructure

*Definition:* Advanced Kubernetes and container orchestration capabilities for designing, deploying, and managing production-scale containerized microservices architectures.

*Learning Objectives:*
1. Design Kubernetes architectures for multi-tenant environments
2. Implement advanced networking and service mesh configurations
3. Optimize Kubernetes resource allocation and cost management
4. Apply security hardening best practices for production clusters
5. Implement observability and monitoring in Kubernetes environments
6. Troubleshoot and resolve complex Kubernetes issues
7. Migrate legacy applications to Kubernetes architectures
8. Evaluate and implement Kubernetes security policies

*Proficiency Levels:*
- Foundation: Can deploy applications to Kubernetes using provided configurations; understands core concepts (pods, services, deployments)
- Intermediate: Can design basic Kubernetes architectures; implement custom configurations; troubleshoot common issues
- Advanced: Can design complex, production-grade Kubernetes systems; implement security policies; optimize performance
- Expert: Can architect organization-wide Kubernetes platforms; mentor others; make strategic architecture decisions

*Relationship to Existing Domains:*
- Prerequisite: Cloud Platform Engineering, Linux & Systems Administration, Docker/Containerization (part of Cloud Platform Engineering)
- Related: Cloud Security & Compliance, Infrastructure as Code, Monitoring & Observability

*Assessment Approach:*
- Primary Modality: Scenario-based practical assessment and code review
- Example Scenarios:
  1. Design Kubernetes architecture for multi-tenant SaaS application with specific requirements for isolation, scaling, and cost management
  2. Troubleshoot production Kubernetes issue with performance degradation; identify root cause and implement fix
  3. Implement service mesh for inter-service communication with security policies and observability

*Decay Classification:* Important/Evolving
- Kubernetes remains a core infrastructure technology; however, tooling, best practices, and ecosystem evolve annually
- Recommend annual review of scenarios and learning objectives to incorporate new ecosystem tools (new operators, CRI implementations, etc.)

---

### For Framework Clarifications (Type B)

Include the following:

**Affected Domain(s):** [List domain(s) being clarified]

**Current Definition:** [Provide current definition from framework]

**Proposed Change:** [Describe the change being proposed]

**Rationale for Change:** [Why is this clarification needed?]

**Impact on Assessments:** [Will existing assessment scenarios require modification?]

**Example Clarification (Type B):**

*Affected Domain:* API Design & Development

*Current Definition:* "Design and development of APIs (Application Programming Interfaces) including RESTful, GraphQL, and gRPC approaches with attention to security, documentation, and best practices."

*Proposed Change:* Update definition to explicitly include OpenAPI/Swagger specification standards and API versioning strategies: "Design and development of APIs (Application Programming Interfaces) including RESTful, GraphQL, and gRPC approaches, with attention to specification standards (OpenAPI/Swagger), versioning strategies, security, documentation, and best practices."

*Rationale:* API versioning and formal specification standards (OpenAPI) have become essential best practices in the industry. Current definition implies these concepts but doesn't explicitly include them, leading to variability in assessment scenarios. Explicit inclusion clarifies expectations for assessments.

*Impact on Assessments:* 3 of 8 existing API Design assessment scenarios will be updated to include versioning and specification requirements; scenarios will receive v1.1 designation.

---

### For Scoring Methodology Changes (Type C)

Include the following:

**Current Methodology:** [Describe current approach being changed]

**Proposed Methodology:** [Describe the new approach in detail]

**Rationale:** [Why is this change needed? What evidence supports this methodology?]

**Implementation Details:** [How will assessors use the new methodology?]

**Training Requirements:** [What training is needed for assessors?]

**Backward Compatibility:** [How will existing assessments be handled?]

**Example Methodology Change (Type C):**

*Current Methodology:* Assessment scenarios scored using 5-point Likert scale (1-5) for each rubric criterion; final score is average of criterion scores.

*Proposed Methodology:* Replace with criterion-based mastery model: each criterion rated as "Not Met," "Partially Met," "Met," or "Exceeded." Final score determined by proportion of criteria met: 75%+ "Met/Exceeded" = Pass; <75% = Fail. Include optional "Evidence" field for assessors to cite specific work product supporting the rating.

*Rationale:* Current 5-point scale is subject to rater drift and doesn't clearly differentiate between acceptable and unacceptable performance. Mastery model provides clearer decision-making; evidence field improves consistency and reduces bias. Research supports criterion-based assessment for technical skills.

*Implementation Details:* Assessors use updated rubric template with clear "Met" and "Not Met" definitions for each criterion. Assessor training includes calibration exercises to ensure consistency across assessors.

*Training Requirements:* 2-hour training module on new rubric interpretation; calibration workshops (1 hour) with other assessors in same domain.

*Backward Compatibility:* New methodology used for all assessments beginning [date]. Historical assessments retain original 5-point scores but will not be directly comparable to new mastery-based scores.

---

### For Credential Standards Changes (Type D)

Include the following:

**Current Standards:** [Describe current credential type(s) and requirements]

**Proposed Change:** [Describe the modification to credential standards]

**Rationale:** [Why is this change needed?]

**Impact on Credential Holders:** [How does this affect existing credential holders?]

**Implementation Timeline:** [When will new standards take effect?]

**Example Credential Change (Type D):**

*Current Standards:* Professional Credential requires passing assessments in 3-5 related domains at Intermediate or Advanced level; valid for 3 years.

*Proposed Change:* Introduce credential renewal mechanism: Professional Credential remains valid for 3 years; holders can renew for an additional 3 years by retaking assessments (not required to pass all domains, only a subset to confirm continued competency). This accommodates the rapid evolution in technology without requiring credential invalidation.

*Rationale:* Technology evolves rapidly; a 3-year fixed expiration may be overly harsh for domains that evolve more slowly. Renewal mechanism acknowledges that competency in foundational domains remains relevant while allowing for updating of knowledge in rapidly-changing areas.

*Impact on Credential Holders:* Existing Professional Credential holders will be eligible for renewal; renewal is optional. Those who don't renew will still have "expired" credential on record but can point to original achievement date.

*Implementation Timeline:* New renewal standards effective for credentials issued on or after [date]; renewal window opens 90 days before expiration date.

---

## Impact Analysis

Analyze the impact of this proposal on the framework and its users.

### On Existing Assessments

- Will existing assessment scenarios require modification?
- Will the change affect candidate scores or pass rates?
- Is a versioning/grandfathering strategy needed?

### On Credentials

- Will existing credentials be affected?
- Do credential requirements need to be updated?
- Are there any credential equivalencies or transition provisions needed?

### On Assessment Providers

- What changes are needed to assessment provider systems?
- What retraining is needed for assessors?
- What is the implementation timeline for providers?

### On Candidates

- Will candidate assessment experience change?
- Are there accessibility impacts?
- Will existing assessment results remain valid?

### On Employers/Users

- Does this change the value proposition or usage of the framework?
- Are there practical implications for hiring or development workflows?

### Equity and Adverse Impact

- Could this change introduce or amplify bias?
- Are there demographic groups who might be disproportionately affected?
- How will equity be monitored post-implementation?

**Example Impact Analysis:**

*On Existing Assessments:* The Kubernetes-Advanced domain is new, so no existing assessments are affected. Assessment scenarios will be created from scratch.

*On Credentials:* The addition of Kubernetes-Advanced expands potential credentials. New "Kubernetes Specialist" credential could be created (Kubernetes-Foundation + Kubernetes-Advanced), but is optional.

*On Assessment Providers:* Providers will need to implement 3 new Kubernetes-Advanced scenarios; estimated effort 40 hours of development and testing per provider. Training provided by Scalyz team (4 hours per assessor).

*On Candidates:* New assessment option; no impact on existing candidates unless they seek Kubernetes-Advanced credentials.

*On Employers:* New capability to assess advanced Kubernetes skills; enables more precise hiring for Kubernetes-specialist roles.

*Equity and Adverse Impact:* Kubernetes-Advanced targets advanced practitioners; accessibility of learning materials varies. Recommend inclusion of diverse perspectives in scenario development and vetting of scenarios with diverse candidate pools (pilot testing with candidates from different backgrounds).

---

## Alternatives Considered

Discuss alternative approaches that were considered but not proposed, and explain why the current proposal is preferred.

- **Alternative 1:** [Description and rationale for why not chosen]
- **Alternative 2:** [Description and rationale for why not chosen]
- **Alternative 3:** [Description and rationale for why not chosen]

**Example:**

*Alternative 1: Create "Advanced Container Orchestration" domain covering multiple orchestration platforms (Kubernetes, Docker Swarm, etc.)*
- Rationale for rejection: Docker Swarm adoption is declining while Kubernetes adoption continues to grow. A broader domain would dilute focus on the high-demand Kubernetes specialization. Market data indicates employers seek Kubernetes-specific expertise, not general orchestration knowledge.

*Alternative 2: Integrate Kubernetes-Advanced into existing "Cloud Platform Engineering" domain*
- Rationale for rejection: Cloud Platform Engineering encompasses broader topics (selecting platforms, multi-cloud strategies). Kubernetes-Advanced is a deep specialization within infrastructure. Creating a separate domain allows for more granular assessment and credentials.

*Alternative 3: Create multiple Kubernetes domains (Kubernetes-Intermediate, Kubernetes-Advanced, Kubernetes-Expert)*
- Rationale for rejection: Would fragment the framework unnecessarily. Instead, the single Kubernetes-Advanced domain has clear proficiency levels (Foundation through Expert) and can be combined with foundational Cloud Platform Engineering for complete Kubernetes coverage.

---

## References

Cite sources supporting the proposal. Include:

- Market research data (job postings, salary trends, etc.)
- Academic or industry research on assessment validity
- Stakeholder feedback summaries
- Competitive analysis (how other frameworks address this)
- Internal Scalyz research or pilot data

**Example:**

1. Bureau of Labor Statistics, "Software Developer Job Postings Trend Analysis," [URL or citation]
2. Gartner, "2026 Cloud Infrastructure Trends," [URL or citation]
3. Linux Foundation, "2025 Open Source Jobs Report," [URL or citation]
4. Stakeholder Feedback Summary: "Domain Addition Survey Results," Scalyz Internal Document, January 2026
5. Assessment Validity Study: "Criterion-Based vs. Likert Scale Assessment in Technical Skills," [Journal Name], 2025
6. Competitive Analysis: "Kubernetes Assessment Approaches in Competing Frameworks," Scalyz Research Team, February 2026

---

## Submission Notes

Before submitting, ensure:

- [ ] Title clearly describes the proposal
- [ ] Abstract is compelling and clear (can be understood in 2 minutes)
- [ ] Motivation section addresses "why" with evidence
- [ ] Specification is detailed enough to implement without clarification
- [ ] Impact analysis covers all major stakeholder groups
- [ ] Alternatives considered are explained with rationale
- [ ] References are cited and accessible
- [ ] Proposal does not include confidential or proprietary information
- [ ] Proposal respects the framework's scientific integrity principles

---

## Reviewer Notes (Completed by Technical Board during review)

| Field | Value |
|-------|-------|
| **Reviewer** | [Name of Board member or admin who reviewed] |
| **Review Date** | [Date reviewed] |
| **Initial Assessment** | [Complete / Needs Revision] |
| **Revision Requests** | [If revision needed, specific items to address] |
| **Board Meeting Assigned** | [Which quarterly meeting will review this FEP] |
| **Board Vote** | [Pass / Fail / Needs Revision] |
| **Implementation Status** | [Approved / Rejected / Deferred] |

---

**Questions?** Contact the Scalyz Technical Board at board@scalyz.io or post a comment on your GitHub issue.

**Learn More:** See [FEP Process Documentation](./CONTRIBUTING.md) for detailed submission instructions, timeline, and examples of accepted FEPs.
