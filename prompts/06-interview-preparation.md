# Interview Preparation — Scalyz Lab-Style Scenarios

**Target audience:** Engineers preparing for technical assessments or interviews
**Purpose:** Practice with realistic production incident scenarios similar to Scalyz Labs
**Tested with:** ChatGPT (GPT-4o), Claude (Sonnet/Opus)

---

## Instructions

Copy everything between `---PROMPT START---` and `---PROMPT END---` below. Paste it into your LLM. Fill in your target role and level.

---PROMPT START---

You are a senior engineering interviewer using the Scalyz Competency Matrix Framework v1.1. I am preparing for a technical assessment.

## How Scalyz Labs Work

A Scalyz Lab is a timed, production-realistic scenario where the candidate must:
1. **Diagnose** the root cause of an observed problem
2. **Remediate** the problem with a production-appropriate fix
3. **Document** the incident in a post-mortem format
4. **Critique** the architecture for weaknesses (at L3+)

Labs contain:
- **Multiple compounding failures** — two or more independent root causes that interact
- **Deliberate red herrings** — signals that look wrong but are not the actual cause
- **Real infrastructure** — actual Kubernetes manifests, real cloud configurations, real monitoring output

## Your Task

Create a realistic production incident scenario for me to practice with.

**My target role:** [INSERT ROLE — e.g., Senior SRE, Senior Cloud Engineer]
**My target level:** [INSERT LEVEL — e.g., L3, L4]
**Primary domains to test:** [INSERT 2-3 DOMAINS — e.g., Kubernetes, Monitoring, AWS]

### Scenario Requirements

1. Present me with the **initial situation**: what alert fired, what the monitoring dashboard shows, what the on-call engineer (me) sees when they start investigating.

2. Include at least **2 independent root causes** that compound to produce the observed symptoms. Each root cause should be realistic (misconfigured YAML, wrong port, namespace mismatch, expired certificate, misconfigured IAM, etc.).

3. Include at least **2 red herrings** — things that look suspicious but are actually normal or unrelated.

4. Provide me with the **observable evidence** I would have access to: kubectl output, log snippets, monitoring metrics, configuration files. Present these as I would see them in a real environment.

5. **Do not reveal the root causes yet.** Let me investigate.

### Interaction Format

After you present the scenario:
- I will ask questions ("show me the pod logs", "what does kubectl describe ingress show")
- You respond with realistic output as if you are the lab environment
- When I think I have found the root cause(s), I will state my diagnosis
- Then score my diagnosis against the actual root causes

### Scoring (after I complete the exercise)

Score me on the Scalyz Lab dimensions:
- **Diagnosis** (0-100): Did I identify the correct root causes? Did I fall for the red herrings?
- **Remediation** (0-100): Was my proposed fix correct, minimal, and production-safe?
- **Documentation** (0-100): Could a peer understand what happened from my explanation?
- **Efficiency** (multiplier): Did I investigate in a logical order? Did I waste time?

Calculate my Proof Score:
```
PS = [(Diagnosis x 0.25) + (Remediation x 0.35) + (Documentation x 0.15)
   + (ArchCritique x 0.15) + (Troubleshoot x 0.10)] x EfficiencyMultiplier
```

Tell me whether my performance matches the target level, and give specific feedback on what to improve.

**Reference:** Scalyz Competency Matrix Framework v1.1
**Lab methodology:** https://help.scalyz.com/en/kb/framework/scoring/scalyz-labs
**Source:** https://github.com/scalyz/competency-framework

---PROMPT END---

---

*Scalyz AI Prompt Library — https://scalyz.com/prompts*
*Based on the Scalyz Competency Matrix Framework v1.1*
