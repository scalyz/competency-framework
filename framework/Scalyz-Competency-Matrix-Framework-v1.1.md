# Scalyz Competency Matrix Framework

**The evidence-based standard for technical skill validation in the AI era**

> Version 1.1 — March 2026
> Published by the Scalyz Technical Board
> Licence: Scalyz Open Framework Licence v1 (SOFL-1) — See Chapter 15

---

## Table of Contents

### Part I — Why This Framework Exists

- Chapter 1. [Foreword from Scalyz](#chapter-1--foreword-from-scalyz)
- Chapter 2. [The Problem This Framework Solves](#chapter-2--the-problem-this-framework-solves)
- Chapter 3. [The Scalyz Vision — Building the Skills Validation Ecosystem](#chapter-3--the-scalyz-vision--building-the-skills-validation-ecosystem)
- Chapter 4. [Framework and Platform — How They Work Together](#chapter-4--framework-and-platform--how-they-work-together)

### Part II — The Evaluation Model

- Chapter 5. [Philosophy and Design Principles](#chapter-5--philosophy-and-design-principles)
- Chapter 6. [Three-Layer Evaluation Model](#chapter-6--three-layer-evaluation-model)
- Chapter 7. [Proficiency Levels](#chapter-7--proficiency-levels)

### Part III — Technical Competency Architecture

- Chapter 8. [Competency Domains](#chapter-8--competency-domains)
- Chapter 9. [Industry Vertical Modules — Financial Services Focus](#chapter-9--industry-vertical-modules--financial-services-focus)
- Chapter 10. [Major IT Roles and Role-Domain Mapping](#chapter-10--major-it-roles-and-role-domain-mapping)

### Part IV — The Three Evaluation Layers in Detail

- Chapter 11. [Layer 1 — Declarative Skill Analysis (DCS)](#chapter-11--layer-1--declarative-skill-analysis-dcs)
- Chapter 12. [Layer 2 — Work Behaviour Evaluation (BFS)](#chapter-12--layer-2--work-behaviour-evaluation-bfs)
- Chapter 13. [Layer 3 — Immersive Validation — Scalyz Labs (PS)](#chapter-13--layer-3--immersive-validation--scalyz-labs-ps)
- Chapter 14. [The Coherence Score — Fusing All Three Layers](#chapter-14--the-coherence-score--fusing-all-three-layers)

### Part V — Skills Lifecycle and Intelligence

- Chapter 15. [Skills Decay and Temporal Modelling](#chapter-15--skills-decay-and-temporal-modelling)
- Chapter 16. [Learning Agility and Velocity](#chapter-16--learning-agility-and-velocity)
- Chapter 17. [Collaborative Engineering Capability](#chapter-17--collaborative-engineering-capability)
- Chapter 18. [Emerging Technology Integration Process](#chapter-18--emerging-technology-integration-process)

### Part VI — The Experience Layer

- Chapter 19. [The Candidate Experience](#chapter-19--the-candidate-experience)
- Chapter 20. [The Recruiter and Organisation Experience](#chapter-20--the-recruiter-and-organisation-experience)

### Part VII — Governance, Licensing and Evolution

- Chapter 21. [The Scalyz Technical Board](#chapter-21--the-scalyz-technical-board)
- Chapter 22. [Framework Versioning and Change Management](#chapter-22--framework-versioning-and-change-management)
- Chapter 23. [Scalyz Open Framework Licence (SOFL-1)](#chapter-23--scalyz-open-framework-licence-sofl-1)

### Appendices

- Appendix A. [Domain Reference Catalogue](#appendix-a--domain-reference-catalogue)
- Appendix B. [Role-Domain Mapping Matrix](#appendix-b--role-domain-mapping-matrix)
- Appendix C. [Coherence Detection Profiles](#appendix-c--coherence-detection-profiles)
- Appendix D. [Financial Services Regulatory Alignment Table](#appendix-d--financial-services-regulatory-alignment-table)
- Appendix E. [Glossary](#appendix-e--glossary)

---

# Part I — Why This Framework Exists

---

## Chapter 1 — Foreword from Scalyz

We started Scalyz because we watched good engineering teams make bad hiring decisions — not out of carelessness, but because they had no reliable instrument to measure what they actually needed to know.

A CV says "Kubernetes." It does not say whether that means the candidate once deployed a Helm chart in a tutorial, or whether they designed the multi-cluster autoscaling strategy for a production environment serving millions of requests. The word is identical. The competency behind it is not.

Certifications help, but they measure exam performance in a controlled room, not engineering judgment under production pressure. Take-home tests measure willingness to donate free time, not necessarily the ability to diagnose a cascading failure at 2 a.m. on a Tuesday.

We believed a better approach was possible — one that separates what people claim from what they demonstrate, and that measures demonstrated capability in conditions that resemble real engineering work. Not trick questions. Not algorithm puzzles. Real infrastructure. Real failures. Real pressure. Observable, repeatable, scorable outcomes.

That belief became this framework.

Version 1.0 laid the foundation: the three-layer evaluation model, the proficiency levels, the scoring formulas, and the 23 technical domains. It worked. Organisations used it. Candidates valued the feedback. But v1.0 was a specification, not yet a standard.

Version 1.1 is the step from specification toward standard. It integrates the strategic gaps we identified in our first year of operation. It adds skills lifecycle modelling because competencies are not static. It adds the candidate and organisation experience because a framework that ignores the people using it will not be adopted. It restructures governance around the Scalyz Technical Board and opens the framework evolution process to the community through public GitHub submissions. It sharpens the industry focus on Financial Services — banking and insurance — because that is where the regulatory pressure, the hiring volume, and the cost of getting it wrong are highest.

Most importantly, this version makes explicit what was implicit in v1.0: this framework is not an academic exercise. It is the engine that drives the Scalyz platform, its labs, its credentials, and its roadmap. Every feature we build, every scenario we design, every scoring model we calibrate follows the principles and structures defined here.

We are building the ecosystem we wish existed — one where training centres, educational institutions, recruiters, and engineering organisations share a common language for what technical competency actually means. Where talent is identified by evidence, not by keywords. Where the pace of emerging technology and the disruption of the AI era are met with a validation system that evolves just as fast.

This is an ambitious project. This framework is how we intend to do it.

— The Scalyz Team

---

## Chapter 2 — The Problem This Framework Solves

### 2.1 The CV is Structurally Broken

The curriculum vitae has been the primary instrument for technical hiring for decades. It was never designed for the job.

A CV is a self-reported narrative. It lists technologies the candidate has encountered and describes roles the candidate has held. It cannot express depth, cannot distinguish exposure from mastery, and provides no verifiable evidence of capability under pressure. Two engineers with identical CVs can have fundamentally different competencies. Two engineers with very different CVs can be equally capable.

The result is a hiring process that over-indexes on pattern matching — the right keywords in the right order — and under-indexes on the only thing that matters: whether this engineer can do the work.

### 2.2 Certifications Measure the Wrong Thing

Vendor certifications (AWS, Azure, GCP, CKA, CISA) are valuable as evidence of study, but they are structurally limited as evidence of production capability. They test knowledge recall under examination conditions. They do not test diagnostic reasoning, architectural judgment, or the ability to operate effectively when systems are failing and the documentation does not cover the specific failure mode.

An engineer who holds a CKA has demonstrated that they understand Kubernetes concepts well enough to pass a hands-on exam. That is not the same as demonstrating that they can diagnose a cascading pod failure in a multi-tenant production cluster where the root cause is a misconfigured admission controller interacting with a recently upgraded CNI plugin.

### 2.3 The Interview is Not Repeatable

Technical interviews vary wildly between interviewers, between companies, and even between interviews conducted by the same person on different days. They are subject to unconscious bias, anchoring effects, and the well-documented tendency for interviewers to hire people who remind them of themselves.

The result is that two equally capable candidates, interviewed by different teams at the same organisation, can receive completely different evaluations. This is not a tolerable error rate for decisions that cost six figures per hire and determine the composition of teams responsible for critical infrastructure.

### 2.4 The AI Era Compounds the Problem

The emergence of AI-assisted engineering tools, AI-generated code, and AI-driven infrastructure management is accelerating the pace at which technical skills evolve and decay. An engineer's capability profile in cloud infrastructure can shift materially in 12–18 months. A hiring process that evaluates a snapshot in time — and does not account for learning velocity, skills decay, or the capacity to integrate AI tools into engineering practice — is increasingly inadequate.

At the same time, AI is changing what "engineering capability" means. The ability to write boilerplate Terraform from scratch is becoming less valuable. The ability to review AI-generated Terraform for security flaws, cost inefficiencies, and architectural coherence is becoming more valuable. Validation frameworks that do not adapt to this shift will measure yesterday's skills.

### 2.5 Financial Services Feels This Most Acutely

The financial services industry — banking, insurance, capital markets, payments — operates under the most stringent regulatory requirements for operational resilience. DORA (the EU Digital Operational Resilience Act), NIS2, PCI-DSS, and ECB cloud outsourcing guidelines all require financial institutions to demonstrate that they have adequate technical capability to operate their critical digital infrastructure.

"Adequate technical capability" is currently undefined. There is no standard for what it means for a bank's cloud infrastructure team to be "sufficiently skilled." Scalyz exists, in part, to answer that question with evidence.

### 2.6 What This Framework Provides

The Scalyz Competency Matrix Framework provides a structured, evidence-based, repeatable model for answering one question: *can this engineer do the work?*

It answers that question across three layers — what they claim (declarative), how they work (behavioural), and what they prove (hands-on labs). It produces auditable, formula-driven scores. It is versioned, governed by an independent technical board, and designed to evolve as the technology landscape evolves.

It is not a replacement for human judgment. It is a structured instrument that makes human judgment more reliable.

---

## Chapter 3 — The Scalyz Vision — Building the Skills Validation Ecosystem

### 3.1 Beyond Assessment — A Connected Ecosystem

Scalyz is not building an assessment tool. Scalyz is building the ecosystem infrastructure for technical skill validation — the shared language and shared evidence base that connects every participant in the technical talent lifecycle.

That ecosystem has five participants, and the framework serves all of them:

**Engineers** need to know where they stand, where they are heading, and how to prove their capability to the market. The framework gives them a structured, evidence-based profile that is richer than a CV and more production-relevant than a certification. It gives them a development roadmap based on demonstrated gaps, not generic advice. It gives them a credential that carries verifiable evidence.

**Recruiters and hiring organisations** need to make reliable hiring decisions at speed. The framework gives them a structured assessment workflow that produces consistent, comparable, auditable scores. It removes the variability of unstructured interviews. It provides role-specific evaluation against defined competency profiles rather than subjective "culture fit" judgments.

**Training centres and boot camps** need to know what the market actually requires, so they can design curricula that produce employable graduates. The framework provides explicit competency definitions at each proficiency level, mapped to real engineering roles. A training centre can design a programme that targets "L2 Cloud Engineer" with precision, because the framework defines exactly what L2 means in each relevant domain.

**Educational institutions** — universities, polytechnics, vocational programmes — need external validation standards that connect academic programmes to industry reality. The framework provides that bridge. A computer science programme can map its course outcomes to Scalyz proficiency levels and domain coverage, giving students and employers a clear signal of what a graduate from that programme has been prepared to do.

**Professional companies and consulting firms** need to validate the capability of their technical staff — both for internal quality assurance and for client-facing credibility. A consulting firm that can demonstrate its cloud architects hold Scalyz L4 credentials backed by lab-validated evidence has a structural advantage in competitive procurement.

### 3.2 The Scalyz Dream

We are building toward a future where:

- A junior engineer completing a boot camp takes a Scalyz assessment, receives a detailed competency profile with specific development recommendations, and begins their career with a clear, evidence-based roadmap rather than a vague promise that "you learned the basics."

- A senior SRE moving between organisations carries a Scalyz credential that any employer can verify in seconds — not just the score, but the domains, the proficiency levels, and the date of the last validation. No more "prove yourself from scratch" at every job change.

- A bank's CTO, asked by the regulator to demonstrate the technical competency of their cloud infrastructure team, produces a Scalyz organisational competency map that shows coverage by domain, identifies gaps, and maps to the specific DORA and NIS2 requirements. The conversation shifts from "trust us" to "here is the evidence."

- A university programme in cloud engineering is designed in partnership with Scalyz, aligning curriculum modules to framework domains and proficiency levels, so that every graduate exits with a validated, industry-recognised competency profile.

- Training providers and certification bodies integrate with Scalyz to close the loop: assess the gap, recommend the training, deliver the training, reassess the outcome. The entire technical skill development lifecycle is measurable and evidence-based.

This is not a five-year aspiration only. It is the architecture we are building now, one layer at a time.

### 3.3 The AI Era Demands This

The shift to AI-assisted engineering is not a distant future. It is happening now. Engineers are using AI tools to write code, generate infrastructure configurations, debug systems, and draft documentation. The boundary between "what the engineer knows" and "what the engineer's tools know" is blurring.

This does not make skill validation less important. It makes it more important — and different. The framework must evolve to validate not just what an engineer can do unaided, but how effectively they leverage AI tools, how reliably they verify AI-generated outputs, and how well they maintain architectural judgment when the tooling makes execution cheap and reasoning expensive.

Scalyz is positioned to lead this evolution because the framework's three-layer model — declarative, behavioural, hands-on — naturally accommodates AI-augmented assessment. The labs can include AI tools as part of the environment. The behavioural evaluation can observe how engineers interact with AI assistance. The declarative layer can assess the candidate's understanding of AI tool limitations and governance requirements.

The organisations that will thrive in the AI era are those that can distinguish between engineers who use AI tools productively and those who use AI tools as a substitute for understanding. Scalyz provides the instrument to make that distinction.

---

## Chapter 4 — Framework and Platform — How They Work Together

### 4.1 The Framework Drives the Platform

This framework is not documentation of the Scalyz platform. It is the specification that the platform implements. The relationship is directional: the framework defines, and the platform builds.

Every feature on the Scalyz platform technical roadmap traces back to a framework requirement:

| Framework Specification | Platform Feature |
|---|---|
| Three-layer evaluation model (Ch. 6) | Assessment workflow engine |
| Proficiency levels L1–L5 (Ch. 7) | Scoring calibration and level assignment |
| 23+ competency domains (Ch. 8) | Domain-specific scenario library |
| Financial Services module (Ch. 9) | DORA/NIS2 regulatory scenario packs |
| Declarative Skill Analysis (Ch. 11) | CV parsing and DCS scoring engine |
| Work Behaviour Model (Ch. 12) | Behavioural observation and BFS scoring |
| Scalyz Labs (Ch. 13) | Lab environment provisioning, task engine, PS scoring |
| Coherence Score (Ch. 14) | Cross-layer fusion engine, detection profiles |
| Skills decay model (Ch. 15) | Credential expiry and revalidation system |
| Learning agility (Ch. 16) | Learning Velocity Score capture in labs |
| Candidate experience (Ch. 19) | Pre-assessment orientation, feedback reports, candidate portal |
| Organisation experience (Ch. 20) | Team maps, heat maps, hiring recommendations, benchmark API |
| Credential programme (Roadmap) | Credential issuance, verification API, LinkedIn integration |

When the Scalyz Technical Board approves a framework change, it becomes a platform requirement. When the platform team identifies a capability that requires a framework extension, it submits a proposal through the framework's change management process. The two are tightly coupled but the framework leads.

### 4.2 Scalyz Labs Are Framework-Driven

Scalyz Labs — the hands-on assessment environments where candidates demonstrate their capability — are not designed independently. Every lab scenario is designed, calibrated, and validated following the specifications in this framework.

Specifically, a Scalyz Lab scenario must:

- Target a defined proficiency level (Chapter 7) with difficulty calibrated to that level's expected capability
- Cover domains from the competency domain catalogue (Chapter 8), with domain coverage declared in the scenario metadata
- Include task types as specified in the Immersive Validation chapter (Chapter 13): diagnosis, remediation, documentation, architectural critique, and troubleshooting
- Score candidates using the Proof Score formula defined in Chapter 13, with subscore weights aligned to the target role profile
- Include deliberate elements to capture the Learning Velocity Signal (Chapter 16) and Communication Clarity Signal (Chapter 17)
- Pass the validation gate described in Chapter 22 before deployment to candidates
- Carry version metadata linking the scenario to the framework version under which it was designed

This is not a guideline. It is a requirement. Labs that do not trace to the framework are not Scalyz Labs.

### 4.3 The Platform Technical Roadmap

The Scalyz platform roadmap is organised in phases that align to the framework's evolution:

**Phase 1 — Foundation (current):** Core three-layer assessment, 23 domains, Financial Services scenario packs, candidate feedback reports, GDPR privacy architecture, credential verification API.

**Phase 2 — Intelligence:** Team competency maps, organisational heat maps, benchmark intelligence, learning recommendation engine, skills decay tracking, credential programme.

**Phase 3 — Ecosystem:** Training provider integrations, university partnership programme, ATS/HCM native integrations, white-label SDK, MCP agent integration, career intelligence for candidates.

**Phase 4 — Standard:** EU regulatory alignment, cross-border credential portability, advanced predictive analytics, AI-augmented scoring assistance, open API marketplace.

The framework evolves ahead of the platform. The platform catches up. The data the platform produces feeds back into framework validation. This is the Scalyz flywheel.

---

# Part II — The Evaluation Model

---

## Chapter 5 — Philosophy and Design Principles

The framework rests on seven principles. Every design decision in this document can be traced to one or more of them. When future decisions need to be made — when new domains are added, when scoring formulas are adjusted, when new features are proposed — these principles are the governing test.

**1. Evidence over assertion.** A claim has value only to the extent it can be verified. The framework's three-layer model exists because claims (declarative), tendencies (behavioural), and proof (lab performance) are structurally different kinds of evidence. None alone is sufficient. Together, they create a coherent picture.

**2. Production realism over academic exercise.** Assessment environments replicate real infrastructure, real failure modes, and real time pressure. The framework does not test theoretical knowledge in isolation — it tests the ability to apply knowledge when systems are failing and the documentation does not cover the specific situation.

**3. Transparency and auditability.** Every score is formula-driven, traceable, and explainable. No black boxes. A candidate can understand how their score was calculated. An employer can verify the methodology. A regulator can audit the process. This is not just a design preference — it is a hard requirement for deployment in regulated industries.

**4. Fairness by design.** The framework must not produce systematically different outcomes based on gender, nationality, educational background, language, or any other characteristic unrelated to engineering capability. This is tested empirically, not assumed structurally. Adverse impact testing is a framework requirement, not an optional add-on.

**5. Technology domains evolve; the evaluation model is stable.** The 23 domains in this version will change. New domains will emerge, existing domains will be deprecated, competency definitions will be updated. But the three-layer evaluation model, the proficiency level structure, and the coherence scoring architecture are designed to remain stable across domain changes. The model evaluates capability. The domains define what capability means in a specific technology context.

**6. The framework is not the platform.** The framework defines what must be measured and how. The platform implements the measurement. A framework requirement that cannot be implemented is a framework defect, not a platform limitation. An implementation that deviates from the framework is a platform defect.

**7. The candidate is a participant, not a subject.** Candidates are assessed with their informed consent, receive detailed feedback on their performance, control how their data is shared, and can challenge evaluation decisions through a defined process. Assessment is something done with the candidate, not to the candidate.

---

## Chapter 6 — Three-Layer Evaluation Model

The Scalyz framework evaluates technical competency through three independent layers. Each layer captures a structurally different kind of evidence. The layers are independent in measurement and combined in scoring.

### Layer 1 — Declarative (What You Claim)

The Declarative layer analyses the candidate's professional narrative: CV, professional profile, certifications, and self-declared experience. It extracts structured signals — technology breadth, experience depth, production exposure claims, and the coherence of the technology stack described.

The output is the **Declarative Competency Score (DCS)**.

This layer is necessary because it captures breadth and trajectory that cannot be efficiently tested in a lab. But it is inherently unverified — it represents what the candidate claims, not what they have proven.

### Layer 2 — Behavioural (How You Work)

The Behavioural layer evaluates observable work tendencies using the Scalyz Work Behaviour Model. It does not classify personality. It identifies how the candidate naturally approaches engineering work: whether they tend toward building and shipping (Builder), toward reliability and rigour (Guardian), or toward strategic exploration and innovation (Explorer).

The output is the **Behavioural Fit Score (BFS)**.

This layer is captured through structured observation during the lab, not through a self-report questionnaire. How someone works under pressure is more revealing than how they describe their work style in calm conditions.

### Layer 3 — Proven (What You Demonstrate)

The Proven layer is the core of the framework. It places the candidate in a realistic production environment — a Scalyz Lab — and presents them with a scenario that requires diagnosis, remediation, documentation, and architectural judgment. The lab is timed. The environment is instrumented. The outputs are measurable.

The output is the **Proof Score (PS)**.

This layer carries the highest weight in the final score because it is the only layer that produces direct, observable evidence of engineering capability under production-like conditions.

### The Coherence Score — Fusion

The three layers are combined into a **Coherence Score (CS)** that represents the overall validated competency. The fusion formula weights each layer according to its evidentiary strength and applies coherence detection to identify candidates whose layers tell inconsistent stories.

Full details of each layer's methodology and the coherence scoring model are in Chapters 11–14.

---

## Chapter 7 — Proficiency Levels

The framework defines five proficiency levels. These are not job titles or seniority bands. They describe observable engineering capability — what someone at that level can be expected to do reliably, independently, and under real production conditions.

### Level 1 — Assisted

The engineer works under guidance. They can perform defined tasks when given clear instructions but require supervision for non-routine situations. They follow documented procedures and escalate when conditions deviate from the expected path.

In a Scalyz Lab, an L1 candidate identifies the most obvious symptoms, follows documented troubleshooting steps, and may resolve straightforward issues with reference to documentation. They are not expected to diagnose root causes in complex failure scenarios.

Typical roles: Junior Engineer, Associate Cloud Engineer, Graduate Infrastructure Engineer.

### Level 2 — Operational

The engineer works independently on standard tasks. They understand the systems they operate, can diagnose common failure patterns without guidance, and produce reliable work within their domain of experience. They know when they are outside their depth and escalate appropriately.

In a Scalyz Lab, an L2 candidate diagnoses standard failure modes, applies correct fixes, and documents their work. They may struggle with unfamiliar failure patterns or multi-system cascading issues but demonstrate solid fundamentals.

Typical roles: Cloud Engineer, DevOps Engineer, Infrastructure Engineer, Platform Engineer (junior).

### Level 3 — Reliable

The engineer is trusted to handle complex, ambiguous situations independently. They diagnose non-obvious root causes, understand how failures cascade across systems, make sound judgment calls under pressure, and produce work that other engineers can rely on. They mentor less experienced team members.

In a Scalyz Lab, an L3 candidate identifies root causes that are not immediately obvious, distinguishes red herrings from real issues, applies fixes that address the underlying problem rather than the symptoms, and documents their reasoning clearly enough for a peer review.

Typical roles: Senior Cloud Engineer, Senior SRE, Senior Platform Engineer, Senior DevOps Engineer.

### Level 4 — Advanced

The engineer operates at the architectural level. They design systems that others build. They anticipate failure modes in advance. They make cross-domain trade-off decisions — balancing cost, performance, reliability, and security — with confidence and evidence. They define standards and practices that the broader team follows.

In a Scalyz Lab, an L4 candidate not only resolves the scenario but critiques the architecture that allowed the failure, proposes systemic improvements, and demonstrates awareness of implications beyond the immediate problem scope.

Typical roles: Staff Engineer, Principal SRE, Cloud Architect, Platform Architect.

### Level 5 — Expert

The engineer defines the state of practice. They have deep expertise across multiple domains and have demonstrated that expertise in large-scale production environments. They influence technology strategy at the organisational level. They are recognised as authorities in their specialisation.

L5 assessment is qualitatively different from L1–L4 assessment and typically involves portfolio review, architectural design challenges, and structured technical interviews alongside lab scenarios.

Typical roles: Distinguished Engineer, Fellow, VP of Engineering (technical track), Chief Architect.

### Level Alignment with European Standards

The Scalyz proficiency levels are designed to be conceptually compatible with the European e-Competence Framework (e-CF) proficiency dimensions and the European Qualifications Framework (EQF) levels 4–8. This is an alignment, not a formal equivalence — each framework measures different things with different methods. A mapping table is provided in the governance documentation to facilitate use in procurement and regulatory contexts where EQF or e-CF references are expected.

| Scalyz Level | Indicative e-CF Range | Indicative EQF Range |
|---|---|---|
| L1 — Assisted | e-1 to e-2 | EQF 4–5 |
| L2 — Operational | e-2 to e-3 | EQF 5–6 |
| L3 — Reliable | e-3 | EQF 6 |
| L4 — Advanced | e-3 to e-4 | EQF 7 |
| L5 — Expert | e-4 to e-5 | EQF 7–8 |

---

# Part III — Technical Competency Architecture

---

## Chapter 8 — Competency Domains

### 8.1 Domain Architecture

The framework organises technical competencies into domains — distinct areas of engineering knowledge and practice that can be independently assessed and scored. Domains are the atomic units of the competency model.

Each domain has:

- A definition: what the domain covers and what it does not
- Proficiency expectations at each level: what L1 through L5 look like in this domain
- A decay classification: how fast knowledge in this domain becomes stale (see Chapter 15)
- A role relevance map: which roles require this domain and at what minimum level

Domains are not permanent. The framework includes a Domain Lifecycle Protocol (Chapter 18) for adding, updating, and deprecating domains as the technology landscape evolves.

### 8.2 Core Domains (v1.1)

The following 23 domains constitute the core competency catalogue. They represent the technology areas most commonly encountered in cloud infrastructure, platform engineering, DevOps, and SRE roles across all industries.

1. **Linux Systems Administration** — Kernel, process management, filesystems, networking stack, package management, systemd, security hardening. The foundational domain for virtually all infrastructure engineering roles.

2. **Networking and Protocols** — TCP/IP, DNS, HTTP/TLS, load balancing, routing, firewalling, VPN, service mesh networking. Includes both on-premises and cloud networking models.

3. **Containerisation** — Docker, container runtimes, image building, registry management, runtime security, resource isolation. The execution layer beneath orchestration.

4. **Container Orchestration (Kubernetes)** — Cluster architecture, workload management, networking (CNI, Ingress, Services), storage (CSI, PV/PVC), RBAC, admission control, custom resources, operator patterns. The framework's deepest and most heavily scenario-tested domain.

5. **Cloud Computing — AWS** — EC2, VPC, IAM, S3, RDS, EKS, Lambda, CloudWatch, CloudTrail, Organizations, Cost Explorer. Assessed as architectural capability, not console navigation.

6. **Cloud Computing — Azure** — AKS, Virtual Networks, Azure AD, Storage Accounts, Azure Monitor, Azure Policy, Defender for Cloud. Parallel structure to the AWS domain.

7. **Cloud Computing — GCP** — GKE, VPC, IAM, Cloud Storage, Cloud SQL, Operations Suite, Security Command Centre. Parallel structure to the AWS and Azure domains.

8. **Infrastructure as Code** — Terraform, Pulumi, CloudFormation, Ansible, state management, module design, drift detection, testing strategies, GitOps integration.

9. **CI/CD Pipelines** — Pipeline design, build automation, artifact management, deployment strategies (blue-green, canary, rolling), pipeline security, GitOps workflows.

10. **GitOps and Source Control** — Git workflows, branching strategies, merge conflict resolution, repository management, GitOps controllers (ArgoCD, Flux), reconciliation patterns.

11. **Monitoring and Observability** — Metrics (Prometheus, Grafana, Datadog), logging (ELK, Loki, Fluentd), tracing (Jaeger, Tempo), alerting design, SLI/SLO/SLA definition, observability architecture.

12. **Security Hardening and Compliance** — Vulnerability management, patch management, CIS benchmarks, compliance frameworks (SOC2, ISO 27001), audit logging, encryption at rest and in transit.

13. **Identity and Access Management** — Authentication, authorisation, RBAC, ABAC, federation (SAML, OIDC), secrets management, least-privilege design, zero-trust principles.

14. **Incident Management** — Incident response, on-call practices, escalation procedures, post-mortem writing, root cause analysis, communication during incidents, SLA management.

15. **Database Administration** — Relational (PostgreSQL, MySQL), NoSQL (MongoDB, DynamoDB, Redis), replication, backup/restore, performance tuning, migration, managed vs self-hosted trade-offs.

16. **Messaging and Event Streaming** — Kafka, RabbitMQ, SQS/SNS, event-driven architecture, message ordering, exactly-once delivery, dead letter queues, schema evolution.

17. **Service Mesh** — Istio, Linkerd, Consul Connect, traffic management, mutual TLS, observability integration, sidecar patterns, performance impact management.

18. **API Gateway and Management** — API design, gateway patterns, rate limiting, authentication at the edge, API versioning, developer portal, traffic management.

19. **Cost Engineering (FinOps)** — Cloud cost visibility, resource right-sizing, reservation strategies, cost allocation, showback/chargeback, FinOps organisational patterns, waste identification.

20. **Chaos Engineering and Resilience** — Failure injection, steady-state validation, blast radius control, GameDay design, resilience patterns (circuit breaker, bulkhead, retry), disaster recovery testing.

21. **Serverless and Event-Driven Architecture** — Function-as-a-Service, event routing, cold start management, concurrency control, serverless security, step functions and workflow orchestration.

22. **Edge Computing and CDN** — Content delivery, edge compute platforms, caching strategies, global load balancing, latency optimisation, edge security.

23. **AI/ML Infrastructure and Operations** — ML pipeline orchestration, GPU scheduling, model serving, feature stores, experiment tracking, ML monitoring, responsible AI engineering controls.

### 8.3 Domain Extensibility — Industry-Specific Domains

The 23 core domains cover the technology areas common to all industries. However, specific industries have technical domains that are specialised and not universally applicable. The framework is explicitly designed to accommodate these.

Industry-specific domains follow the same structure as core domains (definition, proficiency expectations, decay classification, role relevance) but are organised under industry vertical modules rather than the core catalogue.

Examples of industry-specific domains that are currently under evaluation or in use:

| Industry | Domain | Rationale |
|---|---|---|
| Financial Services | Core Banking Platform Engineering | Mainframe-to-cloud migration, payment processing infrastructure |
| Financial Services | Regulatory Technology Infrastructure | DORA compliance systems, regulatory reporting pipelines |
| Financial Services | Trading System Reliability | Ultra-low latency requirements, market data infrastructure |
| Insurance | Actuarial Platform Engineering | High-performance computing for actuarial models |
| Healthcare | Clinical Data Platform Engineering | HL7/FHIR interoperability, medical data compliance |
| Energy | OT/IT Convergence | SCADA integration, industrial control system security |
| Public Sector | Data Sovereignty and Hybrid Infrastructure | On-premises + cloud in regulated government environments |

Adding a new industry-specific domain follows the Domain Lifecycle Protocol in Chapter 18 and requires approval by the Scalyz Technical Board.

---

## Chapter 9 — Industry Vertical Modules — Financial Services Focus

### 9.1 Why Financial Services First

Scalyz's primary industry focus is Financial Services — banking, insurance, capital markets, and payments. This is not arbitrary. Financial Services has the highest concentration of factors that make competency validation critical:

**Regulatory pressure.** DORA (Digital Operational Resilience Act), NIS2, PCI-DSS, ECB cloud outsourcing guidelines, and national financial regulators all create requirements — explicit or implied — for financial institutions to demonstrate adequate technical competency in their IT operations. The consequence of failure is not reputational but regulatory: fines, remediation orders, and restrictions on business operations.

**Cost of failure.** A misconfigured Kubernetes cluster in a non-regulated industry might cause a service outage. The same misconfiguration in a core banking platform can disrupt payment processing for millions of customers, create regulatory reporting failures, and generate systemic risk concerns.

**Hiring volume.** Financial institutions are among the largest employers of cloud engineers, SREs, and platform engineers in Europe. The volume of hiring decisions and the cost per bad hire are both exceptionally high.

**Willingness to invest.** Regulated financial institutions budget for compliance and quality assurance. They are accustomed to paying for structured validation. They are the ideal early market for an evidence-based competency platform.

### 9.2 The Financial Services Module

The Financial Services module is not a separate framework. It is a set of overlays — additional scenario packs, regulatory alignment mappings, domain extensions, and role profiles — that sit on top of the core framework and specialise it for financial services contexts.

**Regulatory Alignment Layer.** A structured mapping between framework competency domains and specific regulatory requirements. For example:

- DORA Article 5 (ICT risk management) → maps to domains: Security Hardening, Identity and Access Management, Incident Management, Monitoring and Observability
- DORA Article 11 (ICT-related incident management) → maps to domains: Incident Management, Monitoring and Observability, CI/CD Pipelines (for deployment rollback capability)
- PCI-DSS Requirement 6 (secure systems development) → maps to domains: CI/CD Pipelines, Security Hardening, API Gateway and Management

A full regulatory alignment table is provided in Appendix D.

**Financial Services Scenario Packs.** Lab scenarios specifically designed for financial services infrastructure contexts: core banking system failures, payment processing incidents, market data pipeline disruptions, and regulatory reporting infrastructure issues. These scenarios use the same framework structure as all Scalyz Labs but include financial-services-specific infrastructure components, compliance requirements, and failure modes.

**Financial Services Role Profiles.** Extended role-domain mappings for roles specific to financial services: Core Banking Platform Engineer, Payment System SRE, Trading Infrastructure Engineer, Regulatory Technology Specialist, Financial Cloud Architect. These profiles define which domains are required at which levels for each role, including the industry-specific domains listed in section 8.3.

### 9.3 Other Industries

The framework is open to other industries. The Financial Services module is a template — the same overlay structure (regulatory alignment, scenario packs, role profiles, industry-specific domains) can be applied to any industry vertical.

Industries that will benefit from the core framework without requiring a dedicated module include technology companies, consulting firms, cloud service providers, and any organisation with significant cloud infrastructure. The 23 core domains cover their needs directly.

Industries that will benefit from a dedicated module — because they have specific regulatory requirements, failure modes, or technical domains — include Healthcare and Life Sciences, Public Sector and GovTech, Energy and Critical Infrastructure, and Telecommunications. These modules are planned for development according to the platform roadmap (Chapter 4) but are not included in this version of the framework.

---

## Chapter 10 — Major IT Roles and Role-Domain Mapping

### 10.1 Role Architecture

The framework defines major IT roles as composites of domain requirements at specified proficiency levels. A role is not a job title — it is a competency profile that describes the minimum domain coverage and level expected for a practitioner in that role to be effective.

Organisations may use different job titles for equivalent roles. The framework maps to the underlying competency structure, not the title.

### 10.2 Role Catalogue

The following 27 roles are defined in the core framework. Each role has a primary behaviour profile expectation (Builder, Guardian, or Explorer — see Chapter 12) and a minimum domain coverage map.

| # | Role | Primary Behaviour | Core Domains (minimum count) | Typical Level Range |
|---|---|---|---|---|
| 1 | Junior Cloud Engineer | Builder | 4–6 | L1–L2 |
| 2 | Cloud Engineer | Builder | 6–8 | L2–L3 |
| 3 | Senior Cloud Engineer | Builder/Guardian | 8–10 | L3–L4 |
| 4 | Cloud Architect | Explorer | 10–14 | L4–L5 |
| 5 | Junior DevOps Engineer | Builder | 4–6 | L1–L2 |
| 6 | DevOps Engineer | Builder | 6–9 | L2–L3 |
| 7 | Senior DevOps Engineer | Builder/Guardian | 9–12 | L3–L4 |
| 8 | Platform Engineer | Builder | 6–8 | L2–L3 |
| 9 | Senior Platform Engineer | Builder/Guardian | 8–11 | L3–L4 |
| 10 | Platform Architect | Explorer | 10–14 | L4–L5 |
| 11 | SRE (Site Reliability Engineer) | Guardian | 7–10 | L2–L3 |
| 12 | Senior SRE | Guardian | 10–13 | L3–L4 |
| 13 | Principal SRE | Guardian/Explorer | 12–16 | L4–L5 |
| 14 | Infrastructure Engineer | Builder | 5–7 | L2–L3 |
| 15 | Senior Infrastructure Engineer | Builder/Guardian | 7–10 | L3–L4 |
| 16 | Network Engineer | Guardian | 4–6 | L2–L3 |
| 17 | Senior Network Engineer | Guardian | 6–8 | L3–L4 |
| 18 | Security Engineer | Guardian | 5–8 | L2–L3 |
| 19 | Senior Security Engineer | Guardian | 8–11 | L3–L4 |
| 20 | Security Architect | Guardian/Explorer | 10–14 | L4–L5 |
| 21 | Database Engineer | Builder | 4–6 | L2–L3 |
| 22 | Senior Database Engineer | Builder/Guardian | 6–9 | L3–L4 |
| 23 | FinOps Engineer | Builder | 5–7 | L2–L3 |
| 24 | Senior FinOps Engineer | Builder/Explorer | 7–10 | L3–L4 |
| 25 | ML/AI Infrastructure Engineer | Builder/Explorer | 6–9 | L2–L3 |
| 26 | Senior ML/AI Infrastructure Engineer | Builder/Explorer | 9–12 | L3–L4 |
| 27 | Staff/Distinguished Engineer | Explorer | 14–18 | L4–L5 |

The complete domain-by-domain mapping for each role — specifying which domains are required and at what minimum proficiency level — is provided in Appendix B.

### 10.3 Financial Services Extended Roles

The Financial Services module (Chapter 9) adds the following specialised roles:

| # | Role | Primary Behaviour | Additional Domains | Typical Level Range |
|---|---|---|---|---|
| FS-1 | Core Banking Platform Engineer | Builder/Guardian | Core Banking Platform Eng. | L3–L4 |
| FS-2 | Payment System SRE | Guardian | Core Banking Platform Eng. | L3–L4 |
| FS-3 | Trading Infrastructure Engineer | Builder | Trading System Reliability | L3–L5 |
| FS-4 | Regulatory Technology Specialist | Guardian | Regulatory Tech Infrastructure | L3–L4 |
| FS-5 | Financial Cloud Architect | Explorer/Guardian | Core Banking, Regulatory Tech | L4–L5 |

---

# Part IV — The Three Evaluation Layers in Detail

---

## Chapter 11 — Layer 1 — Declarative Skill Analysis (DCS)

### 11.1 Purpose

The Declarative layer extracts structured competency signals from the candidate's professional narrative — the information that existed before the assessment began. It answers the question: *based on what this person describes about their career, what should we expect?*

The DCS is explicitly not a truth layer. It is a claims layer. Its purpose is to set expectations that Layer 3 (the lab) will either confirm or contradict. The gap between DCS and PS is itself a powerful signal — it drives the coherence detection profiles in Chapter 14.

### 11.2 Input Sources

The DCS engine processes:

- Structured CV or professional profile (parsed and normalised)
- Certification records (verified where possible)
- Self-declared domain experience (years, context, depth indicators)
- Technology stack description (coherence of the described stack)
- Role history (progression, scope of responsibility)

### 11.3 Scoring Components

The Declarative Competency Score is calculated as:

```
DCS = (0.20 × SkillCoverage) + (0.15 × BuzzwordClarity) + (0.25 × ExperienceDepth)
    + (0.25 × ProductionExposure) + (0.15 × TechnologyCoherence)
```

**SkillCoverage (0–100):** The proportion of the target role's required domains that the candidate's profile mentions, weighted by the relevance of each domain to the role. A candidate who covers 12 of 14 required domains for a Cloud Architect role scores higher than one who covers 8, regardless of claimed depth.

**BuzzwordClarity (0–100):** A signal that distinguishes between candidates who list technology names from those who describe what they did with the technology. "Kubernetes" scores lower than "Designed and operated a 200-node EKS cluster with Istio service mesh and custom HPA policies." This is assessed by natural language analysis and validated against known patterns of keyword inflation.

**ExperienceDepth (0–100):** How long and how deeply the candidate has worked in each relevant domain, weighted by recency. Five years of active production Kubernetes experience within the last three years scores higher than two years of Kubernetes experience six years ago.

**ProductionExposure (0–100):** Evidence that the candidate has operated in production environments — incident response, on-call rotation, production deployments, capacity planning — rather than exclusively development or testing environments.

**TechnologyCoherence (0–100):** The internal consistency of the described technology stack. A candidate who describes deep Kubernetes experience alongside Terraform, Prometheus, and ArgoCD tells a coherent story. A candidate who describes deep Kubernetes experience alongside COBOL, Lotus Notes, and Flash tells an incoherent story. Incoherence is not automatically disqualifying — career transitions are real — but it is a signal.

### 11.4 Limitations

The DCS has structural limitations that the framework acknowledges:

- It relies on self-reported data. Candidates may overstate or understate their experience.
- It is language-dependent. Candidates who write well score higher on BuzzwordClarity, which may not correlate with engineering capability.
- It does not verify claims. The DCS says "based on what you describe, we expect L3 capability in Kubernetes." The lab determines if that expectation is met.

These limitations are acceptable because the DCS carries only 20% weight in the final Coherence Score, and because the gap between DCS expectation and lab performance is itself a diagnostic signal.

---

## Chapter 12 — Layer 2 — Work Behaviour Evaluation (BFS)

### 12.1 The Scalyz Work Behaviour Model

The framework does not use personality tests, type indicators, or self-report questionnaires for behavioural evaluation. These tools measure self-perception, not observable work behaviour.

Instead, the framework uses the **Scalyz Work Behaviour Model** — a simplified, observable model with three profiles that describe how engineers naturally approach engineering work. These profiles are not personality types. They are work tendencies — observable patterns in how someone prioritises, communicates, and makes decisions under working conditions.

The three profiles are:

**Builder** — Delivery-oriented engineers who focus on getting things built, shipped, and working. Builders gravitate toward feature delivery, automation, tooling creation, and reducing friction. Under pressure, they prioritise "make it work" over "make it perfect." Their risk pattern is shipping too fast with insufficient testing or documentation. Their strength is velocity and pragmatism.

Observable signals in a lab context: starts working immediately, produces functional solutions quickly, may skip documentation unless prompted, prioritises resolution over explanation, iterates rapidly.

**Guardian** — Reliability-oriented engineers who focus on stability, correctness, and risk management. Guardians gravitate toward monitoring, incident response, security hardening, and process improvement. Under pressure, they prioritise "don't make it worse" over "fix it fast." Their risk pattern is over-cautioning and slowing delivery. Their strength is preventing costly mistakes.

Observable signals in a lab context: reads the full scenario before acting, validates assumptions before applying fixes, tests fixes in isolation before applying to the production environment, documents thoroughly, raises concerns about side effects.

**Explorer** — Strategy-oriented engineers who focus on architecture, trade-offs, and long-term design. Explorers gravitate toward system design, technology evaluation, cross-team coordination, and novel problem-solving. Under pressure, they prioritise "understand the root cause" over "apply the fix." Their risk pattern is over-thinking and analysis paralysis. Their strength is seeing connections and designing systems that others can build on.

Observable signals in a lab context: spends more time on diagnosis than remediation, asks questions about the broader system context, critiques the architecture rather than just fixing the symptoms, proposes systemic improvements.

### 12.2 Why Not Belbin, MBTI, or Similar?

The framework deliberately avoids established personality and team-role models for three reasons:

First, they measure self-reported personality traits, not observable engineering work behaviour. How someone describes themselves on a questionnaire and how they actually work under production pressure are frequently different things.

Second, they carry legal and ethical risks when used in employment decisions. Using personality classification as a hiring signal is contested in employment law in multiple EU jurisdictions.

Third, they are not specific to engineering. A model that works for marketing teams, sales teams, and engineering teams equally well is not specific enough to capture the engineering-specific behavioural signals that predict performance in infrastructure roles.

The Scalyz Work Behaviour Model is intentionally narrower, observable, and engineering-specific.

### 12.3 Scoring — The Behavioural Fit Score (BFS)

Every role in the framework has a target behaviour profile — the blend of Builder, Guardian, and Explorer tendencies that the role most benefits from. The Behavioural Fit Score measures how well the candidate's observed work behaviour aligns with the target profile for the specific role.

```
BFS = Σ(ProfileScore_i × RoleProfileWeight_i) for i in {Builder, Guardian, Explorer}
```

Where:

- **ProfileScore_i** (0–100) is the strength of each behaviour profile as observed during the lab
- **RoleProfileWeight_i** is the target weight for each profile for the specific role being assessed

Example: A Senior SRE role has a target profile of Builder: 0.25, Guardian: 0.55, Explorer: 0.20. A candidate who scores Builder: 60, Guardian: 85, Explorer: 45 produces:

```
BFS = (60 × 0.25) + (85 × 0.55) + (45 × 0.20)
    = 15.0 + 46.75 + 9.0
    = 70.75
```

### 12.4 Observation Protocol

Behavioural signals are captured by trained assessors observing the candidate during the lab (in real-time or via replay) using a structured observation checklist. The checklist specifies concrete, observable actions for each profile — not interpretations, not inferences.

The Inter-Rater Reliability programme (Chapter 21) ensures that different assessors observing the same lab session produce consistent behavioural profile scores. This calibration is critical for the BFS to be defensible in regulated employment contexts.

---

## Chapter 13 — Layer 3 — Immersive Validation — Scalyz Labs (PS)

### 13.1 What a Scalyz Lab Is

A Scalyz Lab is a timed, instrumented, production-realistic environment in which the candidate demonstrates their engineering capability by working on real infrastructure with real problems.

It is not a coding test. It is not an algorithm challenge. It is not a quiz.

A Scalyz Lab replicates the kind of work that the target role does in production: diagnosing a system failure, remediating a misconfiguration, documenting the root cause for a team post-mortem, critiquing an architecture for weaknesses, and troubleshooting under time pressure.

### 13.2 Lab Design Principles

Every Scalyz Lab is designed following these principles:

**Production realism.** The environment uses real infrastructure components — actual Kubernetes clusters, actual cloud resources, actual monitoring stacks. The failures are realistic: misconfigured YAML, namespace mismatches, port errors, certificate problems, permission issues. Not contrived puzzles — real bugs that real engineers encounter in real production environments.

**Compounding failures.** Scenarios at L3 and above contain multiple independent root causes that compound to produce observed symptoms. This tests diagnostic reasoning, not just fix-it knowledge. A candidate who fixes one problem but misses the second has demonstrated incomplete capability.

**Deliberate red herrings.** Real production incidents contain misleading signals. So do Scalyz Labs. All pods showing "Running" status does not mean all pods are healthy. An ALB showing healthy targets does not mean the application is reachable. The ability to filter signal from noise is a core L3+ competency.

**Observable candidate behaviour.** The lab environment is instrumented to capture the candidate's actions: commands executed, files modified, time spent per task, order of investigation. This data feeds both the Proof Score and the Behavioural observation.

### 13.3 Task Types

Each Scalyz Lab includes tasks from five categories, weighted according to the target role and level:

**Diagnosis** — Identify the root cause(s) of the observed problem. The candidate is presented with symptoms and must determine what is actually broken, using whatever tools and investigation methods they choose. Weighted more heavily at L3+ where diagnostic complexity increases.

**Remediation** — Fix the identified problem(s). The fix must be production-appropriate: correct, minimal, non-destructive, and reversible. A fix that works but leaves the system in a fragile state is scored as a "workaround," not an "optimal fix."

**Documentation** — Produce a post-mortem or incident report that explains what happened, why, how it was fixed, and what should be done to prevent recurrence. This tests communication and the ability to transfer knowledge — a critical L3+ competency.

**Architectural Critique** — Evaluate the design of the system (or a component of it) and identify weaknesses, single points of failure, or improvement opportunities. This is weighted more heavily at L4+ where architectural judgment is a core requirement.

**Troubleshooting Under Pressure** — A time-boxed challenge where the candidate must resolve an issue with limited information and under explicit time constraints. This tests composure, prioritisation, and the ability to work effectively when conditions are not ideal.

### 13.4 Scoring — The Proof Score (PS)

```
PS = [(DiagnosisScore × 0.25) + (RemediationScore × 0.35) + (DocumentationScore × 0.15)
   + (ArchCritiqueScore × 0.15) + (TroubleshootScore × 0.10)] × EfficiencyMultiplier
```

**EfficiencyMultiplier** ranges from 0.85 to 1.15 and reflects the candidate's time management. A candidate who completes all tasks within the expected timeframe and in a logical order receives a multiplier above 1.0. A candidate who spends excessive time on one task at the expense of others, or who works in a disorganised sequence, receives a multiplier below 1.0.

Each task score is assessed on a scale of 0–100 with defined rubric thresholds:

| Score Range | Classification | Meaning |
|---|---|---|
| 0–29 | Not Demonstrated | Candidate did not meaningfully attempt or failed fundamentally |
| 30–49 | Partial | Candidate showed relevant knowledge but did not achieve a complete or correct outcome |
| 50–69 | Competent | Candidate achieved a correct outcome with minor issues or inefficiencies |
| 70–84 | Strong | Candidate achieved a correct, efficient outcome with good practice |
| 85–100 | Exceptional | Candidate demonstrated mastery beyond the expected level |

### 13.5 Lab Scenario Governance

Lab scenarios are not created ad hoc. They follow a structured creation, review, and validation process:

1. Scenarios are designed by domain experts following the framework's scenario design specification
2. Each scenario is reviewed by the Incident Intelligence process to ensure failure modes are production-realistic
3. Each scenario is calibrated to its target proficiency level by the Difficulty Calibration process
4. Each scenario passes a validation dry-run before deployment — confirming that all bugs are solvable, all manifests are valid, all expected commands produce expected outputs, and instructions are unambiguous
5. Each scenario carries version metadata linking it to the framework version under which it was designed

The Scalyz Technical Board approves the scenario validation process. Individual scenario approvals are delegated to the Scalyz scenario quality team.

---

## Chapter 14 — The Coherence Score — Fusing All Three Layers

### 14.1 The Coherence Formula

The Coherence Score combines the three layer scores into a single validated competency measure:

```
CS = (0.20 × DCS) + (0.15 × BFS) + (0.65 × PS)
```

The weights reflect evidentiary strength:

- The Proof Score carries 65% because it is the only layer that produces direct, observed, verified evidence of engineering capability
- The Declarative Score carries 20% because professional experience and breadth add context that a single lab session cannot fully capture
- The Behavioural Fit Score carries 15% because work behaviour alignment with the target role is meaningful but secondary to demonstrated capability

### 14.2 Coherence Detection Profiles

The framework does not simply average the three layer scores. It analyses the pattern of agreement and disagreement between layers to identify specific assessment profiles. These profiles are diagnostic — they tell the assessor something important about the candidate beyond the raw score.

**Profile 1 — Confirmed Competency.** DCS, BFS, and PS are consistent. The candidate's claims, behaviour, and demonstrated capability tell the same story. This is the ideal case: high confidence in the assessment.

**Profile 2 — Overstatement Risk.** DCS is significantly higher than PS. The candidate's professional narrative describes a higher level of capability than the lab performance demonstrates. This does not mean the candidate is lying — it may mean their experience is broader than deep, or that their best work is in a domain not covered by this specific lab scenario. But it is a flag for the hiring organisation: additional verification is warranted before relying on the declared experience.

**Profile 3 — Underestimated Talent.** PS is significantly higher than DCS. The candidate's lab performance exceeds what their CV or profile would suggest. This is common among engineers who are poor self-promoters, who have unconventional career paths, or who work in organisations where titles do not reflect actual responsibility. This profile is a signal to look more closely — there may be more capability here than the traditional screening process would surface.

**Profile 4 — High Potential.** PS is moderate at the target level, but the Learning Velocity Signal (Chapter 16) is strong. The candidate may not have the depth today, but they demonstrate the ability to acquire it rapidly. This profile is particularly relevant for L1–L2 candidates where current depth is limited and growth trajectory is the most predictive signal.

**Profile 5 — Critical Mismatch.** BFS is significantly misaligned with the role's target behaviour profile. The candidate may be technically capable but their natural work style is a poor fit for the specific role being assessed. A strong Builder being assessed for a role that requires Guardian behaviour may produce excellent technical results but struggle in the operational aspects of the role.

### 14.3 Overall Level Assignment

The Coherence Score maps to a proficiency level assignment using the following thresholds:

| CS Range | Level Assignment | Confidence |
|---|---|---|
| 85–100 | Target level confirmed | High |
| 70–84 | Target level confirmed | Standard |
| 55–69 | Target level marginal — may be assigned one level below target | Moderate |
| 40–54 | Below target level — assigned one level below | Standard |
| Below 40 | Significantly below target — detailed review recommended | Low |

The level assignment is not purely mechanical. The coherence detection profile modifies the interpretation. A candidate with CS 62 and a "High Potential" profile is assessed differently from a candidate with CS 62 and an "Overstatement Risk" profile.

---

# Part V — Skills Lifecycle and Intelligence

---

## Chapter 15 — Skills Decay and Temporal Modelling

### 15.1 The Problem — Skills Are Not Static

A Scalyz assessment measures competency at a point in time. But technology domains evolve at different rates, and an engineer's knowledge decays if not actively maintained. An assessment result from 18 months ago may still be a reliable indicator for Linux Systems Administration fundamentals, but may be significantly less reliable for a fast-evolving domain like AI/ML Infrastructure or a cloud platform that has undergone major API changes.

The framework addresses this by assigning every domain a decay classification and every assessment result an expiry date.

### 15.2 Domain Decay Classifications

Each domain is classified into one of three decay tiers:

**Tier 1 — Slow Decay (36-month validity).** Domains where the fundamental knowledge base changes slowly. Core principles, protocols, and architectures evolve over years, not months. Specific tool versions may change, but the underlying competency transfers.

Tier 1 domains: Linux Systems Administration, Networking and Protocols, Database Administration (fundamentals), Incident Management (process knowledge).

**Tier 2 — Moderate Decay (24-month validity).** Domains where the technology landscape evolves meaningfully over a 1–2 year cycle. New features, new best practices, and new failure patterns emerge regularly, and engineers who do not stay current lose practical relevance.

Tier 2 domains: Containerisation, Container Orchestration (Kubernetes), Infrastructure as Code, CI/CD Pipelines, GitOps, Monitoring and Observability, Security Hardening, Identity and Access Management, Messaging and Event Streaming, Service Mesh, API Gateway, Cost Engineering, Chaos Engineering, Serverless Architecture.

**Tier 3 — Fast Decay (18-month validity).** Domains where the technology, tools, and best practices change rapidly. Specific cloud service implementations, AI/ML tooling, and edge computing platforms can shift significantly in under a year.

Tier 3 domains: Cloud Computing — AWS, Cloud Computing — Azure, Cloud Computing — GCP, AI/ML Infrastructure and Operations, Edge Computing and CDN.

### 15.3 Assessment Expiry and Revalidation

Every Scalyz assessment result carries an expiry date based on the slowest-decaying domain in the assessment. When an assessment expires, it is not deleted — it remains in the candidate's record as a historical data point. But it is marked as "expired" and cannot be used for active hiring or procurement decisions.

Candidates with expiring assessments are offered a **Revalidation Assessment** — a shortened lab that focuses on what has changed in the relevant domains since the original assessment. The revalidation is significantly shorter and more focused than a full assessment, recognising that the candidate has already demonstrated baseline capability.

Revalidation creates a longitudinal record: the candidate's profile shows capability over time, not just at a single point. This trajectory data is valuable for both the candidate and employing organisations.

### 15.4 Decay Rate Calibration

The decay classifications above are initial estimates. They will be empirically calibrated using assessment data: if candidates who were assessed 20 months ago in a Tier 2 domain show no significant score degradation on revalidation, the decay rate for that domain may be reclassified. Conversely, if significant degradation is observed before the expected expiry, the decay rate should be shortened.

This calibration is the responsibility of the Scalyz Technical Board and is reviewed annually.

---

## Chapter 16 — Learning Agility and Velocity

### 16.1 Why Learning Agility Matters

Current capability is valuable. The capacity to acquire new capability is often more valuable — especially in domains where the technology landscape shifts faster than any engineer can stay fully current.

A candidate who scores L3 today and demonstrates strong learning agility may be a better hire than a candidate who scores L4 today but shows no evidence of continued growth. The first candidate is on a trajectory. The second may have peaked.

The framework captures learning agility through the **Learning Velocity Signal (LVS)** — a behavioural observation collected during the Scalyz Lab, not a separate test.

### 16.2 How the Learning Velocity Signal Is Captured

Scalyz Labs at L2 and above include deliberate elements that the candidate is unlikely to have encountered before. These are not trick questions — they are realistic components of the scenario that happen to use technologies, configurations, or failure patterns outside the expected knowledge base for the target level.

The assessor observes how the candidate responds to the unfamiliar element:

- **Systematic investigation.** The candidate examines logs, documentation, and system behaviour to understand the unfamiliar component before attempting to work with it. Positive signal.
- **Pattern recognition and transfer.** The candidate recognises similarities between the unfamiliar component and something they do know, and adapts their approach accordingly. Strong positive signal.
- **Rapid adaptation.** When a first approach fails, the candidate quickly adjusts their mental model and tries a different strategy. Positive signal.
- **Rigid pattern-matching.** The candidate tries to force-fit a solution from their existing knowledge base without adapting to the actual situation. Negative signal.
- **Avoidance.** The candidate skips the unfamiliar element entirely and focuses on what they already know. Negative signal (though rational time management in some contexts).

### 16.3 Learning Velocity Score (LVS)

The LVS is scored on a 0–100 scale and reported alongside the Proof Score. It does not directly affect the Coherence Score formula but is reported as a supplementary signal and contributes to the "High Potential" coherence detection profile.

| LVS Range | Classification |
|---|---|
| 80–100 | Rapid learner — strong adaptation observed |
| 60–79 | Capable learner — reasonable adaptation with some friction |
| 40–59 | Adequate — some adaptation but significant reliance on existing patterns |
| Below 40 | Limited adaptation — strong reliance on known patterns |

At L1–L2 levels, the LVS is often the most differentiating signal available, since candidates at these levels have limited domain depth to differentiate on.

---

## Chapter 17 — Collaborative Engineering Capability

### 17.1 Engineering Is a Team Activity

Framework v1.0 evaluated engineers as individuals. This was a reasonable starting point, but engineering in practice is almost never an individual activity. The effectiveness of an engineer depends not only on their personal skill but on how they communicate, how they handle knowledge asymmetry, how they contribute to shared understanding, and how they respond when they need to ask for help.

Version 1.1 introduces two signals that extend the individual assessment model toward collaborative capability.

### 17.2 Communication Clarity Score (CCS)

The Communication Clarity Score assesses the quality of the candidate's written and verbal communication during the lab. This is not a test of English fluency or writing style — it is a test of whether the candidate can explain what they found, why it matters, and what should be done about it in a way that a peer or a less experienced engineer can understand and act on.

The CCS is derived from:

- Post-mortem or incident documentation quality (from the Documentation task)
- Debrief explanation clarity (if the scenario includes a debrief component)
- In-lab annotations or comments (if the candidate documents their reasoning during investigation)

A diagnosis that is technically correct but incomprehensible to a peer has limited organisational value. The CCS captures this.

### 17.3 Knowledge Transfer Behaviour

At L3 and above, the framework observes whether the candidate naturally explains their findings in a way that would help a less experienced engineer handle the same problem in the future. This is assessed during the Documentation task and the debrief:

- Does the candidate explain the *why* behind the fix, not just the *what*?
- Does the candidate describe the investigation path, including dead ends, in a way that is instructive?
- Does the candidate identify preventive measures, not just corrective ones?

Knowledge transfer behaviour is a strong predictor of team-level value and mentoring capability. It is reported as a supplementary signal alongside the Proof Score.

### 17.4 Future — Collaborative Lab Scenarios

The framework anticipates the introduction of two-candidate collaborative lab scenarios in which two candidates work together on a shared scenario. These scenarios will capture additional signals: initiative distribution, communication under shared pressure, task division effectiveness, and disagreement resolution. Collaborative scenarios are planned for Phase 2 of the platform roadmap and will be specified in a future framework version.

---

## Chapter 18 — Emerging Technology Integration Process

### 18.1 The Domain Lifecycle Protocol

Technology does not stand still, and neither does the framework. The Domain Lifecycle Protocol defines how the competency domain catalogue evolves over time.

A domain passes through four lifecycle stages:

**Candidate.** The domain is under evaluation. It has been identified through technology signal scanning (job market data, cloud provider announcements, conference analysis, community trends) or submitted through the framework's public change process (Chapter 22). The Scalyz Technical Board assigns a working group to evaluate the domain for promotion.

**Active.** The domain has been promoted to the core catalogue or to an industry-specific module. It has a full definition, proficiency expectations at all relevant levels, a decay classification, and role relevance mappings. Scenarios exist or are in development. The domain is available for assessment.

**Maintenance.** The domain is still valid but its technology area is declining in market relevance. Existing assessments remain valid until expiry. No new scenarios are developed. The domain remains in the catalogue but is de-emphasised in role profiles.

**Deprecated.** The domain is no longer relevant. It is removed from active role profiles. Existing assessments and credentials that reference the domain remain in historical records but are annotated as covering a deprecated domain.

### 18.2 Promotion Criteria

A candidate domain is promoted to Active status when:

- At least three members of the Scalyz Technical Board support the domain's relevance
- Job market analysis shows meaningful and growing demand for the competency
- At least two client organisations have expressed interest in assessing the domain
- A domain definition, proficiency expectations, and at least one scenario have been developed and validated
- The domain does not duplicate an existing active domain (if overlap exists, the existing domain should be extended rather than a new domain created)

### 18.3 Domains Under Evaluation (v1.1)

The following technology areas are currently in Candidate status:

| Domain | Lifecycle Stage | Rationale |
|---|---|---|
| AI Governance and Responsible AI | Candidate | EU AI Act engineering controls; growing regulatory demand |
| Platform Engineering (Internal Developer Platform) | Candidate | Distinct specialisation growing beyond general DevOps |
| Zero Trust Architecture | Candidate | Architectural discipline distinct from IAM and security hardening |
| Supply Chain Security | Candidate | SBOM, dependency signing, post-Log4Shell awareness |
| Green Engineering / Sustainability | Candidate | EU sustainability reporting creating engineering demand |

---

# Part VI — The Experience Layer

---

## Chapter 19 — The Candidate Experience

### 19.1 Assessment Is Done with the Candidate, Not to Them

A Scalyz assessment is not a gatekeeping exercise. It is a structured opportunity for a candidate to demonstrate what they can do, receive honest feedback on where they stand, and understand how to develop further.

The candidate experience is designed around this principle. Every element — from the first communication to the final feedback report — treats the candidate as a professional participant who deserves clarity, respect, and useful information.

### 19.2 Pre-Assessment Orientation

Before the lab begins, the candidate receives:

- A clear explanation of the assessment structure: what the three layers are, how long each takes, what tools will be available
- A description of the lab environment: which technologies will be present, what access they will have, whether internet/documentation access is permitted
- A statement of the scoring methodology: not the scoring formulas in detail, but enough to understand what dimensions are being evaluated and how
- Practical logistics: time limits, break policies, technical requirements, support contact if the environment has issues

This orientation exists because research consistently shows that candidates perform more accurately — more representative of their true capability — when they understand the assessment process. Surprise and anxiety add noise. Clarity reduces it.

### 19.3 During the Lab

During the lab, the candidate has access to:

- A clear timer showing elapsed and remaining time
- Task status showing which tasks have been attempted and which remain
- Documentation access as specified in the scenario design (most scenarios permit documentation access because production engineers have documentation access)
- A support channel for environment issues (not for technical hints)

The lab environment is designed to feel like a production workspace, not an examination room. The goal is to observe how the candidate works in conditions that resemble real engineering work.

### 19.4 Post-Assessment Feedback Report

Every candidate who completes a Scalyz assessment receives a personalised feedback report within 48 hours. The report includes:

- **Overall proficiency level** demonstrated, with confidence indicator
- **Domain-by-domain performance** — which domains were strong, which showed gaps, at what level each domain was demonstrated
- **Behavioural profile** — the observed Builder/Guardian/Explorer balance and how it relates to the assessed role
- **Specific development recommendations** — concrete guidance on which domains to develop and what kind of practice or training would be most effective
- **Learning Velocity Signal** — whether the candidate demonstrated strong, moderate, or limited learning agility
- **Coherence profile** — in non-technical language, whether the assessment layers told a consistent story

The feedback report is the candidate's property. They can share it with current or prospective employers, use it for personal development planning, or keep it private.

### 19.5 Candidate-Controlled Data

The candidate controls their Scalyz data:

- They can access their full assessment record at any time
- They can control which employers or organisations can view their profile
- They can request corrections if they believe assessment data is inaccurate
- They can request deletion of their data, subject to legal retention requirements
- They can export their competency profile in a portable format

This is not only a GDPR requirement — it is a design principle. Engineers are more likely to engage with a platform that respects their autonomy.

---

## Chapter 20 — The Recruiter and Organisation Experience

### 20.1 More Than Scores

Organisations that use Scalyz do not simply receive scores. They receive structured intelligence that helps them make better hiring and workforce decisions.

### 20.2 Hiring Intelligence

For each assessed candidate, the organisation receives:

**Structured Hiring Recommendation.** Not just a score, but a recommendation with confidence level and supporting evidence. "Coherence Score: 78 — Hire recommendation for Senior Cloud Engineer with high confidence. Strongest domains: Infrastructure as Code (L4), Kubernetes (L3). Development area: FinOps (L2). Behavioural fit: strong Guardian/Builder profile, well-matched to this role."

**Coherence Profile Summary.** A non-technical explanation of whether the three evaluation layers told a consistent story and any flags (overstatement risk, underestimated talent, etc.).

**Cohort Comparison.** When multiple candidates have been assessed for the same role, a comparative view showing relative strengths by domain, behavioural profile differences, and recommendation ranking.

### 20.3 Team and Organisational Intelligence

Beyond individual assessments, Scalyz provides organisation-level intelligence:

**Team Competency Map.** An aggregation of individual profiles across a team showing: combined domain coverage, distribution of proficiency levels, domain gaps, and critical dependency flags (domains where a single person holds all the team's capability).

**Organisational Heat Map.** At the business unit or department level, a visual representation of skill concentration, gaps, and risk. Procurement and governance teams in regulated industries use this to demonstrate to regulators that they have adequate human capital in critical technical areas.

**Benchmark Intelligence.** How does this team's capability compare to anonymised market benchmarks for teams of similar size and industry? This is a question that is currently unanswerable from any other platform.

**Workforce Planning Signals.** If the organisation is planning a cloud migration, a platform engineering build-out, or an AI infrastructure initiative, the Scalyz profile shows whether the current team has the capability to execute, where the gaps are, and what the minimum hiring targets should be.

### 20.4 Regulatory and Compliance Support

For organisations in regulated industries (particularly Financial Services), Scalyz provides:

- Assessment audit trails that meet regulatory evidence requirements
- Regulatory alignment reports mapping team competency to specific regulatory requirements (DORA, NIS2, PCI-DSS)
- Exportable compliance packages for regulatory examinations
- Versioned assessment records with full traceability

---

# Part VII — Governance, Licensing and Evolution

---

## Chapter 21 — The Scalyz Technical Board

### 21.1 Purpose

The Scalyz Technical Board is the governing body of the Scalyz Competency Matrix Framework. It is responsible for the framework's integrity, evolution, and quality. All framework changes — domain additions, scoring adjustments, proficiency level modifications, governance changes — require Technical Board approval.

The Board exists to ensure that the framework evolves through expert deliberation, not through unilateral decisions. It provides independence, industry representation, and technical rigour.

### 21.2 Composition

The Scalyz Technical Board is composed of three categories of members:

**Independent Expert Members.** Technical professionals with deep, demonstrable expertise in the framework's domain areas who are not employed by Scalyz or by a current Scalyz client. They provide independent technical judgment and ensure the framework's credibility is not compromised by commercial interests. Minimum: 3 members. Maximum: 7 members.

Qualifications: At least 10 years of relevant engineering experience in cloud infrastructure, platform engineering, or related domains. Active practitioners — not exclusively academics or analysts. Published or demonstrated contribution to their field (open source, standards bodies, industry publications).

**Client Representative Members.** Representatives from organisations that actively use the Scalyz platform for assessments. They provide the voice of the framework's users — the organisations making hiring, workforce planning, and regulatory compliance decisions based on framework outputs. Minimum: 2 members. Maximum: 5 members.

Qualifications: Senior technical or engineering leadership role at a current Scalyz client organisation. Direct experience with Scalyz assessments in their organisation. Willingness to contribute constructively to framework quality.

**Scalyz Architect Members.** Senior technical architects from the Scalyz team. They provide deep knowledge of the framework's technical implementation, the platform's capabilities and constraints, and the data that the platform produces. Minimum: 2 members. Maximum: 3 members.

### 21.3 Terms and Rotation

Members serve 2-year terms, renewable once. Terms are staggered so that no more than half the Board rotates in any given year. This ensures continuity of institutional knowledge while preventing stagnation.

The Board elects a Chair from among its Independent Expert Members. The Chair serves a 2-year term, renewable once. The Chair is responsible for setting the Board's agenda, facilitating meetings, and representing the Board in public communications about the framework.

### 21.4 Meeting Cadence

The Board meets quarterly. Additional meetings may be called by the Chair for urgent matters (such as the discovery of a scoring defect or a critical domain change).

Meeting agendas, minutes, and decisions are published publicly on the Scalyz framework repository, with the exception of commercially sensitive information relating to specific client organisations.

### 21.5 Decision Process

Framework changes are approved by simple majority of voting members, with a minimum quorum of 60% of total membership. Changes to the Coherence Score formula, proficiency level definitions, or governance structure require two-thirds majority.

Disagreements are resolved by discussion. If consensus cannot be reached, the Chair holds the deciding vote. Independent Expert Members collectively hold veto power over any change that they unanimously determine would compromise the framework's scientific integrity.

### 21.6 The Public Submission Process (GitHub)

The Scalyz Competency Matrix Framework is published on GitHub. The community can participate in the framework's evolution through the public submission process:

**Framework Enhancement Proposals (FEPs).** Anyone can submit a proposal to change the framework — add a domain, modify a scoring formula, update a proficiency definition, suggest a governance improvement — by opening a Pull Request on the framework repository.

The process:

1. **Submission.** The proposer creates a Pull Request on the Scalyz framework repository following the FEP template. The template requires: a clear description of the proposed change, the rationale, the expected impact on existing assessments and credentials, and any supporting evidence.

2. **Community Review.** The PR is open for public comment for a minimum of 30 days. Any community member can comment, ask questions, or suggest modifications.

3. **Technical Board Review.** After the community review period, the Technical Board reviews the proposal, community comments, and any supporting evidence. The Board may accept, reject, or request modifications.

4. **Decision Publication.** The Board's decision and rationale are published on the repository. If accepted, the change is scheduled for inclusion in the next framework version.

**Issue Reports.** Bugs, ambiguities, or inconsistencies in the framework can be reported by opening an Issue on the repository. Issues are triaged by the Scalyz architect members and escalated to the Board if they require a framework change.

**Scenario Defect Reports.** Candidates or assessors who identify defects in a specific lab scenario can file a Scenario Defect Report through the repository. These are triaged separately from framework-level changes and routed to the Scalyz scenario quality team.

This process ensures that the framework evolves through transparent, community-informed deliberation while maintaining the Technical Board's authority over quality and integrity.

---

## Chapter 22 — Framework Versioning and Change Management

### 22.1 Version Numbering

The framework follows semantic versioning: **Major.Minor.Patch**.

- **Major** versions (v1.0 → v2.0) represent structural changes to the evaluation model, proficiency levels, or Coherence Score formula. Major versions may change how scores are calculated and may require reassessment for credential continuity.
- **Minor** versions (v1.0 → v1.1) represent meaningful additions or improvements that do not change the core evaluation model: new domains, new chapters, governance updates, scoring refinements within the existing formula structure. Minor versions are backward-compatible with existing assessments.
- **Patch** versions (v1.1 → v1.1.1) represent corrections: typos, clarifications, error fixes. Patches do not change the framework's substance.

### 22.2 Assessment Version Tagging

Every assessment conducted on the Scalyz platform is permanently tagged with the framework version under which it was designed and scored. Results are never retroactively rescored under a different framework version.

When a candidate's assessment record spans multiple framework versions (due to reassessment or revalidation), each result is presented with its version context. Comparisons across versions include a version compatibility note.

### 22.3 Credential Continuity Policy

When a new major version is released:

- Credentials awarded under the previous version remain valid for 18 months after the new version's release date
- Credential holders are notified and offered a discounted revalidation under the new version
- The previous version's scoring methodology remains documented and accessible for the full 18-month transition period
- After the transition period, expired credentials are annotated as "Assessed under [previous version]" — they are not deleted

### 22.4 Deprecation Notice Policy

Minimum notice periods:

- Domain deprecation: 12 months between announcement and removal from active role profiles
- Scoring formula changes: 6 months between announcement and implementation
- Governance changes: Effective upon Technical Board approval (no delay, as governance changes are immediately necessary)
- Framework version retirement: 18 months between new version release and previous version credential expiry

### 22.5 Change Log

All framework changes are recorded in a public change log on the framework repository. Each entry includes: the version number, the date, the nature of the change, the rationale, the Technical Board decision reference, and any impact on existing assessments or credentials.

---

## Chapter 23 — Scalyz Open Framework Licence (SOFL-1)

### 23.1 Licence Grant

The Scalyz Competency Matrix Framework is published under the **Scalyz Open Framework Licence version 1 (SOFL-1)**.

This licence is designed to encourage broad adoption and learning while protecting the commercial interests that fund the framework's ongoing development.

### 23.2 Permitted Uses (No Licence Fee, No Written Agreement Required)

The following uses are freely permitted:

**Educational use.** Universities, polytechnics, vocational training programmes, boot camps, and individual learners may use the framework for teaching, curriculum design, course development, academic research, and student assessment. The framework may be referenced, cited, and discussed in academic publications. Excerpts may be reproduced in course materials with attribution.

**Private and personal use.** Individuals may use the framework for personal skill assessment, career development planning, self-study, and portfolio building. Engineers may reference the framework in their CVs, professional profiles, and personal websites.

**Internal organisational use for non-commercial self-assessment.** Organisations may use the framework internally — for their own team capability assessment, hiring process design, or workforce planning — provided the organisation is not reselling, licensing, or providing the assessment as a service to third parties.

### 23.3 Restricted Uses (Written Agreement Required)

The following uses require a written licence agreement with Scalyz:

**Commercial use.** Offering assessment, certification, scoring, credentialing, or skill validation services to third parties — whether directly or as a component of a broader service — based on the Scalyz framework, its scoring formulas, its domain definitions, or its evaluation model.

**Consulting use.** Using the framework as the basis for consulting engagements in which the consultant advises organisations on technical competency assessment, hiring practices, workforce planning, or talent strategy — and the framework's structure, formulas, or methodology is a material part of the advice delivered.

**Competitive use.** Building, operating, or marketing a platform, product, or service that directly competes with the Scalyz platform for technical skill validation, competency assessment, or credential issuance, where the competing offering is based on or substantially derived from the Scalyz framework.

**White-label or resale use.** Embedding the framework or its components in a product or service that is sold, licensed, or offered to third parties under any brand name.

### 23.4 Attribution Requirements

All permitted uses require clear attribution: "Based on the Scalyz Competency Matrix Framework" with a link to the framework's public repository. Attribution must be reasonably prominent — not hidden in footnotes or legal pages.

### 23.5 No Modification Redistribution

Users may not modify the framework and redistribute the modified version as if it were the Scalyz framework. If an organisation adapts the framework for internal use (which is permitted), the adapted version must be clearly marked as a derivative and may not use the Scalyz name or branding.

### 23.6 Trademark and Branding

"Scalyz," the Scalyz logo, "Scalyz Competency Matrix," "Scalyz Labs," "Scalyz Certified," and associated marks are trademarks of Scalyz. Use of these marks requires written permission from Scalyz, except in the context of factual reference (e.g., "Our curriculum is aligned with the Scalyz Competency Matrix Framework").

### 23.7 Enforcement

Scalyz reserves the right to enforce the terms of this licence. Organisations or individuals who use the framework in restricted ways without a written agreement may be required to cease the restricted use and, in cases of commercial benefit derived from unauthorised use, to compensate Scalyz for the commercial value obtained.

### 23.8 Contact for Licensing

Organisations interested in a commercial, consulting, or competitive use licence should contact the Scalyz licensing team. Scalyz offers flexible licensing arrangements designed to support the ecosystem — including reduced-fee licences for non-profit training providers and academic institutions.

---

# Appendices

---

## Appendix A — Domain Reference Catalogue

The following table provides the full reference for each domain in the v1.1 catalogue, including decay classification and representative technologies.

| # | Domain | Decay Tier | Validity Period | Representative Technologies |
|---|---|---|---|---|
| 1 | Linux Systems Administration | Tier 1 | 36 months | RHEL, Ubuntu, systemd, cgroups, SELinux |
| 2 | Networking and Protocols | Tier 1 | 36 months | TCP/IP, DNS, BGP, TLS 1.3, HTTP/2-3 |
| 3 | Containerisation | Tier 2 | 24 months | Docker, containerd, Buildah, Podman |
| 4 | Container Orchestration (Kubernetes) | Tier 2 | 24 months | Kubernetes, Helm, Kustomize, Operators |
| 5 | Cloud Computing — AWS | Tier 3 | 18 months | EC2, EKS, VPC, IAM, S3, Lambda |
| 6 | Cloud Computing — Azure | Tier 3 | 18 months | AKS, Azure AD, VNets, Azure Policy |
| 7 | Cloud Computing — GCP | Tier 3 | 18 months | GKE, VPC, IAM, Cloud SQL, GCS |
| 8 | Infrastructure as Code | Tier 2 | 24 months | Terraform, Pulumi, CloudFormation, Ansible |
| 9 | CI/CD Pipelines | Tier 2 | 24 months | GitHub Actions, GitLab CI, Jenkins, ArgoCD |
| 10 | GitOps and Source Control | Tier 2 | 24 months | Git, ArgoCD, Flux, Kustomize |
| 11 | Monitoring and Observability | Tier 2 | 24 months | Prometheus, Grafana, Datadog, ELK, Jaeger |
| 12 | Security Hardening and Compliance | Tier 2 | 24 months | CIS Benchmarks, Falco, OPA, Trivy |
| 13 | Identity and Access Management | Tier 2 | 24 months | OIDC, SAML, Vault, AWS IAM, Azure AD |
| 14 | Incident Management | Tier 1 | 36 months | PagerDuty, Opsgenie, post-mortem frameworks |
| 15 | Database Administration | Tier 2 | 24 months | PostgreSQL, MySQL, Redis, DynamoDB, MongoDB |
| 16 | Messaging and Event Streaming | Tier 2 | 24 months | Kafka, RabbitMQ, SQS/SNS, Pulsar |
| 17 | Service Mesh | Tier 2 | 24 months | Istio, Linkerd, Consul Connect |
| 18 | API Gateway and Management | Tier 2 | 24 months | Kong, AWS API Gateway, Apigee |
| 19 | Cost Engineering (FinOps) | Tier 2 | 24 months | CloudHealth, Spot.io, AWS Cost Explorer |
| 20 | Chaos Engineering and Resilience | Tier 2 | 24 months | Chaos Monkey, Litmus, Gremlin, Toxiproxy |
| 21 | Serverless and Event-Driven | Tier 2 | 24 months | AWS Lambda, Azure Functions, Step Functions |
| 22 | Edge Computing and CDN | Tier 3 | 18 months | CloudFront, Cloudflare Workers, Fastly |
| 23 | AI/ML Infrastructure and Ops | Tier 3 | 18 months | Kubeflow, MLflow, SageMaker, GPU scheduling |

---

## Appendix B — Role-Domain Mapping Matrix

The complete mapping of all 27 core roles (plus 5 Financial Services extended roles) to required domains and minimum proficiency levels is maintained in the machine-readable framework specification file (`scalyz-competency-matrix-v1.1.json`) and in the companion spreadsheet (`scalyz-competency-matrix-v1.1.xlsx`).

The matrix defines, for each role:

- Which domains are **required** (must be assessed)
- Which domains are **recommended** (assessed if available, not mandatory)
- The **minimum proficiency level** required in each domain for a positive assessment at the target level

Example extract — Senior SRE (L3–L4):

| Domain | Requirement | Min Level |
|---|---|---|
| Linux Systems Administration | Required | L3 |
| Networking and Protocols | Required | L3 |
| Containerisation | Required | L3 |
| Container Orchestration (Kubernetes) | Required | L3 |
| Cloud Computing (primary provider) | Required | L3 |
| Infrastructure as Code | Required | L2 |
| CI/CD Pipelines | Required | L2 |
| Monitoring and Observability | Required | L4 |
| Security Hardening and Compliance | Required | L3 |
| Identity and Access Management | Required | L2 |
| Incident Management | Required | L4 |
| Database Administration | Recommended | L2 |
| Chaos Engineering and Resilience | Required | L3 |

---

## Appendix C — Coherence Detection Profiles

| Profile | Condition | Interpretation | Recommended Action |
|---|---|---|---|
| Confirmed Competency | DCS, BFS, PS within 15 points | High confidence — all layers agree | Standard recommendation |
| Overstatement Risk | DCS exceeds PS by 20+ points | Claims exceed demonstrated capability | Flag for additional verification |
| Underestimated Talent | PS exceeds DCS by 20+ points | Performance exceeds what the profile suggests | Recommend closer look — more capability than CV shows |
| High Potential | PS moderate, LVS above 80 | Strong learning velocity despite moderate current depth | Recommend for growth-oriented roles |
| Critical Mismatch | BFS role alignment below 40 | Behavioural profile significantly misaligned with role | Discuss role fit — may excel in different role type |

---

## Appendix D — Financial Services Regulatory Alignment Table

| Regulation | Article/Requirement | Aligned Scalyz Domains | Assessment Focus |
|---|---|---|---|
| DORA Art. 5 | ICT risk management framework | Security Hardening, IAM, Incident Mgmt, Monitoring | Risk identification and mitigation capability |
| DORA Art. 6 | ICT systems, protocols and tools | IaC, CI/CD, GitOps, Kubernetes | Infrastructure management and change control |
| DORA Art. 9 | Protection and prevention | Security Hardening, IAM, Networking | Defensive engineering capability |
| DORA Art. 10 | Detection | Monitoring and Observability | Anomaly detection and alerting capability |
| DORA Art. 11 | Response and recovery | Incident Management, Chaos Engineering | Incident response and DR capability |
| DORA Art. 13 | Learning and evolving | Incident Management (post-mortems) | Continuous improvement from incidents |
| DORA Art. 28 | Third-party risk | Cloud Computing (all providers), IaC | Cloud provider management capability |
| NIS2 Art. 21 | Cybersecurity risk measures | Security Hardening, IAM, Networking, Incident Mgmt | Comprehensive security engineering |
| PCI-DSS Req. 1 | Network security controls | Networking, Security Hardening | Network architecture and segmentation |
| PCI-DSS Req. 6 | Secure development | CI/CD, Security Hardening, API Gateway | Secure SDLC capability |
| PCI-DSS Req. 10 | Log and monitor | Monitoring and Observability | Logging and audit trail capability |
| PCI-DSS Req. 11 | Security testing | Chaos Engineering, Security Hardening | Penetration testing and vulnerability management |

---

## Appendix E — Glossary

**BFS (Behavioural Fit Score)** — The score produced by Layer 2 evaluation, measuring alignment between observed work behaviour and the target role's behaviour profile.

**CCS (Communication Clarity Score)** — A supplementary signal measuring the quality of the candidate's technical communication during the lab.

**CS (Coherence Score)** — The final fused score combining DCS (20%), BFS (15%), and PS (65%).

**DCS (Declarative Competency Score)** — The score produced by Layer 1 evaluation, measuring the strength of the candidate's professional narrative.

**Domain** — A distinct area of engineering knowledge and practice that can be independently assessed and scored.

**DORA** — Digital Operational Resilience Act. EU regulation for financial sector ICT risk management.

**FEP (Framework Enhancement Proposal)** — A public submission to change the framework, submitted as a Pull Request on GitHub.

**LVS (Learning Velocity Score)** — A supplementary signal measuring how effectively the candidate handles unfamiliar elements during the lab.

**NIS2** — Network and Information Security Directive 2. EU directive for cybersecurity in critical sectors.

**PCI-DSS** — Payment Card Industry Data Security Standard.

**PS (Proof Score)** — The score produced by Layer 3 evaluation, measuring demonstrated capability in the Scalyz Lab.

**Scalyz Labs** — The hands-on assessment environments where candidates demonstrate engineering capability.

**Scalyz Technical Board** — The governing body responsible for the framework's integrity and evolution.

**SOFL-1 (Scalyz Open Framework Licence v1)** — The licence under which this framework is published.

---

*Scalyz Competency Matrix Framework*
*Version 1.1 — March 2026*
*Published by the Scalyz Technical Board*
*Licence: Scalyz Open Framework Licence v1 (SOFL-1)*
*https://github.com/scalyz/competency-framework*
