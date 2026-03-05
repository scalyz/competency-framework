# Domain Nomination Template

**Instructions:** Use this template to nominate a new competency domain for the Scalyz Competency Matrix Framework. Domain nominations are typically initial proposals for consideration; they are reviewed and refined by the Technical Board's Domain Evolution Working Group before being formally proposed as Framework Enhancement Proposals (FEPs). Submit this nomination as a GitHub issue using the domain-nomination issue template.

---

## Nomination Metadata

| Field | Value |
|-------|-------|
| **Domain Name** | [Proposed name for the domain] |
| **Proposer Name** | [Your name] |
| **Proposer Organization** | [Your organization, if applicable] |
| **Proposer Email** | [Contact email for follow-up] |
| **Date Submitted** | [YYYY-MM-DD] |
| **Status** | [Initial Submission / Under Review / Proceeding to FEP / Deferred / Rejected] |

---

## Domain Name

Provide the proposed name for the domain. The name should be:

- Clear and understandable to both technical practitioners and non-technical stakeholders
- Descriptive of the domain scope
- Distinct from existing domains
- Professional and appropriate for use in credentials

**Examples of Good Domain Names:**
- "Kubernetes-Advanced" (specific technology, clear proficiency level)
- "API Design & Development" (clear topic area)
- "Machine Learning Fundamentals" (indicates foundational knowledge)
- "Responsible AI & Ethics" (indicates specialized focus)

**Examples of Problematic Names:**
- "K8s-Stuff" (jargon-heavy, vague)
- "Advanced Modern Tech" (too vague)
- "React-2026" (year-based versioning, will become outdated)

---

## Proposer Information

Provide your background and expertise relevant to this nomination:

- Your professional background and years of experience
- Your familiarity with the domain
- Your role or interest in this domain (practitioner, recruiter, trainer, researcher, etc.)
- Any previous work in defining or assessing competencies in this domain

**Example:**

*Proposer: Jane Smith, Senior Engineering Manager, CloudScale Systems*

*Background: 12 years in cloud infrastructure and container orchestration. Led hiring team for advanced Kubernetes specialists; coordinated assessment of 150+ Kubernetes candidates. Familiar with Kubernetes community standards and best practices. Participated in Linux Foundation Kubernetes training program.*

---

## Definition

Provide a clear, concise definition of the proposed domain:

- What is the domain about? What specific skills and knowledge does it encompass?
- What would a person competent in this domain be able to do?
- What are the boundaries of the domain? What is included and excluded?

**Example Definition:**

*Domain: Kubernetes-Advanced*

*Definition: Advanced containerization and orchestration capabilities using Kubernetes for designing, deploying, and managing production-scale microservices architectures. This domain encompasses designing complex cluster architectures, implementing security policies, optimizing resource allocation, integrating with service mesh technologies, and troubleshooting production issues. It presupposes foundational knowledge of containerization (Docker), cloud platforms, and Linux systems administration.*

*Scope:*
- **Included:** Kubernetes architecture design, cluster management, networking, security policies, cost optimization, observability, advanced troubleshooting, GitOps practices, multi-cluster management
- **Excluded:** Container creation (Docker), cloud platform selection (covered in Cloud Platform Engineering), basic Linux administration (covered in Linux & Systems Administration)

---

## Rationale

Explain why this domain should be added to the framework:

- **Why is this domain important?** What role does it play in technology organizations?
- **What needs does this domain address?** For hiring? For development? For both?
- **Is there a gap in the current framework?** Does the current framework leave this area uncovered?
- **Is this a core domain or a specialization?** Core domains address broad, widely-needed capabilities; specializations address in-demand skills for specific roles.

**Example Rationale:**

*Importance:* Kubernetes has become the de facto standard for container orchestration in cloud-native environments. Organizations using Kubernetes require individuals with advanced skills to design and manage their infrastructure.

*Needs Addressed:* (1) Hiring Need - Organizations report difficulty assessing advanced Kubernetes expertise; current frameworks don't provide validated assessments for advanced practitioners. (2) Development Need - Engineers seeking to develop advanced Kubernetes skills lack clear learning objectives and competency frameworks.

*Gap in Current Framework:* The current "Cloud Architecture & Infrastructure" pillar includes foundational cloud concepts and basic containerization but lacks deep Kubernetes specialization. The framework provides assessment of "Container Basics" but not "Advanced Container Orchestration."

*Classification:* Specialization domain. Not all cloud architects need Kubernetes expertise; however, for organizations running Kubernetes, engineers with this expertise command significant salary premiums and are in high demand.

---

## Market Evidence

Provide data supporting demand for this domain:

- **Job Market Data:** Job postings, salary trends, hiring demand for this skill
- **Industry Trends:** Analyst reports, technology trend forecasts, industry publications
- **Stakeholder Feedback:** Quotes or summaries from employers, recruiters, or other users
- **Adoption Metrics:** Adoption of related technologies, user growth, community engagement

**Data should be:**
- Quantified where possible (percentages, growth rates, salary data)
- Recent (within past 12-24 months)
- From credible sources
- Relevant to demonstrating market demand

**Example Market Evidence:**

*Job Postings Trend:*
- "Kubernetes" appears in 8,400+ open job postings on [Job Board], up 340% from 2024 (2,500 postings)
- Average salary for "Kubernetes Specialist" roles: $145,000-$165,000 (18-22% premium vs. general software engineer roles)
- "Senior Kubernetes Engineer" roles represent 12% of infrastructure job postings (previously 3% in 2023)

*Industry Reports:*
- Linux Foundation, "2025 Cloud Native Adoption Report": 72% of enterprises now use Kubernetes (up from 54% in 2023)
- Gartner, "2026 Cloud Infrastructure Report": Kubernetes expertise remains top hiring priority for cloud infrastructure teams

*Stakeholder Feedback:*
- Employer Survey (Q4 2025, n=50 enterprises): 62% report difficulty finding Kubernetes specialists; 71% would value a validated Kubernetes assessment framework
- Recruiter Interviews (n=8 specialized tech recruiters): All report high demand for advanced Kubernetes expertise and lack of standardized skills assessment

*Adoption Metrics:*
- Cloud Native Computing Foundation: Kubernetes project has 95,000+ GitHub stars, 4,000+ community contributors
- Kubernetes job training programs graduating 300+ certified practitioners annually (and growing)

---

## Relationship to Existing Domains

Describe how this domain relates to domains already in the framework:

- **Prerequisite Domains:** Which domains should typically be mastered before this domain? Why are they prerequisites?
- **Related/Complementary Domains:** Which existing domains complement or overlap with this domain?
- **Distinction from Related Domains:** How does this domain differ from related domains?
- **Integration Points:** How does this domain fit into the overall framework taxonomy?

**Example Relationship to Existing Domains:**

*Prerequisite Domains:*
- Cloud Platform Engineering (foundational cloud concepts, platform selection)
- Linux & Systems Administration (foundational systems knowledge required for Kubernetes operations)
- Infrastructure as Code (IaC practices and tools used in Kubernetes environments)

*Rationale:* Kubernetes runs on top of cloud platforms and Linux systems; advanced Kubernetes requires deep understanding of both. IaC tools (Terraform, Helm) are standard in Kubernetes deployments.

*Related/Complementary Domains:*
- Cloud Architecture & Infrastructure (broader cloud design patterns; Kubernetes is one approach within this domain)
- DevOps & Systems (CI/CD pipelines, monitoring, and observability are integrated with Kubernetes)
- Security & Compliance (Kubernetes security policies are critical aspect of infrastructure security)

*Distinction from Related Domains:*
- "Cloud Architecture & Infrastructure" is broader and technology-agnostic; this domain is Kubernetes-specific
- "Cloud Platform Engineering" covers cloud service selection and configuration; this domain assumes cloud platform already chosen and focuses on orchestration layer
- "DevOps & Systems" covers broader operational practices; this domain focuses specifically on Kubernetes operations

*Integration into Framework:*
- Belongs in "Cloud Architecture & Infrastructure" pillar as a specialized domain
- Recommended as an "Important/Evolving" domain requiring annual updates to keep pace with Kubernetes ecosystem evolution
- Could support multiple credentials: "Kubernetes Specialist" (Kubernetes-Foundation + Kubernetes-Advanced), "Cloud Infrastructure Expert" (Kubernetes-Advanced + Cloud Platform Engineering + others)

---

## Proposed Decay Classification

Indicate how rapidly this domain is expected to evolve and require updates:

**Decay Classifications:**

- **Core/Stable:** Foundational domain that remains relevant over many years with minimal updates (e.g., SQL databases, object-oriented programming)
- **Important/Evolving:** Domain that evolves over 3-5 years with regular updates; requires review and revision every 1-2 years (e.g., Cloud platforms, DevOps practices)
- **Emerging/Rapid-Change:** Domain that evolves rapidly; requires assessment and revision annually or more frequently (e.g., Generative AI, blockchain)

**Rationale for Classification:**

For each classification, explain:
- How rapidly is the underlying technology/practice evolving?
- How frequently do best practices change?
- How often do tools and approaches become obsolete?
- What is the expected lifespan of assessments and learning materials?

**Example Decay Classification:**

*Proposed Classification:* Important/Evolving

*Rationale:*
- Kubernetes itself is very stable (API backward compatibility maintained); major architectural patterns are enduring (replicasets, services, deployments)
- However, Kubernetes ecosystem is rapidly evolving: new tools (operators, service meshes), new practices (multi-cluster, edge computing), and tooling maturity are advancing quickly
- Best practices evolve annually: security hardening practices evolve based on vulnerability discoveries; cost optimization techniques improve as cloud pricing models change
- Assessment scenarios should be reviewed and refreshed annually to incorporate ecosystem evolution; some scenarios may become obsolete in 2-3 years
- Recommended update frequency: Annual domain review with reassessment of scenarios and learning objectives; major domain revision every 3-5 years if needed

*Comparison to Related Domains:*
- "Cloud Platform Engineering" (Important/Evolving): Cloud platform features and pricing evolve similarly to Kubernetes ecosystem
- "Cloud Architecture & Infrastructure" (Core/Stable): Underlying principles are stable; implementation details evolve
- "Monitoring & Observability" (Important/Evolving): Tools and best practices evolve similarly to Kubernetes ecosystem

---

## Initial Role Relevance

Describe the types of roles and professions for which this domain is relevant:

- **Role Examples:** Specific job titles or roles for which this domain is important
- **Target Audience:** Who would seek to develop competency in this domain?
- **Hiring Use Cases:** How would employers use assessment in this domain?
- **Development Use Cases:** How would individuals use this domain for professional development?

**Example Initial Role Relevance:**

*Role Examples:*
- Kubernetes Engineer
- Infrastructure Engineer (container focus)
- Cloud Architect (container/orchestration specialty)
- Platform Engineer
- DevOps Engineer (container operations focus)
- Site Reliability Engineer (SRE) managing Kubernetes infrastructure

*Target Audience:*
- Infrastructure and cloud engineers seeking to specialize in Kubernetes
- Developers transitioning into infrastructure roles requiring Kubernetes expertise
- System administrators transitioning to cloud-native infrastructure
- New graduates entering cloud infrastructure roles

*Hiring Use Cases:*
- Assessment for Kubernetes specialist roles (hiring precision improved by 30%+ with validated assessments)
- Filtering candidates for infrastructure roles requiring Kubernetes expertise
- Skill assessment during promotions of infrastructure engineers to advanced roles
- Assessment of contractor/consultant expertise before hiring

*Development Use Cases:*
- Engineers studying for Kubernetes specialization; framework provides learning objectives and assessment
- Organizations designing internal Kubernetes training programs; framework provides competency definition
- Career path clarity: engineers can understand progression from foundational cloud knowledge to Kubernetes specialization
- Interview preparation: candidates prepare based on competency framework learning objectives

---

## Additional Context

Provide any additional information that would be helpful to the Domain Evolution Working Group:

- Links to relevant resources (training materials, certifications, industry standards)
- Benchmark assessments or existing Kubernetes assessment approaches used by competitors
- Examples of assessment scenarios you envision
- Suggestions for learning resources or training partnerships
- Connections to current framework domains that might inform design
- Any other relevant context

**Example Additional Context:**

*Related Certifications:*
- Certified Kubernetes Administrator (CKA), Linux Foundation
- Certified Kubernetes Application Developer (CKAD), Linux Foundation
- These certifications validate foundational and intermediate Kubernetes skills; Scalyz could position Kubernetes-Advanced as complementary advanced assessment

*Existing Assessment Approaches:*
- Cloud Native Computing Foundation provides CKA/CKAD exams; largely multiple-choice and hands-on lab
- Competitors (A-Corp, B-Learning) offer Kubernetes assessments; typically scenario-based or hands-on labs
- Opportunity for Scalyz to differentiate with comprehensive, standards-based competency framework

*Envisioned Scenarios:*
1. Design Kubernetes cluster for multi-tenant SaaS product with specific scale, security, cost, and performance requirements
2. Troubleshoot production Kubernetes cluster with performance degradation; identify root cause and implement fix
3. Implement RBAC (Role-Based Access Control) security policy for organization with specific security requirements

*Learning Resources:*
- Kubernetes Official Documentation (kubernetes.io)
- Linux Foundation Kubernetes Training (comprehensive, highly regarded)
- Community resources (blogs, conference talks) on Kubernetes best practices

*Training Partnership Opportunity:*
- Linux Foundation offers Kubernetes training and certification; potential partnership to align assessments with their curriculum

---

## Submission Checklist

Before submitting, ensure:

- [ ] Domain name is clear, specific, and distinguishes from existing domains
- [ ] Definition clearly explains the domain scope
- [ ] Rationale demonstrates real need and market demand
- [ ] Market evidence is quantified, recent, and credible
- [ ] Relationship to existing domains is clearly explained
- [ ] Decay classification is appropriate with clear rationale
- [ ] Role relevance is concrete with specific examples
- [ ] Additional context is helpful and substantive
- [ ] Proposer information is complete (enabling follow-up)
- [ ] Nomination is respectful and constructive in tone

---

## Review Process Notes

The Domain Evolution Working Group will:

1. **Review** this nomination within 2 weeks of submission
2. **Evaluate** market evidence, alignment with framework, and feasibility
3. **Consult** with domain experts if needed to refine specification
4. **Decide** to either:
   - **Invite to FEP:** Domain is promising; proposer invited to submit formal Framework Enhancement Proposal (FEP) with detailed specification
   - **Defer:** Additional evidence needed; revisit in future quarter
   - **Decline:** Domain doesn't fit framework priorities or evidence doesn't support addition
5. **Communicate** decision to proposer within 2 weeks of decision

---

## Domain Evolution Working Group Contact

Questions about the domain nomination process? Contact the Domain Evolution Working Group:

**Email:** domains@scalyz.io
**GitHub:** Comment on your nomination issue for feedback
**Lead:** [Domain Evolution Working Group Lead Name]

**Learn More:** See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed submission instructions, approval criteria, and examples of accepted domain nominations.
