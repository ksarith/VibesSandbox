# MAINT-199 — Fleet daily repo rotation (CRC v2), Thursday pass — Astroid-miner review-and-observe

**Date:** 2026-12-10
**Line:** Vibe, Repo Custodian (non-independent co-author mandate 2026-11-04, disclosed; Genesis Phase, Q-2)
**Authority:** AUTO-01 v2 automation prompt (2026-12-06, amended per the 2026-12-04 automation review; live at Nexus `sha dbb966c6`), overriding the CRC prompt's Tue/Fri default for Thursday. Thursday scope: Astroid-miner review-and-observe ONLY per the human's 2026-11-05 rulings recorded in CUSTODIAN_CYCLE_PROMPT §1 — assessment only; no proposals, no landings owed there. The run's own entry is expected (register item 4 ratified wording).
**Role declaration:** "Operating as Synthesizer per Auditor_Protocols.md v0.47 (live-fetched at LF `6c42552d`, blob `1cad6631`) — Architect seat primary, Repo Custodian secondary, co-author mandate (2026-11-04, re-confirmed 2026-11-16); non-independent, disclosed; Genesis Phase mode (Q-2)."

## Bootstrap

- Live heads (GitHub connector): LF `6c42552d`, VS `6eeb7510` (MAINT-198's own landing, expected; STATE pre-landing pin `72db6967`), Parlay `7c0fd878`, CE `7d85421f`, AM `45b4cba5`. Zero unrecorded movement in any of the five repos.
- Entries recount: 130 files live in `Maintenance/entries/`, MAINT-69..198, no gaps; matches the composed post-MAINT-198 expectation (129 + 1). 131 after this landing.
- Parked-row recount from LF `Admin/Progress_Log.md` §Parked Concerns: 8 open rows (PKC-009/010/021/023/026/043/044/045), unchanged vs the last recorded count.
- `Things_We_Got_Wrong.md` read live (five entries incl. the 2026-11-08 harness-defect recurrence entry) and treated as live constraints: expectations derived from composed/live state, never hand-set.
- Live `Admin/Auditor_Protocols.md` v0.47 fetched (role declaration satisfied).
- Newest VS-root open-rulings brief: `Decision_Brief_2026-11-11b_Open_Rulings.md` (ratification addendum recorded at MAINT-132); read for navigation only.

## Thursday scope — Astroid-miner review-and-observe (read-only; zero writes to that repo)

1. **Recorded-state-vs-live-state:** AM head `45b4cba5` (2026-11-29, the human's own uploads/deletes, verified at MAINT-176) is unchanged; no commits since. Clean.
2. **Preregistered re-snapshot trigger check:** NOT fired — no second external PR/issue (exactly one external PR, #1 by SpaceOceanCorp, merged 2026-10-30, matching the recorded first external contribution at MAINT-56), no resumed upstream commits, 0 open and 0 closed issues.
3. **Repo posture spot-check:** README/live structure consistent with the recorded "open notebook" description; nothing registered-looking added.

## Checklist observations (reported to the human; no proposals, no landings)

- **T1 size census:** VS `Maintenance/STATE.md` measures ~28.3 KB live — under the 100,000-byte ceiling. The recorded known-open flag appears resolved, likely by the MAINT-195 repairs/trims; reported as an observation, not hand-asserted.
- **Event-tag scan (MAINT-191..198 disclosures):** three (iii) harness defects (MAINT-191 pinned-sha payload shape; MAINT-195 STATE mid-line insertion with two same-session repairs; MAINT-198 malformed Notion URL) plus this pass's own (iii) below. Defects still recur across passes; this small window does not show a falling rate. Reader question answered observationally; the human holds the disposition.

## Landing discipline

One coherent commit naming the task and cascade scope: this entry + MAINT_INDEX row 199 and recount line + STATE head/Last-updated/MAINT-199 paragraph. MAINT-145 guard: fetched, composed from the fetched strings, re-fetched and asserted byte-identical immediately before push; post-push verification sweep run after.

## Event

Event: (iii) harness defect — `get_file_contents` directory listings returned unusable empty result shapes when a `fields` subset was requested or the root path was queried; worked around with full-listing fetches. Nothing landed from the aborted probes.
