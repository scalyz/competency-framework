# Contributing to the Scalyz Competency Matrix Framework

Thank you for your interest in contributing. The Scalyz Competency Matrix Framework evolves through transparent, community-informed deliberation governed by the Scalyz Technical Board.

---

## Ways to Contribute

### 1. Framework Enhancement Proposal (FEP)

A FEP is a formal proposal to change the framework — add a domain, modify a scoring formula, update a proficiency definition, suggest a governance improvement, or make any other substantive change.

**Process:**

1. **Fork this repository** and create a branch for your proposal.
2. **Create your FEP** using the template at [`templates/fep-template.md`](templates/fep-template.md). Place it in a new file under `proposals/FEP-XXXX-short-title.md` (use the next available number).
3. **Submit a Pull Request** against the `main` branch. Use the PR template provided.
4. **Community Review** — Your PR will be open for public comment for a minimum of 30 days. Engage constructively with feedback.
5. **Technical Board Review** — After the community review period, the Scalyz Technical Board reviews the proposal, community comments, and supporting evidence.
6. **Decision** — The Board will accept, reject, or request modifications. The decision and rationale are published in the PR.

**A good FEP includes:**

- A clear description of the proposed change
- The rationale — why this change improves the framework
- The expected impact on existing assessments, credentials, and scoring
- Supporting evidence (industry data, research, practical experience)
- Consideration of alternatives that were considered and rejected

### 2. Domain Nomination

Nominate a new technology domain for evaluation and potential inclusion in the framework.

**Process:**

1. Open an Issue using the **Domain Nomination** template.
2. Provide: domain name, definition, rationale for inclusion, evidence of market demand, and relationship to existing domains.
3. The Scalyz Technical Board will evaluate the nomination against the Domain Lifecycle Protocol (Chapter 18 of the framework).

### 3. Issue Reports

Report ambiguities, inconsistencies, errors, or gaps in the framework.

**Process:**

1. Open an Issue using the **Framework Issue** template.
2. Describe the problem, its location in the framework, and the impact.
3. If you have a suggested fix, include it — or submit a FEP for larger changes.

### 4. Scenario Defect Reports

If you have participated in a Scalyz Lab and identified a defect in a specific scenario (incorrect setup, unsolvable bug, ambiguous instructions), report it here.

**Process:**

1. Open an Issue using the **Scenario Defect** template.
2. Describe the defect without disclosing scenario solutions publicly.
3. These reports are triaged by the Scalyz scenario quality team.

### 5. Translations

Contribute a translation of the framework into your language.

**Process:**

1. Check the `translations/` directory for existing work in your language.
2. Create your translation under `translations/{language-code}/` following the structure of the English original.
3. Include a `README.md` in your translation directory stating: the framework version translated, the translation date, and the translator(s).
4. Submit a Pull Request.

**Translation guidelines:**

- Translate the content, not the technical terminology. Domain names, scoring acronyms (DCS, BFS, PS, CS), and proficiency level codes (L1–L5) remain in English.
- Reference the specific framework version you are translating.
- Do not modify the framework content — translate it faithfully.
- Mark any sections you are uncertain about with `[TRANSLATION NOTE: ...]`.

### 6. AI Prompt Contributions

Contribute a new prompt to the Scalyz AI Prompt Library.

**Process:**

1. Create your prompt as a Markdown file under `prompts/` following the existing format.
2. Include: title, target audience, description, the full prompt text, and a link to the relevant framework chapter.
3. Submit a Pull Request.

---

## Code of Conduct

Contributors are expected to:

- Engage constructively and respectfully
- Focus feedback on the content, not the contributor
- Support claims with evidence rather than opinion
- Respect the Technical Board's decision authority
- Not use this repository for marketing, self-promotion, or commercial solicitation

Scalyz reserves the right to close issues, reject PRs, or restrict access for contributors who violate these expectations.

---

## Review Timeline

- **Issues:** Triaged within 7 business days.
- **FEPs:** Community review period of 30 days minimum, followed by Technical Board review within 15 business days.
- **Translations:** Reviewed within 15 business days.
- **Prompt contributions:** Reviewed within 7 business days.

---

## Questions

For questions about the contribution process, open a Discussion in the GitHub Discussions tab or contact: framework@scalyz.com

---

*Thank you for helping build the standard for evidence-based technical skill validation.*
