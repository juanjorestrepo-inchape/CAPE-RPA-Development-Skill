# CAPE Platform Defect, Connector & Telemetry RFC (RPA Pilot Findings)

**Document ID:** `CAPE-RPA-PLT-RFC-001`
**Version:** v0.1 (`DRAFT — FOR CAPE PLATFORM TEAM & PROJECT OWNER REVIEW`)
**Date:** 4 December 2026 *(updated with `PLAT-06` and `PLAT-07`)*
**Author:** Juan José Restrepo Rosero (RPA Development Skill Pilot)
**Target Audience:** CAPE Platform Engineering (`dappy` / Azure Databricks Apps), CAPE Platform Owner (`DEC-PLT-01`), Project Sponsor (Nikko Gonzales)
**Evidence Basis:** Live 11-case regression ([`CAPE_Regression_Run_2026-11-19.md`](../../Docs/Skill/Tests/CAPE_Regression_Run_2026-11-19.md)), Change 07 `RUN1`/`RUN2`, `Candidate v0.1.3` verification, and multi-developer Team Field Trial ([`CAPE_Team_Field_Trial_Results_2026-12-04.md`](../../Docs/Skill/Team_Field_Trial/CAPE_Team_Field_Trial_Results_2026-12-04.md))

> **Governance Boundary:** This RFC isolates **CAPE host-platform behaviors** from **RPA Development Skill instructions** so platform defects are never misattributed to Skill quality or masked by prompt workarounds. No production platform change is authorized by this document.

---

## 1. Executive Summary

During controlled live pilot validation, Change 07 benchmarking, and multi-developer Team Field Trials (`14` sessions across `3` independent developers) on CAPE (`dappy`), the **RPA Development Skill** achieved **`4/4 PASS`** on Coverage-Honesty boundary cases (`Q10, Q11, Q12, Q19`), **`100%` acceptance** under `Candidate v0.1.3`, and **`PASS`** on `M-B4` team adoption. However, live execution exposed **seven reproducible or recurring host-platform limitations (`PLAT-01`–`PLAT-07`)** and **three platform-contract gaps** (character-counting criterion, native Confluence metadata, and audit telemetry export) that directly affect developer UX, latency, token consumption, and benchmark auditability.

---

## 2. Observed Platform Defects & Reproducible Evidence (`PLAT-01`–`PLAT-07`)

| Platform ID | Severity | Symptom Observed | Reproducibility / Evidence | Operational & Benchmark Impact | Recommended Platform Fix |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **`PLAT-01`** | Medium | Session/sign-in expiration and intermittent context errors requiring page refresh or re-prompt | Preliminary qualitative feedback (Maide — `02_User_Feedback_Summary.md`) | Causes `INTERRUPTED` runs during Change 07 and erodes developer trust | Improve token refresh / session recovery without dropping active conversation state. |
| **`PLAT-02`** | Medium | Failure to ingest tabular data (empty tables) during document conversion | Preliminary qualitative feedback (Isa — `02_User_Feedback_Summary.md`) | Blocks future Skill/document workflows relying on Confluence or Word tables | Upgrade document-to-Markdown table parser with regression tests on complex tables. |
| **`PLAT-03`** | **High** | False internal *"empty reply"* retry producing **concatenated duplicate responses** in chat UI | **Observed in `8 / 11` (72.7%)** multi-tool Confluence runs on 2026-11-19 (`Q1, Q5, Q6, Q11, Q12, Q15, Q16, Q19`); **`0 / 5`** in zero-tool clean runs (`N1`–`N5`, 2026-11-20) | Doubles reading time (hurting Change 07), inflates token consumption, and confuses users | Fix streaming/retry completion detection when tool-call turns precede the final assistant message. |
| **`PLAT-04`** | **High** | `Add To Project Memory` persists cross-session notes inside CAPE Projects (`Ticket Tracker`), leaking prior page IDs and gap verdicts into new chats | Observed across `Q3, Q5, Q12, Q15, Q16, Q19` inside `Ticket Tracker`; **`0 / 5`** in standalone chats outside Projects (`N1`–`N5`) | Violates Clean Session Isolation for regression testing and Change 07 benchmarking; risks stale-memory contamination | Provide an explicit per-chat *"Stateless / Disable Project Memory"* toggle and clear UI indicator when memory is injected. |
| **`PLAT-05`** | Medium | `Confluence Get Page` silently truncates long Confluence pages mid-section (`KS-006` Phase 10; `KS-007` step 9a; Trust Matrix & Pilot Spec tables) | Reproducible on `Q1, Q6, Q15, Q16` (2026-11-19) & `P07-B` (2026-11-23) | Forces partial reads instead of answering end-of-page rules or reading full Trust Matrix tables | Expose structured pagination (`offset`/`cursor`) or a clear `truncated: true` metadata field in `Confluence Get Page`. |
| **`PLAT-06`** | **Critical** | `Load Skill` tool output truncates the Active Skill (`22,139` LF chars / `339` lines) at **~213 lines**, cutting off **Section 7 (Validated Knowledge Set table)** | Reproducible on `P07-B` (2026-11-23): Skill reloaded 3 times, triggering **52 tool calls / `4m 18s`** and causing false-negative refusal of eligible `KS-004`/`KS-005` | Silently strips the Skill's source registry despite the Skill being below CAPE's 24,000-character limit; severely degrades accuracy and latency | Ensure `Load Skill` returns the complete Skill body up to the advertised 24,000-character limit without mid-file truncation, or publish the exact line/character truncation ceiling. |
| **`PLAT-07`** | **High** | Host clears prior `Confluence Get Page` tool outputs from multi-turn context (`"Read result cleared. Not usable this turn"`), forcing redundant re-fetches or retractions of Turn 1 citations | Reproducible in `P07-B` (2026-11-24), `DEV-02`/`DEV-03` (2026-11-24), and verbatim Team Field Trial transcript `FT-S11` (`DEV-04`, 2026-12-03, clearing `KS-010` `7308640261`) | Developers perceive Turn 2 retractions as *"contradicting previous replies"* and multi-turn conversations incur extra Confluence round-trips | Retain or pin recent Confluence tool outputs across adjacent turns (or expose compact cached summaries + page metadata) before aggressive context eviction. |

---

## 3. Platform Contract & Auditability Requests (`DEC-PLT-01` & Change 04/05)

1. **Confirm Official 24,000-Character Counting Rule:**
   - Local measurement of Candidate v0.1.2 is `23,435` LF chars (`23,726` CRLF chars / `23,786` UTF-8 bytes).
   - *Request:* Confirm whether CAPE enforces the 24,000 limit on LF characters, CRLF characters, UTF-8 bytes, or Markdown-rendered length so Skill CI (`.github/workflows/cape-quality-gate.yml`) can enforce the exact platform ceiling.
2. **Native Confluence Provenance Fields in Search & Get Page Outputs:**
   - Currently, Change 04 requires extra `Confluence Page Info` round-trips per page (adding latency and duplicate tool calls — e.g., `Q6` issued 12 calls / 62s) to capture `page_id`, `space_key`, `version`, and `last_modified`.
   - *Request:* Include `{page_id, space_key, version_number, last_modified, canonical_url}` directly in `Confluence Search` and `Confluence Get Page` tool responses. Expected impact: **30–50% fewer tool calls** per governed RPA query.
3. **Exportable Conversation Telemetry & Stable Conversation IDs (Requests B & C):**
   - Historical audit findings `E-10` and `E-14` remain open because CAPE lacks an exportable audit bundle (stable `conversation_id`, UTC timestamps, loaded Skill SHA-256/version, tool trace).
   - *Request:* Expose a read-only JSON transcript/trace export button per conversation for pilot QA and Change 07 evidence retention (`C07-D10`).

---

## 4. Pilot Workarounds Active Until Platform Fixes Land

- **For `PLAT-04`:** All formal regression runs and Change 07 executions run strictly in **standalone CAPE sessions outside Projects** (`C07-D06`).
- **For `PLAT-03`:** Duplicate concatenated blocks are logged as platform friction (`M-C5`) and excluded from Skill behavioral penalties.
- **For `PLAT-05`:** Skill instructions preserve honest truncation disclosure; Change 07 key points are verified directly in Confluence (`CHK-01`–`CHK-05`).
