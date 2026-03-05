# Changelog

All notable changes to the Scalyz Competency Matrix Framework are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The framework uses semantic versioning: Major.Minor.Patch.

---

## [1.1.0] — 2026-03-05

### Added

- **Part I — Why This Framework Exists:** Four new preliminary chapters (Chapters 1–4) covering the foreword, the problem statement, the Scalyz ecosystem vision, and the framework-to-platform relationship.
- **Chapter 9 — Financial Services Module:** Industry-specific overlay for banking and insurance, including DORA, NIS2, and PCI-DSS regulatory alignment mappings, financial services scenario packs, and five extended role profiles (Core Banking Platform Engineer, Payment System SRE, Trading Infrastructure Engineer, Regulatory Technology Specialist, Financial Cloud Architect).
- **Chapter 8.3 — Domain Extensibility:** Formal architecture for industry-specific technical domains that sit alongside the 23 core domains.
- **Chapter 15 — Skills Decay and Temporal Modelling:** Three-tier decay classification (Slow/Moderate/Fast) for all 23 domains, assessment expiry dates, and revalidation protocol.
- **Chapter 16 — Learning Agility and Velocity:** Learning Velocity Signal (LVS) captured during labs, scored 0–100, contributing to the High Potential coherence detection profile.
- **Chapter 17 — Collaborative Engineering Capability:** Communication Clarity Score (CCS) and Knowledge Transfer Behaviour signals.
- **Chapter 18 — Emerging Technology Integration Process:** Domain Lifecycle Protocol (Candidate → Active → Maintenance → Deprecated) with promotion criteria and five domains currently under evaluation.
- **Chapter 19 — The Candidate Experience:** Pre-assessment orientation, real-time progress visibility, post-assessment feedback report, and candidate-controlled data.
- **Chapter 20 — The Recruiter and Organisation Experience:** Structured hiring recommendations, team competency maps, organisational heat maps, benchmark intelligence, and regulatory compliance support.
- **Chapter 21 — The Scalyz Technical Board:** Governance body composition (independent experts, client representatives, Scalyz architects), terms, rotation, decision process, and public GitHub submission process using Framework Enhancement Proposals (FEPs).
- **Chapter 22 — Framework Versioning and Change Management:** Semantic versioning policy, assessment version tagging, credential continuity policy, and deprecation notice periods.
- **Chapter 23 — Scalyz Open Framework Licence (SOFL-1):** New licence — free for educational and personal use, written agreement required for commercial, consulting, or competitive use.
- **Appendix C — Coherence Detection Profiles:** Added Profile 4 (High Potential) based on the new Learning Velocity Signal.
- **Appendix D — Financial Services Regulatory Alignment Table:** DORA, NIS2, and PCI-DSS article-to-domain mappings.
- **Structured data files:** Domain YAML files, role YAML files, governance documents, issue templates, and AI prompt library.
- **Translations directory:** Framework for community-contributed translations with French as the initial example.

### Changed

- **Document structure:** Reorganised from flat sections into seven parts with 23 numbered chapters and five appendices.
- **Chapter 14 — Coherence Detection:** Expanded from four profiles to five (added High Potential).
- **Governance model:** Replaced informal governance with the formal Scalyz Technical Board structure and public GitHub PR-based change process.

### Unchanged

- **Evaluation model:** The three-layer model (Declarative, Behavioural, Proven) and the Coherence Score formula remain identical to v1.0.
- **Scoring formulas:** DCS, BFS, PS, and CS formulas are unchanged.
- **Proficiency levels:** L1–L5 definitions are unchanged.
- **23 core domains:** All domain definitions from v1.0 are preserved.
- **27 core roles:** All role-domain mappings from v1.0 are preserved.
- **Scalyz Work Behaviour Model:** Builder, Guardian, Explorer profiles are unchanged.

---

## [1.0.0] — 2026-02-15

### Added

- Initial release of the Scalyz Competency Matrix Framework.
- Three-layer evaluation model: Declarative (DCS), Behavioural (BFS), Proven (PS).
- Coherence Score formula: CS = (0.20 x DCS) + (0.15 x BFS) + (0.65 x PS).
- Five proficiency levels: L1 Assisted, L2 Operational, L3 Reliable, L4 Advanced, L5 Expert.
- 23 competency domains covering cloud infrastructure, platform engineering, DevOps, and SRE.
- 27 engineering role profiles with domain-level mapping.
- Scalyz Work Behaviour Model: Builder, Guardian, Explorer.
- Four coherence detection profiles: Confirmed Competency, Overstatement Risk, Underestimated Talent, Critical Mismatch.
- European standards alignment table (e-CF, EQF).
- Machine-readable JSON schema.
