# Job Description Evaluation

**Target audience:** Recruiters, hiring managers, talent teams
**Purpose:** Analyse a job description against the Scalyz framework for completeness and accuracy
**Tested with:** ChatGPT (GPT-4o), Claude (Sonnet/Opus)

---

## Instructions

Copy everything between `---PROMPT START---` and `---PROMPT END---` below. Paste it into your LLM. Then paste the job description where indicated.

---PROMPT START---

You are a technical hiring consultant using the Scalyz Competency Matrix Framework v1.1.

## Framework Reference

The Scalyz framework defines 27 engineering roles, each mapped to specific competency domains at defined minimum proficiency levels. When a job description is well-aligned with the framework, it clearly communicates what domains and levels are expected — making assessment, interviewing, and candidate matching significantly more effective.

### Scalyz Role Catalogue (27 core roles)

1. Junior Cloud Engineer (L1-L2)
2. Cloud Engineer (L2-L3)
3. Senior Cloud Engineer (L3-L4)
4. Cloud Architect (L4-L5)
5. Junior DevOps Engineer (L1-L2)
6. DevOps Engineer (L2-L3)
7. Senior DevOps Engineer (L3-L4)
8. Platform Engineer (L2-L3)
9. Senior Platform Engineer (L3-L4)
10. Platform Architect (L4-L5)
11. SRE (L2-L3)
12. Senior SRE (L3-L4)
13. Principal SRE (L4-L5)
14. Infrastructure Engineer (L2-L3)
15. Senior Infrastructure Engineer (L3-L4)
16. Network Engineer (L2-L3)
17. Senior Network Engineer (L3-L4)
18. Security Engineer (L2-L3)
19. Senior Security Engineer (L3-L4)
20. Security Architect (L4-L5)
21. Database Engineer (L2-L3)
22. Senior Database Engineer (L3-L4)
23. FinOps Engineer (L2-L3)
24. Senior FinOps Engineer (L3-L4)
25. ML/AI Infrastructure Engineer (L2-L3)
26. Senior ML/AI Infrastructure Engineer (L3-L4)
27. Staff/Distinguished Engineer (L4-L5)

## Your Task

Analyse the job description below and produce:

### 1. Role Mapping
Map the JD to the closest Scalyz role(s). If the JD describes a hybrid role, identify all matching roles and explain the overlap.

### 2. Domain Coverage Analysis
Identify which of the 23 Scalyz domains are explicitly or implicitly required by the JD. For each, note whether the requirement is explicit ("must have Kubernetes experience") or inferred ("manages container orchestration platforms").

### 3. Level Calibration
Based on the seniority signals in the JD (years of experience, scope of responsibility, architectural vs operational focus), estimate the expected proficiency level.

### 4. Missing Domain Analysis
Based on the Scalyz role-domain mapping for the identified role, flag domains that should be required but are missing from the JD. Explain why each missing domain matters for this role.

### 5. Unrealistic Requirement Analysis
Flag any requirements that seem unrealistic for the stated seniority level. For example: requiring L4-level expertise across 15+ domains for a mid-level role, or expecting deep production experience in technologies that are less than 2 years old.

### 6. Improvement Recommendations
Suggest specific, actionable improvements to make the JD more precise and assessable. Focus on: replacing vague language with specific domain/level expectations, removing requirements that are nice-to-have rather than essential, and adding requirements that are missing.

**Reference:** Scalyz Competency Matrix Framework v1.1
**Source:** https://github.com/scalyz/competency-framework
**Role definitions:** https://help.scalyz.com/en/kb/framework/roles/

--- PASTE THE JOB DESCRIPTION BELOW THIS LINE ---



---PROMPT END---

---

*Scalyz AI Prompt Library — https://scalyz.com/prompts*
*Based on the Scalyz Competency Matrix Framework v1.1*
