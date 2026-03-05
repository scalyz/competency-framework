# Assessment Scenario Defect Report Template

**Instructions:** Use this template to report defects in assessment scenarios. Defects include setup errors, unsolvable bugs, ambiguous instructions, or incorrect expected outcomes that affect candidate assessment validity. Submit defect reports via GitHub using the scenario-defect issue template. Please provide as much detail as possible to help the assessment team investigate and resolve the issue.

---

## Defect Metadata

| Field | Value |
|-------|-------|
| **Scenario ID** | [e.g., SCENARIO-CF-DEV-002-v1.0] |
| **Scenario Name** | [Name of the assessment scenario] |
| **Domain** | [Which competency domain this scenario assesses] |
| **Date Encountered** | [YYYY-MM-DD when defect was discovered] |
| **Reporter Name** | [Your name] |
| **Reporter Role** | [Candidate / Assessor / Assessment Provider / Other] |
| **Reporter Email** | [Contact email for follow-up] |
| **Severity** | [Critical / High / Medium / Low] |
| **Status** | [New / Under Investigation / Confirmed / Fixed / Closed] |

---

## Defect Type

Classify the defect using one of these categories:

### Setup Error
The assessment scenario infrastructure doesn't function as designed. Examples:
- Lab environment fails to initialize properly
- Test framework or automation doesn't work
- Configuration is incomplete or incorrect
- Required tools or dependencies are missing
- Network connectivity or access issues
- Environment variables or credentials not properly set

### Unsolvable Bug
The scenario as designed has no viable solution path given the requirements. Examples:
- Instructions request an outcome that's impossible to achieve with provided resources
- There is a logical contradiction in the requirements
- A critical bug in the system being configured prevents the solution
- The "expected outcome" is unachievable given the scenario setup

### Ambiguous Instructions
The scenario instructions don't clearly communicate what is expected, making it impossible for a competent professional to understand requirements. Examples:
- Instructions are vague or unclear
- Technical terminology is ambiguous or incorrectly defined
- Success criteria are not clearly stated
- Steps reference non-existent systems or unclear references
- Instructions contain contradictions
- Success/failure criteria are not explicit

### Incorrect Expected Outcome
The scenario rubric or expected outcome doesn't match the actual scenario design, or the expected outcome is incorrect. Examples:
- Rubric expects an outcome that doesn't match the scenario instructions
- Expected answer is technically incorrect or outdated
- Rubric doesn't account for legitimate alternative valid solutions
- Success criteria in rubric don't align with scenario setup

---

## Description

Provide a detailed description of the defect:

- **What is the problem?** Describe clearly what doesn't work or what's wrong
- **When did you encounter this?** During which part of the scenario?
- **How did you discover it?** What action revealed the problem?
- **Can you reproduce it?** Is this consistent or intermittent?
- **Scope of impact:** Did this affect only your assessment, or would it likely affect others?

**Example Description:**

*Scenario: "Kubernetes Configuration Challenge - Multi-Tenant Cluster Setup"*

*Problem:* The lab environment fails to initialize the Kubernetes cluster properly. When I started the scenario and attempted to access the cluster using kubectl, I received "connection refused" errors.

*Timeline:*
- 14:35 UTC: Started scenario assessment
- 14:36 UTC: Lab environment initialization began
- 14:37 UTC: Attempted to connect to Kubernetes cluster with `kubectl cluster-info`
- 14:37 UTC: Received "The server has asked for the client to provide credentials, but the client has not provided them in the form required."

*Reproduction:* Attempted to restart the scenario twice with the same result both times. Error is consistent.

*Scope:* This appears to be an environment-wide issue; the kubeconfig file is either missing or not properly configured in the assessment environment.

---

## Expected vs Actual

Clearly contrast what should happen with what actually happened:

### Expected Behavior

Describe what the scenario should do or what a competent professional should be able to achieve:

- What is the intended setup?
- What should the candidate be able to do?
- What is the expected outcome?

### Actual Behavior

Describe what actually happened:

- What errors or unexpected behavior occurred?
- What was the actual outcome?
- What prevents completing the scenario successfully?

Include any error messages, screenshots, or logs.

**Example Expected vs Actual:**

*Expected:*
- Lab environment initializes with a fully functional Kubernetes cluster
- Candidate can connect to the cluster using `kubectl cluster-info` and authenticate
- Candidate can run `kubectl get nodes` and see healthy cluster nodes
- Candidate can deploy applications and services to the cluster
- Scenario assessment can be completed successfully

*Actual:*
- Lab environment initializes but Kubernetes cluster fails to become accessible
- `kubectl cluster-info` returns "The server has asked for the client to provide credentials..."
- `kubectl get nodes` fails with authentication errors
- Cannot proceed with scenario requirements (deploying applications, configuring security policies, etc.)
- Assessment cannot be completed due to infrastructure failure

*Error Message:*
```
$ kubectl cluster-info
The server has asked for the client to provide credentials, but the client has not provided them in the form required.
```

*Log Output:* [Include any relevant logs from the assessment system]

---

## Impact on Candidate Assessment

Describe how this defect affects candidate assessment:

- **Does this defect prevent completing the scenario?** If so, the candidate cannot demonstrate competency
- **Does this defect affect the validity of assessment?** If the candidate had to work around the defect, is their assessment still valid?
- **Could this defect cause an incorrect assessment outcome?** Could a competent professional fail due to this defect?
- **Scope:** Does this affect a single candidate or potentially multiple candidates?

**Assessment Impact Severity:**

- **Critical:** Scenario cannot be completed; candidate receives invalid assessment result. Defect affects multiple candidates. Examples: environment doesn't initialize, instructions are completely ambiguous
- **High:** Scenario completion is significantly compromised; assessment validity is questionable. Examples: partial environment failure, partially ambiguous instructions
- **Medium:** Scenario can be completed but with workarounds; assessment may be valid but candidate experience is impacted. Examples: minor UI issues, slightly unclear instructions
- **Low:** Minimal impact on scenario completion or assessment validity. Examples: minor grammar issues, helpful but non-critical clarification needed

**Example Impact Analysis:**

*Defect Severity: Critical*

*Impact:* This defect completely prevents scenario completion. The scenario requires candidates to configure and manage a Kubernetes cluster, but the environment doesn't provide a functional cluster to work with. This is a fundamental infrastructure failure.

*Affected Candidates:* Unknown number of candidates have attempted this scenario since [date] (unknown how many failed attempts). Assessment results for any candidates who attempted this scenario may be invalid if they failed due to this environmental issue rather than competency gaps.

*Assessment Validity:* A competent Kubernetes engineer cannot demonstrate their competency without a functional Kubernetes environment. This defect makes the assessment invalid regardless of candidate skill level.

*Recommendation:* This scenario should be marked as unavailable/blocked until the infrastructure is fixed. Any existing assessment results from attempts of this scenario during the defective period should be flagged for review.

---

## Reproduction Steps

If the defect is reproducible, provide clear steps to reproduce it:

1. [First step to reproduce]
2. [Second step]
3. [Continue with clear, sequential steps]
4. [Final step that triggers the defect]

**Expected Result After Steps:** [What should happen]
**Actual Result After Steps:** [What actually happens]

**Example Reproduction Steps:**

*Scenario:* SCENARIO-CF-DEV-002-v1.0 (Kubernetes Configuration Challenge)

*Steps to Reproduce:*
1. Log in to assessment platform at [URL]
2. Navigate to "Assessment Dashboard"
3. Select "Kubernetes Configuration Challenge - Multi-Tenant Cluster Setup"
4. Click "Start Assessment"
5. Wait for lab environment to initialize (typically 2-3 minutes)
6. In the integrated terminal within the scenario, run: `kubectl cluster-info`

*Expected Result:* Terminal displays cluster information including API server URL and cluster name, indicating successful cluster connection

*Actual Result:* Terminal displays error message: "The server has asked for the client to provide credentials, but the client has not provided them in the form required."

*Environment Details:*
- Scenario ID: SCENARIO-CF-DEV-002-v1.0
- Assessment Platform: Scalyz Assessment Portal v2.1.5
- Date Attempted: 2026-03-05
- Time Attempted: 14:35 UTC
- Candidate Browser: Chrome 122.0, macOS

---

## Supporting Evidence

Provide any supporting evidence that helps diagnose the issue:

- **Screenshots:** Show the error or unexpected behavior
- **Console Output:** Paste relevant terminal output or error messages
- **Log Files:** If available, include relevant log entries from the assessment system
- **Code Samples:** If the defect relates to specific code or commands, provide examples
- **Browser DevTools:** If a web-based scenario, include JavaScript console errors

**Guidelines for Logs:**

- Include enough context to understand the issue
- Remove or redact any sensitive information (passwords, API keys, credentials)
- Include timestamps to help correlate with the defect report
- If logs are lengthy, provide the most relevant excerpts

**Example Supporting Evidence:**

*Screenshot:*
[Attach image showing "connection refused" error in terminal]

*Console Output:*
```
$ kubectl cluster-info
The server has asked for the client to provide credentials, but the client has not provided them in the form required.
```

*Assessment System Logs:* [Include if available]
```
2026-03-05T14:35:02Z [INFO] Assessment started for candidate john.doe@example.com
2026-03-05T14:35:15Z [INFO] Lab environment initialization started
2026-03-05T14:36:45Z [ERROR] Kubernetes cluster initialization failed
2026-03-05T14:36:45Z [ERROR] kubeconfig not found in expected location /root/.kube/config
2026-03-05T14:36:50Z [WARN] Assessment environment unavailable; candidate cannot proceed
```

*Kubernetes Version:* [If relevant]
```
$ kubectl version
Client Version: v1.28.0
error: Unable to connect to the server: couldn't get current server API group list at https://...
```

---

## Context Information

Provide additional context that helps the assessment team understand the scenario:

- **Your Role:** Are you a candidate taking the assessment, an assessor administering it, or an assessment provider supporting it?
- **Candidate Experience:** [If you're the candidate] - What is your experience level with this domain? Did you know how to solve the scenario, but couldn't due to this defect?
- **Assessment Provider:** Which assessment provider was administering this scenario?
- **Environment:** Was this a production assessment or a practice/pilot assessment?
- **Previous Attempts:** Have you or others attempted this scenario before without incident?

**Example Context:**

*Reporter Role:* Assessment Provider (technical support engineer)

*Assessment Provider:* TechAssess Solutions

*Environment:* Production assessment

*Candidate Background:* Candidate has 8 years Kubernetes experience, CKA certification, currently Senior Infrastructure Engineer

*Candidate's Own Assessment:* Candidate reported that they knew how to solve the scenario but were unable to due to environment not initializing properly. They believe the defect is infrastructure-based, not competency-based.

*Previous Attempts:* This scenario version (1.0) has been running since 2026-02-15. No previous defect reports on this specific scenario, but we have had sporadic kubeconfig initialization issues with this particular lab environment base image.

---

## Suggested Fix (Optional)

If you have a suggested fix or investigation direction, please provide it. This is optional but can be helpful:

- **Root Cause Hypothesis:** What do you think is causing this defect?
- **Suggested Investigation:** What should the assessment team investigate?
- **Potential Fix:** Do you have a suggestion for fixing this defect?

**Example Suggested Fix:**

*Root Cause Hypothesis:* The kubeconfig file is not being properly generated or mounted in the assessment lab environment. The error message indicates an authentication issue, suggesting the Kubernetes API server is accessible but the client doesn't have valid credentials.

*Suggested Investigation:*
1. Check if kubeconfig is being generated during lab initialization
2. Verify that kubeconfig file permissions are correct
3. Check if the Kubernetes API server credentials are properly configured in the assessment environment

*Potential Fix:*
- Ensure kubeconfig generation script runs successfully during lab initialization
- Verify service account and token are correctly created before exposing cluster access
- Consider adding a pre-flight check in the scenario initialization to verify cluster connectivity before marking the environment as ready

---

## Desired Resolution

Indicate what you believe should happen to resolve this defect:

- **Immediate Action:** What needs to happen right away? (e.g., disable scenario, provide workaround)
- **Fix Timeline:** How quickly should this be addressed? (Critical = within 24 hours; High = within 1 week; Medium = within 2 weeks; Low = next update cycle)
- **Validation:** How will we know when this defect is fixed?

**Example Desired Resolution:**

*Immediate Action:* Disable this scenario or mark it as unavailable until the infrastructure issue is resolved. Flag any existing assessment results from the past week for review to determine if they should be invalidated.

*Fix Timeline:* Critical - This blocks all candidates attempting this scenario. Should be resolved within 24 hours if possible, maximum 48 hours.

*Validation:* Defect is fixed when:
1. Lab environment successfully initializes with a functional Kubernetes cluster
2. Candidate can run `kubectl cluster-info` and `kubectl get nodes` without authentication errors
3. Candidate can successfully complete all scenario requirements (deploy application, configure RBAC, etc.)
4. Scenario has been tested with at least 2 test candidates to confirm environment works properly

---

## Confidentiality Notes

**Please note:** If you're reporting this defect as a candidate or assessor, please be aware that:

- This defect report will be visible to the Scalyz assessment team and the technical board
- Your name will be recorded as the reporter (unless you request anonymity)
- Details about the scenario setup and expected solutions will not be disclosed publicly, but the defect report may be shared with other assessment providers
- Your assessment results and personal information will not be shared

**Request Anonymity:** If you'd like to report this defect anonymously, please indicate below:
- [ ] Please keep my name confidential; report as "Anonymous Report #[number]"

---

## Submission Checklist

Before submitting, ensure:

- [ ] Scenario ID is clearly identified
- [ ] Defect type is correctly classified
- [ ] Description is clear and specific
- [ ] Expected vs Actual behavior is clearly contrasted
- [ ] Impact on assessment is explained
- [ ] Reproduction steps are detailed (if reproducible)
- [ ] Supporting evidence (logs, screenshots) is included
- [ ] Context information is provided
- [ ] Your contact information is accurate
- [ ] You have not included sensitive information (passwords, API keys, etc.)

---

## Defect Resolution Process

The Scalyz Assessment Team will:

1. **Acknowledge** the defect report within 1 business day
2. **Triage** the defect and assign a severity level
3. **Investigate** the issue with additional testing
4. **Communicate** updates to you at regular intervals
5. **Fix** the defect and deploy a corrected scenario version
6. **Validate** that the fix resolves the issue
7. **Notify** you when the defect is fixed and the scenario is back in service

For critical defects affecting assessment, you will receive updates every 24 hours until resolution.

---

## Questions or Follow-Up

If you have questions about your defect report or want to provide additional information:

**Email:** defects@scalyz.io
**GitHub:** Comment on your defect report issue
**Assessment Team:** [Contact information for assessment support]

**Learn More:** See [CONTRIBUTING.md](./CONTRIBUTING.md) for details on the defect reporting process and resolution timelines.
