# CAPE RPA Development Skill — Executive Dashboard Walkthrough & Q4 Pilot Results Report

**Document ID:** `CAPE-RPA-DEL-NARRATIVE-001` | **Version:** `v1.0` | **Date:** `4 December 2026`
**Prepared for:** Nikko Gonzales (Sponsor) & Inchcape RPA Leadership
**Prepared by:** Juan José Restrepo Rosero (RPA Development Skill Technical Owner)
**Companion Visual Dashboard:** [`Change_07_Executive_Report_RUN2_v013.html`](Change_07_Executive_Report_RUN2_v013.html) *(interactive, offline-ready)*
**Supporting Evidence:** [`Change_07_Execution_Log_RUN2_v013.csv`](Change_07_Execution_Log_RUN2_v013.csv) · [`Team_Field_Trial_Evidence_Log.xlsx`](Team_Field_Trial/Team_Field_Trial_Evidence_Log.xlsx)

---

## 1. The Bottom Line (30-Second Executive Summary)

We tested whether the **CAPE RPA Development Skill** helps Inchcape RPA developers find governed architecture, lifecycle, security, and policy answers faster **without sacrificing accuracy or inventing fake Inchcape rules** (*Trust Before Breadth*).

**The result is a clear PASS across every Q4 pilot target:**

- **74.0% Faster Overall (`M-C1`):** Total active retrieval time across 10 matched pairs dropped from **1,831 seconds (~30.5 min)** manually in Confluence to **477 seconds (~8.0 min)** with CAPE — saving **22.6 minutes** on just 10 questions and beating the **≥ 30% Q4 target by +44.0 percentage points**.
- **4.7× Faster Typical Query (`M-C2`):** Median resolution time dropped **78.7%**, from **185.5 seconds (~3.1 min)** down to **39.5 seconds**.
- **100% Answer Quality Preserved (`M-C3`):** Every CAPE answer met all 8 quality criteria (`10/10` accepted), with **zero critical failures**, **zero activation failures**, and **4/4 honest refusals** where no validated Inchcape standard exists.
- **Validated by Independent Teammates (`M-B4 PASS`):** Three additional RPA developers ran **14 real multi-turn sessions** independently, rating usefulness at a **4.0 / 5.0 median** (`92.9%` rated 4 or 5), needing **0.0% manual Confluence follow-up**, and saving an estimated **536 minutes (~8.9 hours)**.

---

## 2. How to Read the Interactive Dashboard (Chart-by-Chart Guide)

The companion HTML dashboard ([`Change_07_Executive_Report_RUN2_v013.html`](Change_07_Executive_Report_RUN2_v013.html)) follows the **3–30–300 executive design rule**: the top strip gives the answer in 3 seconds, the four charts explain *why* in 30 seconds, and the bottom audit table provides full row-level proof.

### Chart 1 — Goal Progress Bullet Chart (*Did We Beat the 30% Target Without Cutting Corners?*)

![Goal Progress Bullet Chart](Charts/01_bullet_goal_progress.png)

- **What it shows:** Compares our two benchmark runs (`RUN1` vs. `RUN2`) against the **30% Q4 target line** across three performance bands (*0–30% Below Target*, *30–60% Meets*, *60–100% Exceeds*).
- **Key takeaway:**
  - `RUN1 (Pilot v0.1)` already reached **63.8%** time reduction, **but we intentionally marked it GATED** because one pair (`P07-B`) failed quality acceptance (`90%` vs. `100%` baseline).
  - After fixing the root cause in **`Candidate v0.1.3`**, `RUN2` reached **74.0% total** and **78.7% median** reduction with **100% acceptance**, officially clearing `target_30pct_achieved: true`.

### Chart 2 — Waterfall Bridge (*Where Did the 1,354 Seconds of Time Savings Come From?*)

![Active Time Waterfall Bridge](Charts/02_waterfall_active_time_bridge.png)

- **What it shows:** Breaks down the journey from **1,831s** (manual Confluence baseline) down to **477s** (final CAPE RUN2) in two clear steps:
  1. **Base CAPE Adoption (`RUN1`, `-1,168s`):** Moving from manual Confluence search/cross-referencing to the governed RPA Skill cut active time by nearly two-thirds immediately.
  2. **The `PLAT-06` Engineering Fix (`Candidate v0.1.3`, `-186s`):** Fixing a hidden CAPE platform truncation bug removed another 3+ minutes of wasted tool calls — almost all on `P07-B` (`-181s`) — while simultaneously fixing the only quality failure.

### Chart 3 — Pair-by-Pair Connected Dumbbell Chart (*Did CAPE Help Across Every Type of Question?*)

![Pair-by-Pair Connected Dumbbell Chart](Charts/03_dumbbell_pair_comparison.png)

- **What it shows:** Each horizontal row represents one matched developer task (`P01` through `P10`) on the exact same `0–300s` scale. The grey dot is manual Confluence time (`NO_CAPE`), the blue dot is CAPE time (`CAPE`), and the shaded bar between them is the exact time saved.
- **How to explore it:** Use the top-right buttons to filter by **Populated Sources (6)** vs. **Boundary Gaps (4)**, sort by **Time Saved / % Delta / P01–P10**, and hover over any row to inspect exact cited sources, quality scores, and reviewer notes.
- **Key takeaway:** **10 out of 10 pairs were faster with CAPE**, ranging from **-29.0%** on a simple single-page lookup (`P02`, CAPTCHA/MFA) up to **-87.0%** on boundary-honesty checks (`P08`, Stale UiPath Best Practices).

### Chart 4 — Strategic Segment Split (*Where Is the Highest Developer ROI?*)

![Strategic Segment Split & PLAT-06 Impact](Charts/04_segment_and_plat06_impact.png)
- **What it shows:** Separates the 10 pairs into two real-world developer situations:

| Question Category | Pairs | Manual (`NO_CAPE`) | `CAPE (RUN2)` | Time Saved | Reduction |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Populated Governed Sources** (`KS-003`–`KS-015`) | 6 | `1,038s` | `358s` | `680s` (`11.3 min`) | **`65.5%`** |
| **Boundary-Honesty Gaps** (`KG-001`, `KG-002`, `Q12`, `KG-003`) | 4 | `793s` | `119s` | `674s` (`11.2 min`) | **`85.0%`** |
| **All Matched Pairs (`P01`–`P10`)** | **10** | **`1,831s`** | **`477s`** | **`1,354s` (`22.6 min`)** | **`74.0%`** |

- **Why this insight matters:** In real daily work, developers lose the most time searching Confluence for standards that **do not exist or are stale** (like AutoDrive coding standards, logging schemas, or UiPath REFramework guides). CAPE saves **85.0%** of that wasted effort by giving an immediate, honest boundary answer in ~20–35 seconds instead of 3–4 minutes of dead-end searching.

---

## 3. The `PLAT-06` Turning Point (Why `Candidate v0.1.3` Matters)

During `RUN1`, pair `P07-B` (*RPA Architecture Security & Functional controls + Azure Key Vault gap*) failed unexpectedly: CAPE ran for **4 minutes 18 seconds (52 tool calls)** and wrongly claimed `KS-004` and `KS-005` were unconfirmed.

- **Root Cause Found (`PLAT-06`):** Even though `Pilot v0.1` (`22,139` chars / `339` lines) was safely below CAPE's advertised 24,000-character limit, CAPE's `Load Skill` tool **silently cut off the Skill around line 213**, hiding the Validated Knowledge Sources table at runtime.
- **Engineering Fix (`Candidate v0.1.3`):** We compacted the entire Skill to **101 lines (`11,632` chars)** — less than half the truncation ceiling — moved the Knowledge Source Registry above line 80, and added strict tool-hygiene guards.
- **Before vs. After on `P07-B`:**

| Metric (`P07-B`) | `Pilot v0.1` (`RUN1`) | `Candidate v0.1.3` (`RUN2`) | Improvement |
| :--- | :---: | :---: | :---: |
| **CAPE Engine Runtime** | `258s` (`4m 18s`) | **`77s` (`1m 17s`)** | **`-70.2%`** |
| **Confluence & Tool Calls** | `52` calls | **`16` calls** | **`-69.2%`** |
| **Quality Score & Verdict** | `4/8` (`REJECTED`) | **`8/8` (`ACCEPTED`)** | **`PASS` (+4 pts)** |

---

## 4. Independent Team Field Trial (`M-B4` Adoption — Beyond Lab Benchmarks)

![Independent Team Field Trial M-B4 Results](Charts/05_team_field_trial_mb4.png)

To confirm the Skill works in messy, multi-turn daily conversations (not just controlled benchmarks), **3 independent Inchcape RPA Developers** (`DEV-02`, `DEV-03`, `DEV-04`) tested `Candidate v0.1.3` across **14 real multi-turn sessions** between 26 November and 3 December 2026:

- **Activation Rate:** **`92.9%` (`13/14`)** — and **`100%` (`13/13`)** once the `Unlisted` Skill was manually added (`FT-S01` surfaced a simple onboarding UX friction that disappears when promoted org-wide).
- **Perceived Usefulness (`M-B4a`):** **Median `4.0 / 5.0`** (`92.9%` rated 4 or 5; average `3.93`), meeting the Playbook target (`≥ 4.0`).
- **Self-Sufficiency (`M-B4b`):** **`0.0%` manual Confluence follow-up** (`0/14` sessions needed manual searching afterward — far better than the `≤ 25%` threshold).
- **Zero Fabrications & Real Time Saved:** **`0` critical fabrications**, **`536 minutes` (`~8.9 hours`)** self-reported time saved (`~38.3 min/session`), including bilingual utility on a Spanish developer query.
- **Three Actionable Discoveries From Teammates:**
  1. **Stale Confluence Source (`FT-S06`):** Teammate flagged outdated DIP information coming from Confluence — logged for Phase 2 documentation cleanup.
  2. **Deterministic Honesty Confirmed (`FT-S10`):** CAPE refused to guess an undocumented owner in `KS-010` — logged for Phase 2 RACI enrichment.
  3. **Multi-Turn Context Clearing (`PLAT-07` in `FT-S11`):** CAPE cleared a prior `KS-010` page read between turns (`"Read result cleared"`), causing CAPE to honestly retract a Turn 1 quote on Turn 2. Added as **`PLAT-07`** in our Platform Defect RFC ([`CAPE_Platform_Defect_and_Telemetry_RFC_v0.1.md`](../../Governance/Delivery/CAPE_Platform_Defect_and_Telemetry_RFC_v0.1.md)).

---

## 5. Honest Caveats & Transparency (*Trust Before Breadth*)

To keep leadership decisions grounded in verified evidence, four caveats are disclosed alongside every chart:

1. **Stopwatch-Only Sensitivity Check (`n = 4` pairs):** Four manual baselines (`P01`, `P02`, `P03`, `P06`) were stopwatch-timed directly in Confluence; six (`P04`, `P05`, `P07`–`P10`) used conservative manual time breakdowns per user directive (tagged `ESTIMATED_MANUAL_BASELINE_PER_USER_DIRECTIVE`). Restricting strictly to the **4 stopwatch-measured pairs alone** still yields **`73.3%` time reduction** (`591s → 158s`) — more than double the 30% goal.
2. **Delta Verification Structure (`RUN2`):** `RUN1` remains untouched as the `Pilot v0.1` record. `RUN2` combines the 3 live `Candidate v0.1.3` re-verifications (`P04-B`, `P07-B`, `P09-B`) with 7 already-passing (`8/8`) `RUN1` pairs explicitly marked as carried forward.
3. **Provisional Knowledge Boundaries (`DEP-01`–`DEP-10`):** All 7 populated pilot sources remain transparently disclosed as `Provisional` until Source Owners formally ratify canonical `KS-010` identity (`DEP-08`) and `KS-015` Role Ambiguity.
4. **Platform vs. Skill Separation (`PLAT-01`–`PLAT-07`):** Host issues (truncation, duplicate streaming replies, multi-turn context clearing) are logged separately for CAPE Platform Engineering rather than masked inside Skill prose.

---

## 6. Recommended Decisions & Phase 2 Next Steps

### Decisions Requested From Sponsor (Nikko Gonzales)
1. **Promote `Candidate v0.1.3` to Production (`v1.0.0`, Org-Wide):** Retire the truncated `Pilot v0.1` (`339` lines) and make the `101`-line `PLAT-06`-immune Skill the active Inchcape RPA Skill (eliminating `Unlisted` onboarding friction).
2. **Approve Q4 2026 Pilot Closure:** Confirm completion of `Meets`, `Exceeds #1` (`5` verified Skill improvements), `Exceeds #2` (`74.0%` reduction at `100%` quality), and `M-B4` Team Adoption (`PASS`).
3. **Escalate Platform RFC (`PLAT-01`–`PLAT-07`):** Share the RFC with CAPE Platform Engineering to resolve host truncation (`PLAT-05`/`PLAT-06`) and multi-turn context eviction (`PLAT-07`).

### High-ROI Phase 2 Roadmap (Post-Pilot)
- **Pin Canonical `DRPA Page IDs`** in the Skill after `DEP-08` sign-off to eliminate `SOLDOC` title-search collisions and cut tool calls by another ~40–50%.
- **Clean & Enrich Confluence Sources:** Refresh outdated DIP references (`FT-S06`) and add explicit RACI owners to `KS-010` (`FT-S10`).
- **Close High-Demand Coding Gaps & Build a Sibling Coding Companion:** Author validated AutoDrive folder/coding standards (`KG-001`), UiPath REFramework best practices (`KG-002`), Logging/Exception templates (`Q12`), and Azure Key Vault standards, then launch a separate *RPA Coding & Debugging Skill* so neither Skill ever approaches `PLAT-06` line limits.
