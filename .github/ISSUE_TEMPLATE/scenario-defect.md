---
name: Assessment Scenario Defect Report
about: Report a defect in an assessment scenario
title: 'Scenario Defect: [Scenario ID] - [Brief Description]'
labels: scenario-defect, assessment-quality
---

# Assessment Scenario Defect Report

**Before submitting:** Please read the [Scenario Defect Template and Guidelines](../../templates/scenario-defect-template.md) and [Contributing Guidelines](../../CONTRIBUTING.md).

---

## Defect Information

- **Scenario ID:** [e.g., SCENARIO-CF-DEV-002-v1.0]
- **Scenario Name:** [Name of the assessment scenario]
- **Domain:** [Which competency domain this scenario assesses]
- **Date Encountered:** [YYYY-MM-DD]
- **Reporter Name:** [Your name]
- **Reporter Role:** [ ] Candidate  [ ] Assessor  [ ] Assessment Provider  [ ] Other

---

## Defect Type

Please select the defect type that best describes the issue:

- [ ] **Setup Error** - Assessment infrastructure doesn't function (lab environment, tools, dependencies)
- [ ] **Unsolvable Bug** - Scenario has no viable solution path given the requirements
- [ ] **Ambiguous Instructions** - Instructions don't clearly communicate what is expected
- [ ] **Incorrect Expected Outcome** - Rubric/expected outcome doesn't match scenario design

---

## Description

Describe the defect clearly:

- What is the problem?
- When did you encounter this?
- How did you discover it?
- Can you reproduce it?
- What is the scope of impact?

---

## Expected vs Actual

**Expected Behavior:**
What should happen or what a competent professional should be able to achieve:

**Actual Behavior:**
What actually happened instead:

---

## Impact on Assessment

Explain how this defect affects candidate assessment:

- Does it prevent completing the scenario?
- Does it affect assessment validity?
- Could it cause incorrect assessment outcomes?
- How many candidates might be affected?

**Severity:** [ ] Critical  [ ] High  [ ] Medium  [ ] Low

---

## Reproduction Steps

If reproducible, provide clear steps to reproduce:

1. [First step]
2. [Second step]
3. [Continue with clear steps]

**Expected Result:** [What should happen]
**Actual Result:** [What actually happens]

---

## Supporting Evidence

Please provide any supporting evidence:

- [ ] Screenshots
- [ ] Console output or error messages
- [ ] Log files
- [ ] Code samples
- [ ] Other documentation

*Paste evidence below (remove sensitive information like passwords or API keys):*

```
[Paste relevant logs, error messages, or code here]
```

---

## Context Information

- **Your Background:** [If candidate: your experience level with this domain]
- **Assessment Provider:** [Which provider administered this assessment?]
- **Environment:** [ ] Production Assessment  [ ] Practice/Pilot Assessment
- **Previous Attempts:** Have others reported issues with this scenario?

---

## Suggested Fix (Optional)

If you have a suggested fix or investigation direction:

- **Root Cause Hypothesis:** What do you think is causing this?
- **Suggested Investigation:** What should the assessment team investigate?
- **Potential Fix:** Do you have a suggested fix?

---

## Desired Resolution

What should happen to resolve this defect?

- **Immediate Action Needed:** [Disable scenario? Provide workaround?]
- **Fix Timeline:** [ ] Critical (24 hours)  [ ] High (1 week)  [ ] Medium (2 weeks)  [ ] Low (next update)
- **Validation:** How will we know when this is fixed?

---

## Confidentiality

- [ ] This is a public defect report; my name can be shared
- [ ] Please keep my name confidential; report as "Anonymous"

---

## Submission Checklist

Please confirm:

- [ ] Scenario ID is clearly identified
- [ ] Defect type is correctly classified
- [ ] Description is clear and specific
- [ ] Expected vs Actual behavior is clearly contrasted
- [ ] Impact on assessment is explained
- [ ] Reproduction steps are detailed (if reproducible)
- [ ] Supporting evidence is included
- [ ] Context information is provided
- [ ] Contact information is accurate
- [ ] No sensitive information (passwords, API keys) included

---

## Resolution Timeline

After submission, the Assessment Team will:

1. Acknowledge your report within 1 business day
2. Triage and assign severity level
3. Investigate and communicate updates
4. Fix and validate the correction
5. Notify you when resolved

For critical defects, you'll receive updates every 24 hours until resolution.

---

**Questions?** See [CONTRIBUTING.md](../../CONTRIBUTING.md) or comment on this issue for guidance.
