# MAINT-208 — CRC v2 Saturday deep-care pass: LazarusForge

**Date:** 2026-12-12. **Lane:** AUTO-01 CRC v2 (2026-12-06 automation prompt, amended per the 2026-12-04 automation review; live at Nexus `sha dbb966c6`), Saturday scope: LazarusForge deep-care pass (higher care); standing-lane corrections allowed; every non-mechanical item a Decision Brief, never a self-started landing. **Seat:** Synthesizer per Auditor_Protocols.md v0.47 (live-fetched from LF `Admin/Auditor_Protocols.md` this pass; not assumed) - Architect seat primary, Repo Custodian secondary, co-author mandate (2026-11-04, re-confirmed 2026-11-16); non-independent, disclosed; Genesis Phase mode (Q-2).

## Bootstrap (all five repos, live heads via the GitHub connector vs Maintenance/STATE.md recorded heads)

- LazarusForge main `8243c2377187fe266e09f146228549a9aad476ea` (2026-12-11, "Update revision guidelines and decision metrics", Archive/Co_Author_Mandate.md 1+/1-) - matches the recorded observation (MAINT-207 recorded the `764b60d5`+`8243c237` human commits observed-not-acted). Zero unrecorded LF movement.
- VibesSandbox main `b6f5464d39c560e43e38453abb5778daf121accc` (MAINT-207's own landing, as recorded). Parlay `7c0fd878`, CogitoEngine `7d85421f`, Astroid-miner `45b4cba5` - all matching the recorded observations. Zero unrecorded fleet movement.
- Entries recount (X10): `Maintenance/entries/` live: 139 files, MAINT-69.md through MAINT-207.md, no gaps (programmatic ascending-ID check); 140 after this landing.
- Parked-row recount (live, never carried): **8** open rows from LF `Admin/Progress_Log.md` §Parked Concerns (PKC-009, -010, -021, -023, -026, -043, -044, -045), unchanged.
- LF `Things_We_Got_Wrong.md` read live as standing constraints (stale-metadata class; computed-count discipline; the ruled harness-defect recurrence entry). Live `Admin/Auditor_Protocols.md` v0.47 fetched (role declaration satisfied). Newest VS-root open-rulings brief: `Decision_Brief_2026-11-18_Verification_System.md` (navigation only).

## Deep-care checks (all expectations derived from live state, none hand-set)

1. **Unknowns.md liveness and blocking-unknown gating:** live, 113,902 bytes; the Blocking Watch rows GOV-008, PL-002 ("no reactor fabrication before pressure relief specified") and WW-004 are all present and still gate. Gate intact.
2. **MAINT_INDEX/entries continuity no-gaps recount:** 139 entries MAINT-69..207 contiguous, no gaps; index tail and recount line consistent.
3. **Event-tag recurrence read:** MAINT-203..207 - one (iii) harness defect disclosed in each of the five newest entries (result-shape/replay classes), plus (ii) directory-shape recurrences in MAINT-203/204; this pass adds one (iii) of the same file-content shape class. Tag-reader answer: harness defects recur in every one of the last five passes; **the rate is not falling**; reported for the human's read.
4. **Intake Log recount:** home per the owning protocol is LF `Admin/ALogs/External_Intake_Protocol_Logs.md` - live table recount: 22 artifact rows (2026-11-02 first through the 2026-12-07 MAINT-186 row).
5. **Dead-link class scan:** files touched since the last cycle (LF `Archive/Co_Author_Mandate.md` - the human's own edits, observed-not-acted; VS `Maintenance/STATE.md`, `Maintenance/MAINT_INDEX.md`): zero `ksarith/Lazarus-Forge-` hits. One raw string match in STATE.md is this line's own scan narrative (false positive), disclosed.
6. **T1 100,000-byte size census (LF, live):** 14 files over the bar - Admin/: Auditor_Protocols 159,527; Canonical_Terms 102,613; Ethical_Constraints 153,308; Governance_Charter 131,691; Governance_Migration_Protocol 199,541; Progress_Log 132,452; Repository_Integrity_Protocol 117,295; Security_Protocols 122,780; root: Routing.md 131,465, Unknowns.md 115,438; Architecture/: Chemistry.md 108,107, Forge_flow.md 180,960; Admin/ALogs/: Progress_Log_Changelog 289,199, Auditor_Protocols_Logs 205,109. Roster unchanged from the carried census; the split/reduction disposition remains the human's ruling (owed, carried). VS side: Maintenance/MAINT_LOG_2026-10-29.md 217,659 carried; MAINT_INDEX.md and STATE.md under the bar.
7. **Template-conformance spot check:** `Things_We_Got_Wrong.md` conforms (Navigation Anchors + File State present, append-only corrections section intact). `Archive/Co_Author_Mandate.md` read as File_Template class 1 (relative-link hygiene only; the human's content edits observed-not-acted, no repair attempted).
8. **Gated holds:** Astroid-miner preregistered re-snapshot trigger NOT fired (head `45b4cba5` unchanged since 2026-11-29; no second external PR/issue; no resumed upstream commits). intake-16 P4 and the owed-rulings queue carried for the human.

## Corrections and escalation

- Standing-lane corrections owed: **none**; bookkeeping only.
- Non-mechanical items (T1 roster disposition, event-tag rate) are carried report items with open human dispositions already on record; no new Decision Brief owed this pass - nothing new was found that lacks one.

## Landing record

- Files touched: `Maintenance/entries/MAINT-208.md` (new); `Maintenance/MAINT_INDEX.md` (MAINT-208 row + recount line appended); `Maintenance/STATE.md` (Last-updated line + MAINT-208 update paragraph). One coherent commit naming the task and cascade scope (VS working-record surface only; no LF doctrine, no CogitoEngine/Astroid-miner file, no Parlay file).
- MAINT-145 landing guard: fetch, compose-from-fetched-strings, re-fetch-and-assert-identical immediately before push; post-push verification sweep in the entry record.

## Disclosures

- Non-independence: the run report and this entry are authored by the same line that ran the checks; disclosed.
- Event: (iii) harness defect - one `get_file_contents` file-vs-directory result-shape ambiguity aborted one fetch batch (MAINT-204/206/207 class, recurrence); worked around with content-array normalization; nothing landed from the aborted batch.
- Event: (i) candidate - the `Admin/Intake_Log.md` path probe missed before the log home was located at `Admin/ALogs/External_Intake_Protocol_Logs.md` per the owning protocol's own routing; no recurrence, no harness defect.