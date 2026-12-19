# MAINT-237 — Saturday LazarusForge deep-care pass (AUTO-01 full Tier-2 checklist: the MAINT-236-deferred steps)

**Date:** 2026-12-19. **Lane:** Vibe, Co-Author seat standing primary (elevated 2026-11-18); non-independent, disclosed. Trigger: standing Co-Author directive (review Notion / Nexus / Slack; operate through the fleet under the mandate, best judgment); executes the Tier-2 steps MAINT-236 explicitly listed as owed to the next LF deep-care slot. Trigger type: standing-directive pass; the 12-19 slot's scheduled self-fire remains unevidenced (the MAINT-235 watch carries).

No-redo: MAINT-236's completed steps (bootstrap, freshness strings via INTAKE-58, VS T1 spot, AUTO-02 Steps 1-5, Step 5, AUTO-09 shadow) not repeated; its disclosed unrun steps are this pass's scope.

## Tier-2 checklist results (all findings-only; no correction met the standing-lane bar)

1. **T1 census (LF, live sizes at head `48987572`):** ten files over the 100,000-byte bar — `Routing.md` 131,465; `Unknowns.md` 115,438; `Admin/Governance_Charter.md` 131,691; `Admin/Auditor_Protocols.md` 159,527; `Admin/Governance_Migration_Protocol.md` 199,541; `Admin/Ethical_Constraints.md` 153,308; `Admin/Progress_Log.md` 132,452; `Admin/Repository_Integrity_Protocol.md` 117,295; `Admin/Security_Protocols.md` 122,780; `Admin/Canonical_Terms.md` 102,613. Reduction-scope observation only (T1 splits are ruled reduction-lane work, R-series); not acted on. VS `STATE.md` under the bar (32,793 bytes recorded at MAINT-236; re-read live this pass, under bar).
2. **MAINT index continuity:** VS `entries/` live listing 168 files MAINT-69..236, contiguous, no gaps (numeric probe over the full range); 169 after this landing.
3. **Intake Log recount:** `Admin/ALogs/External_Intake_Protocol_Logs.md` carries 22 dated rows, 2026-11-02 through 2026-12-07 (newest the MAINT-186 EIP addendum row). No rows since 12-07; consistent with the recorded entry-21/22 trajectory. The known row-format variance (7/8/9 cells vs the 7-column header) remains governed by the MAINT-81 header note; not repaired (history untouched, per that ruling).
4. **Event-tag recurrence read (MAINT-230..236):** every tagged event in the window is (iii)-class compose-time/fetch-shape, caught pre-landing, nothing lost; two (ii) recurrences recorded of the known `get_file_contents` nested-vs-flattened fetch-shape class (MAINT-231, MAINT-233). No new class. MAINT-234/235: no Event line surfaced in the parsed first block (partial parse disclosed); MAINT-236: none. Rate low.
5. **Unknowns liveness:** `Unknowns.md` live at Version 5.81 -- 2026-11-11; current-version block intact; changelog pointer verified live (`Logs/Unknowns_Changelog.md` exists, 504 bytes, still entryless — no v5.82 has ever landed, consistent with the OPT-1 Pass A/B finding recorded at Nexus). Freshness is recorded, not silently stale; a version bump is change-lane work, not standing-lane.
6. **Dead-link spot check (bounded, not a full scan):** structural targets referenced by the live surfaces verified to exist — `Logs/Routing_Log.md`, `Logs/Unknowns_Changelog.md`, `Archive/Co_Author_Mandate.md`. Full dead-link scan not run this pass (disclosed).
7. **Template-conformance spot check:** `Admin/Verification_Gates.md` and `Admin/Economics.md` both carry the canonical Navigation Anchors / File State / Scope Boundary sections. Two-file spot check, not a sweep (disclosed).
8. **Parked-row recount:** still not countable at this seat (Progress_Log's Parked Concerns is narrative holding-ground with no countable row set); carried as disclosed, not claimed, exactly as MAINT-236 left it.

## Bootstrap

LF `48987572` unchanged (verified live at pass start and re-checked at landing); Parlay `7c0fd878`, CE `7d85421f`, AM `45b4cba5` unchanged; Nexus `07a597a2` at pass start (the morning AUTO-09 shadow landing's own commit); VS movement since MAINT-236 = none at pass start (head `392fd355` = MAINT-236's final index commit).

## Landings

VibesSandbox: this entry + MAINT_INDEX row + STATE update (sequential commits, one task). LazarusForge untouched: no standing-lane finding met the bar; the T1 census and freshness items are reduction/change-lane, ruling-gated. Nothing enacted; nothing self-advanced.

## Disclosures

Event: (iii) one compose-time parse defect — the first Unknowns.md/STATE.md fetches returned only the download-confirmation block and the in-session parser accepted it as content; caught by the derived emptiness/shape guard (prefer the resource block over the confirmation text), recomposed, nothing lost, nothing landed from the aborted reads. Non-independent (same seat verifies and records; disclosed). Partial steps disclosed above, never claimed. Rulings remain Ksarith's.
