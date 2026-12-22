# Phase 2 Discovery & Architecture Blueprint — Porting the RPA Development Skill to Microsoft Copilot / Copilot Studio (DAP-Wide)

**Document ID:** `CAPE-RPA-P2-COPILOT-001`
**Version:** `v0.1` (`DISCOVERY IN PROGRESS`)
**Date:** 22 December 2026
**Author:** Juan José Restrepo Rosero
**Sponsor:** Master Nikko Gonzales (Technical Delivery Manager)
**Predecessor Baseline:** [`CAPE_Q4_Pilot_Closure_and_Sponsor_Report_v0.1.md`](CAPE_Q4_Pilot_Closure_and_Sponsor_Report_v0.1.md) (`APPROVED & CLOSED`, 21 Dec 2026) · [`CAPE_RPA_Development_Skill_CANDIDATE_v0.1.3_PLAT06_FIX_DRAFT.md`](../../Candidate/v0.1.3/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.3_PLAT06_FIX_DRAFT.md) (`101` lines, `11,632` LF chars)
**Governing Principle:** **Trust Before Breadth** — platform-agnostic evidence-bounded AI governance.

---

## 1. Strategic Mandate & Objectives

Following formal Q4 2026 pilot closure (21 Dec 2026), CAPE remains archived as a successful Proof of Concept (`74.0%` active-time reduction, `100%` quality acceptance, `4.0/5.0` team usefulness across `3` independent developers). Because CAPE is still a PoC platform, **Microsoft Copilot / Microsoft Copilot Studio** is the strategic target platform for Inchcape DAP.

### Phase 2 Goals
1. **Verify Environment Readiness:** Confirm Inchcape's available Microsoft Copilot / Copilot Studio licenses, Power Platform environments, DLP connector rules, and Teams publishing pathways.
2. **Select the Optimal Architecture (ADR-01):** Compare *M365 Copilot Declarative Agent* vs. *Microsoft Copilot Studio Custom Agent* vs. *Hybrid Curated SharePoint Knowledge* against DAP licensing reach, governance fidelity, and maintenance effort.
3. **Identify Reusable DAP Building Blocks:** Extract the platform-agnostic assets from our CAPE pilot that **all DAP roles** (Developers, BAs, PMO/Scrum Masters, Architects, Service Delivery) can reuse immediately.
4. **Port & Validate Core Skill Without Quality Regression:** Reproduce `4/4` Coverage-Honesty Gate (`Q10`/`Q11`/`Q12`/`Q19`) and `KS-003`–`KS-015` accuracy inside the selected Microsoft Copilot platform.

---

## 2. Inchcape Environment Discovery Checklist *(Hands-On Verification — Completed 22 Dec 2026)*

Verified directly inside Juan José's Inchcape Microsoft 365 & Power Platform tenant:

| Check ID | Discovery Question | Where to Check | Status | Verified Finding (Inchcape Tenant) |
| :---: | :--- | :--- | :---: | :--- |
| **`ENV-01`** | Access to **Microsoft Copilot Studio** (`copilotstudio.microsoft.com`)? | Browser (`copilotstudio.microsoft.com`) | `[x]` | **YES** — Modern 2026 Copilot Studio Agent Builder active with **Copilot Credits**, **Solutions**, native **Skills (`Upload` / `Browse`)**, **Tools (`Connectors` + `MCP` + `Workflows`)**, **Connected Agents**, and **Evaluate** tab. |
| **`ENV-02`** | Which **Power Platform environments** are available? | Environment switcher | `[x]` | **2 environments:** `Inchcape PLC (Upgrade)` (`Default`, shareable with DAP) and `Juan Jose Restrepo Ros...` (`Developer`, personal-only sandbox). |
| **`ENV-03`** | Do we have **Microsoft 365 Copilot** license (`copilot.cloud.microsoft`)? | M365 Copilot Chat | `[x]` | **YES** — Full M365 Copilot active with **`New agent`**, **`Azure Databricks`**, **`Power Platform Admin`**, **`Rovo`**, and a pinned **`RPA Development Advisor`** agent. *(Still confirm license coverage % across all DAP members.)* |
| **`ENV-04`** | Is **Agent Builder** enabled in M365 Copilot? | M365 Copilot → *Agents → New agent* | `[x]` | **YES** — Available alongside full Copilot Studio. |
| **`ENV-05`** | Is **Confluence** available in Copilot Studio? | `Add knowledge` vs. `Tools → Connectors` | `[x]` | **YES via Tools (NOT via Knowledge → Advanced):** `Tools → Connectors → Confluence` exposes 4 read-only actions: **`Get spaces`**, **`Get page content and metadata`**, **`Get pages`**, and **`Get pages within a space`**. *(Pending live Atlassian OAuth test when adding tool.)* |
| **`ENV-06`** | Are **SharePoint / Upload files / Dataverse / Azure SQL** available as Knowledge? | `Add knowledge → Featured` | `[x]` | **YES** — `Upload file`, `SharePoint`, `OneDrive for Business`, `Dataverse`, and `Azure SQL` all available out of the box. |
| **`ENV-07`** | What is the approval path to **publish to Microsoft Teams**? | `Publish` / `... → Settings` | `[ ]` | *Pending verification once draft is tested in `Preview` (Settings, Hooks, Download confirmed under `...`).* |
| **`ENV-08`** | Can **Web Search** and **Memory** be disabled for strict *Trust Before Breadth* grounding? | Right panel (`Knowledge` & `Memory`) | `[x]` | **YES** — Remove `Search all websites ×` under `Knowledge` and keep **`Memory = Off`** (eliminates `PLAT-04` cross-session contamination). |

> **ADR-01 Decision Update (22 Dec 2026):** Because **Copilot Studio** natively supports **uploaded Skills** (directly portable from CAPE `Candidate v0.1.3`), **read-only Confluence Connector Tools** (`Get page content and metadata` + `Get pages within a space`), **SharePoint/File Knowledge fallback**, **Connected Agents** for DAP-wide composition, and **built-in `Evaluate`**, **Option B/C Hybrid in Microsoft Copilot Studio** is selected as the primary Phase 2 PoC architecture. Initial PoC artifacts live in [`Copilot_Studio/v0.1/`](../../Copilot_Studio/v0.1/RPA_Governance_Skill_CopilotStudio_v0.1.md).

---

## 3. Architecture Decision Record (`ADR-01`): Microsoft Platform Alternatives

Evaluating three concrete architectural paths against Inchcape DAP needs:

| Criterion | Option A: M365 Copilot Declarative Agent (Agent Builder) | Option B: Copilot Studio Custom Agent + Live Confluence Connector | Option C: Copilot Studio Custom Agent + Curated SharePoint DRPA Mirror *(Recommended Candidate)* |
| :--- | :--- | :--- | :--- |
| **Who in DAP Can Use It?** | **Only users with paid M365 Copilot licenses** (blocks unlicensed DAP members) | **All DAP members in Microsoft Teams** (funded via Copilot Studio message capacity / pay-as-you-go) | **All DAP members in Microsoft Teams** (broadest reach across Devs, BAs, PMO, SD) |
| **Instruction Budget vs. `v0.1.3` (`11,632` chars)** | **8,000-character hard limit** — requires compacting instructions by ~32% and moving reference tables to Knowledge files | **Generous system instructions + modular Topics** — no forced compression of governance rules | **Generous system instructions + modular Topics** — cleanly separates core rules, boundary topics, and knowledge |
| **Hard Boundary Gates (`Q10`/`Q11`/`Q12`/`Q19`, 10-Phase `KS-006`)** | Prompt-only enforcement (probabilistic) | **Deterministic Copilot Studio Topics** can enforce verbatim refusals & exact 10-phase output | **Deterministic Topics + Generative Orchestration** (highest governance reliability) |
| **Knowledge Grounding & Duplicate Control (`DRPA` vs. `SOLDOC`)** | SharePoint / Graph Connectors (if indexed); risks indexing `SOLDOC` unless scoped strictly | Live Confluence Cloud connector (depends on InfoSec/DLP approval; may still see `SOLDOC` unless filtered by space) | **Zero `SOLDOC` duplicates & zero truncation:** only verified `DRPA` pages (`KS-003`–`KS-015`) live in the governed SharePoint folder (manual export or scheduled Power Automate sync) |
| **Eliminates CAPE `PLAT-05`/`06`/`07`?** | Eliminates `PLAT-06`; subject to Graph indexing latency | Eliminates `PLAT-06`; connector pagination still needs testing | **Eliminates `PLAT-05`, `PLAT-06`, and `PLAT-07`** via native indexed SharePoint chunks with inline citations |
| **Build Effort & Governance Speed** | Fastest PoC (1–2 days if licensed) | Medium (requires Confluence connector OAuth + DLP review) | **Fast & Clean (3–5 days):** uses native M365 SharePoint permissions already approved under Inchcape DLP |

> **Preliminary Architectural Hypothesis (Subject to `ENV-01`–`ENV-08`):**
> - If **all DAP members already have M365 Copilot licenses**, start with a rapid **Option A** prototype for instant feedback, then graduate to **Option C** if deterministic Topics or broader Teams reach are needed.
> - If **M365 Copilot licenses are limited across DAP**, **Option C (Copilot Studio + Curated SharePoint DRPA Library + Teams Channel)** gives the widest DAP access, cleanest governance boundary (`Web Search = OFF`), and zero `SOLDOC` duplicate risk.

---

## 4. Reusable Building Blocks for All DAP Members

Master Nikko specifically asked to identify the **"bits and pieces that DAP members can use"** beyond RPA Developers. Four modular assets from our CAPE pilot transfer directly across DAP:

| Building Block | What It Contains | Target DAP Roles | Immediate Value |
| :--- | :--- | :--- | :--- |
| **Block 1: Shared DAP Governance Knowledge Core** | Verified Intake (`PRF`, DAP Cybersecurity review), Architecture Review (`PSC` DOCX, Tier 1/2 approvals), Internal vs. Global CAB (`Phases 7–8`), and Critical Incident Playbook (`ManageEngine`, internal War Room, escalation chain) | **BAs, PMO / Scrum Masters, Service Delivery, RPA & Data Developers, Architects** | Eliminates cross-team confusion on intake, CAB prerequisites, and P0/P1 escalation paths directly inside Microsoft Teams. |
| **Block 2: *Trust Before Breadth* Guardrail Kit** | Reusable system-prompt blueprint: *Source Role* (`Primary` vs. `Supporting`), *Assessment Status* (`Provisional`), *Deterministic Follow-Up Rule* (never guess owners), and explicit *Coverage-Honesty* refusals | **Any DAP Squad Building AI Agents** (Data, Power Platform, BI, Automation) | Prevents enterprise AI hallucination across DAP by giving every squad a proven "honest refusal" instruction template. |
| **Block 3: Curated Knowledge & Anti-Duplicate Pattern** | Scoped source registry (`KS-ID`, version, owner, eligibility status) + separation of *Known but Ineligible (Stale)* vs. *Eligible* content + curated SharePoint mirror | **DAP Knowledge / Documentation Owners & Architects** | Stops Copilot agents from citing stale or duplicated `SOLDOC` / legacy DIP documents (directly addressing `FT-S06`). |
| **Block 4: Automated Agent Evaluation & ROI Kit** | Matched-pair efficiency protocol (`Change 07`), automated quality gate concept (`cape_quality_gate.py`), and the ready-to-use 3-tab Team Field Trial Excel workbook (`M-B4`: usefulness, manual search rate, time saved) | **DAP Technical Delivery Managers, QA / Test Leads, Squad Leads** | Lets any DAP team prove real efficiency and adoption ROI on future Copilot Studio agents in ~1 week instead of relying on anecdotes. |

---

## 5. Technical Porting Map (`Candidate v0.1.3` → Microsoft Copilot / Copilot Studio)

How each section of [`Candidate v0.1.3`](../../Candidate/v0.1.3/CAPE_RPA_Development_Skill_CANDIDATE_v0.1.3_PLAT06_FIX_DRAFT.md) (`101` lines / `11,632` chars) maps natively into Microsoft Copilot Studio (or an `< 8,000`-char M365 Declarative Agent):

| `Candidate v0.1.3` Section | Microsoft Copilot Studio Target | M365 Declarative Agent Target (`≤ 8,000` chars) |
| :--- | :--- | :--- |
| **§1 Purpose & §2 Activation Scope** | Agent **Description** + **Instructions** (concise domain trigger scope) | Agent **Description** + **Instructions** (`~1,200` chars) |
| **§3 Validated Sources Table (`KS-003`–`KS-015`)** | Uploaded **Knowledge** files (7 clean `DRPA` exports in SharePoint) + Source Metadata JSON/MD | Attached Knowledge files + compact source-role index (`~1,500` chars) |
| **§3 Mandatory Boundary Gates (`Q10`/`Q11`/`Q12`/`Q19`)** | **4 Dedicated Deterministic Topics** (exact refusal wording + `KG-001`–`KG-003` + Deterministic Rule) | Explicit **Boundary Refusal Rules** in Instructions (`~1,500` chars) |
| **§4.1 Exact 10-Phase Lifecycle (`KS-006`) & CAB Split** | Dedicated Topic or Knowledge grounding + Instructions guardrail (`Phases 7–8` strictly separate) | Compact numbered guardrail in Instructions (`~1,000` chars) |
| **§5 Authority & Conflict Rules (`Primary > Supporting`)** | Agent **Instructions** (`KS-015` Supporting ceiling + Role Ambiguity; `KS-010` MFA no-bypass) | Agent **Instructions** (`~1,400` chars) |
| **§6 Response Format & Strict Grounding** | **Generative AI Settings:** *Web Search = OFF*, *General Knowledge = OFF* (strictly grounded in Knowledge sources) + Output Format rules | *Web Search = OFF* + Output Format rules (`~900` chars; total `~7,500` chars `< 8,000` limit) |

---

## 6. Next Concrete Steps

1. **Run `ENV-01`–`ENV-08` Checks (Today / This Week):** Log in to `copilotstudio.microsoft.com` and M365 Copilot to verify licensing, DLP connectors, and Teams publishing options.
2. **Finalize `ADR-01` Selection:** Lock in Option A, B, or C based on verified tenant constraints and share a concise 1-page discovery summary with Master Nikko.
3. **Build & Smoke-Test Microsoft PoC:** Port the `7` governed `DRPA` pages + `< 8,000`-char core instructions (or Copilot Studio Topics) and run our 4 Coverage-Honesty Gate checks (`Q10`, `Q11`, `Q12`, `Q19`) plus `P04-B` and `P07-B` to prove parity with CAPE.
