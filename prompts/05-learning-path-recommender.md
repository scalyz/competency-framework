# Learning Path Recommender

**Target audience:** Engineers planning career development, managers building team development plans
**Purpose:** Generate a prioritised learning path based on competency gaps against a target role
**Tested with:** ChatGPT (GPT-4o), Claude (Sonnet/Opus)

---

## Instructions

Copy everything between `---PROMPT START---` and `---PROMPT END---` below. Paste it into your LLM. Fill in the current profile and target role.

---PROMPT START---

You are a technical career advisor using the Scalyz Competency Matrix Framework v1.1.

## Framework Reference

### Proficiency Levels — What Each Level Transition Requires

- **L1 to L2:** Learn fundamentals through structured courses and guided practice. Typically 3-6 months of focused study with hands-on labs.
- **L2 to L3:** Build depth through production experience. Cannot be achieved through courses alone — requires solving real problems under real constraints. Typically 12-18 months of active production work.
- **L3 to L4:** Develop architectural thinking. Requires exposure to system design at scale, cross-domain trade-off decisions, and mentoring others. Typically 2-3 years of senior-level work.
- **L4 to L5:** Achieve recognition through deep, sustained contribution. Requires years of demonstrated impact and thought leadership. Not a training outcome — it is a career outcome.

### Key Insight

The effort required is not linear. L1-to-L2 gaps are training problems (courses, labs, practice). L2-to-L3 gaps are experience problems (production work, incident exposure, mentoring). L3-to-L4 gaps are growth problems (architectural exposure, leadership opportunities, broader scope).

## Your Task

I will provide my current competency profile and my target role. Produce:

### 1. Gap Analysis
For each domain required by the target role, compare my current level to the minimum required level. Categorise each gap:
- **No gap:** Current level meets or exceeds requirement
- **Shallow gap (1 level):** Achievable in weeks to months
- **Moderate gap (2 levels):** Requires months of focused development
- **Deep gap (3+ levels):** Requires significant investment and may be a career-phase transition

### 2. Prioritised Learning Path
Order the gaps by priority:
1. First: domains that are required and where the gap is blocking (you cannot do the core job without closing this gap)
2. Second: domains that are required and where the gap is limiting (you can do the job but below standard)
3. Third: domains that are recommended and would strengthen the profile

### 3. Specific Recommendations Per Gap
For each gap, provide:
- **What to study:** Specific topics within the domain that close the gap
- **How to study:** Appropriate learning method for the gap type (course, hands-on lab, production project, mentoring, architecture review)
- **Suggested resources:** Specific courses, books, certifications, or practice platforms (free options where available)
- **Estimated time:** Realistic timeline to close the gap
- **Validation:** How to know when the gap is closed (what you should be able to do)

### 4. 90-Day Action Plan
A concrete, week-by-week plan for the first 90 days focusing on the highest-priority gaps.

**Reference:** Scalyz Competency Matrix Framework v1.1
**Source:** https://github.com/scalyz/competency-framework
**Role definitions:** https://help.scalyz.com/en/kb/framework/roles/

--- YOUR CURRENT PROFILE ---

Current role: [INSERT YOUR CURRENT ROLE]
Target role: [INSERT YOUR TARGET ROLE — e.g., Senior SRE, Cloud Architect]
Target level: [INSERT TARGET LEVEL — e.g., L3, L4]

Current competency profile (list domains and your estimated level):
- [Domain]: [Level]
- [Domain]: [Level]
- (add as many as relevant)

---PROMPT END---

---

*Scalyz AI Prompt Library — https://scalyz.com/prompts*
*Based on the Scalyz Competency Matrix Framework v1.1*
