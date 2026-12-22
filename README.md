# CAPE RPA Development Skill

> **Q4 2026 Pilot Status:** **`APPROVED & CLOSED (21 December 2026 — Master Nikko Gonzales)`** — *"This more than meets our Q4 pilot goal."*
> **Phase 2 Direction (Active):** CAPE is frozen as a completed PoC reference; active exploration has shifted to **Microsoft Copilot / Microsoft Copilot Studio** and reusable building blocks for all **DAP** members ([`Phase 2 Discovery & Architecture Blueprint`](Governance/Delivery/Phase2_Microsoft_Copilot_Discovery_and_Architecture_Blueprint_v0.1.md)).
> **Governing Principle:** **Trust Before Breadth** — confidence must match evidence; speed never overrides accuracy or boundary honesty.

---

## Phase 2 (Active) & Q4 2026 Closed Pilot Package (Start Here)

| Deliverable | Summary / Verified Result | Link |
| :--- | :--- | :--- |
| **Phase 2: Microsoft Copilot / Copilot Studio Discovery & Live PoC (`6/6 PASS`)** | **ACTIVE** — Verified Inchcape tenant readiness (`ENV-01`–`ENV-09`), built native `SKILL.md` package, and validated **M365 Copilot PoC (`6/6 PASS`, `48/48`, \$0 extra cost, zero truncation)** | [`Phase 2 Blueprint (v0.2)`](Governance/Delivery/Phase2_Microsoft_Copilot_Discovery_and_Architecture_Blueprint_v0.1.md) · [`M365 PoC Validation (6/6 PASS)`](Copilot_Studio/v0.1/M365_Copilot_PoC_Validation_Report_2026-12-22.md) · [`Portable SKILL.md`](Copilot_Studio/v0.1/rpa-governance-skill/SKILL.md) |
| **Q4 Executive Closure & Sponsor Report (`v1.0` — CLOSED)** | Formally approved by Master Nikko Gonzales (21 Dec 2026): `Meets`, `Exceeds #1` (`5` verified interventions), `Exceeds #2` (`74.0%`), and `M-B4` Team Adoption (`PASS`) | [`CAPE_Q4_Pilot_Closure_and_Sponsor_Report_v0.1.md`](Governance/Delivery/CAPE_Q4_Pilot_Closure_and_Sponsor_Report_v0.1.md) |
| **Change 07 Efficiency Benchmark (`RUN2` — `v0.1.3`)** | **`73.95%` active-time reduction** (`78.71%` median), **`100%` acceptance**, `0` critical failures, **`target_30pct_achieved: true`** | [`Interactive HTML Dashboard`](Docs/Skill/Change_07_Executive_Report_RUN2_v013.html) · [`Illustrated Narrative Report (DOCX)`](Docs/Skill/CAPE_Change_07_Executive_Narrative_Report_v1.1.docx) · [`MD`](Docs/Skill/CAPE_Change_07_Executive_Narrative_Report_v1.0.md) · [`RUN2 CSV`](Docs/Skill/Change_07_Execution_Log_RUN2_v013.csv) |
| **Multi-Developer Team Field Trial (`M-B4`)** | **`PASS — M-B4 TARGET MET`** across **`3` independent RPA developers / `14` sessions**: `4.0/5.0` median usefulness, `0.0%` manual Confluence follow-up, `0` fabrications, `536 min` saved | [`CAPE_Team_Field_Trial_Results_2026-12-04.md`](Docs/Skill/Team_Field_Trial/CAPE_Team_Field_Trial_Results_2026-12-04.md) · [`Audited Excel`](Docs/Skill/Team_Field_Trial/Team_Field_Trial_Evidence_Log.xlsx) |
| **CAPE Platform Defect & Telemetry RFC** | Isolates `7` reproducible host defects (**`PLAT-01`–`PLAT-07`**), including `PLAT-06` (`Load Skill` ~213-line truncation) and `PLAT-07` (multi-turn tool-output clearing) | [`CAPE_Platform_Defect_and_Telemetry_RFC_v0.1.md`](Governance/Delivery/CAPE_Platform_Defect_and_Telemetry_RFC_v0.1.md) |

---

## CAPE Skill Versions & Upload Registry

Skill versions are strictly separated by governance role:

- **Recommended Production Promotion (`PLAT-06` Fix — Pending Sponsor Sign-Off):** [`Candidate/v0.1.3/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.3_PLAT06_FIX_DRAFT.md`](Candidate/v0.1.3/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.3_PLAT06_FIX_DRAFT.md) (`101` lines · `11,632` LF chars · `SHA-256: F0589E80...AF1E` · immune to `PLAT-06` ~213-line truncation).
- **Current Active Pilot Upload (Retire upon `v1.0` approval):** [`Docs/Skill/Active on Cape/CAPE_RPA_Development_Skill_ACTIVE_v0.1_pilot.md`](Docs/Skill/Active%20on%20Cape/CAPE_RPA_Development_Skill_ACTIVE_v0.1_pilot.md) (`339` lines · `22,139` LF chars · `SHA-256: BAA3D921...CC7C`).
- **Prior Candidate Draft (Superseded by `v0.1.3`):** [`Candidate/v0.1.2/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.2_REVISED.md`](Candidate/v0.1.2/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.2_REVISED.md).
- **Frozen Pilot Baseline:** [`Docs/Skill/Baseline/CAPE_RPA_Development_Skill_BASELINE_v0.1_pilot.md`](Docs/Skill/Baseline/CAPE_RPA_Development_Skill_BASELINE_v0.1_pilot.md).
- **Archived Older Draft:** [`Docs/Skill/Archive/CAPE_RPA_Development_Skill_ARCHIVED_v0.md`](Docs/Skill/Archive/CAPE_RPA_Development_Skill_ARCHIVED_v0.md).

---

## Project Map

- [`00_Project_Overview`](00_Project_Overview/README.md) — purpose, scope, and project controls.
- [`01_Context_and_Problem`](01_Context_and_Problem/) — discovery context, questions, and design thinking.
- [`02_Document_Framework`](02_Document_Framework/) — document structure and corrections.
- [`03_Knowledge_Research`](03_Knowledge_Research/) — source inventory, trust matrix, and knowledge boundaries.
- [`04_User_Feedback`](04_User_Feedback/) — preliminary qualitative survey and feedback findings.
- [`05_Next_Steps`](05_Next_Steps/) — hardening consolidation review and phase tracking.
- [`Governance/Delivery`](Governance/Delivery/) — Q4 Executive Pilot Closure Report (`v0.2`), Execution & Metrics Playbook, and CAPE Platform Defect RFC (`PLAT-01`–`PLAT-07`).
- [`Governance/Owner Review`](Governance/Owner%20Review/v0.1.2/Owner_Review_Package_Candidate_v0.1.2.md) & [`Governance/Engineering Decisions`](Governance/Engineering%20Decisions/Owner_Engineering_Decision_Register_v0.1.md) — `D-01`–`D-04` engineering decisions and open governance dependencies (`DEP-01`–`DEP-10`).
- [`Docs/Skill`](Docs/Skill/) — Change 07 Protocol `v0.1-r2`, 10-pair Task Bank `v0.2`, immutable `RUN1` & verified `RUN2` CSV logs, interactive HTML executive dashboards, and [`Team_Field_Trial`](Docs/Skill/Team_Field_Trial/README.md).
- [`Docs/Skill/Tests`](Docs/Skill/Tests/) — 11-case regression, `ST-01`–`ST-04` complex stress tests, `Candidate v0.1.3` `PLAT-06` verification, and `DEV-01`–`DEV-03` real-developer field tests.
- [`scripts/cape_quality_gate.py`](scripts/cape_quality_gate.py) — automated CLI quality gate (`check-skill`, `check-docs`, `score-c07`, `report-c07`).
