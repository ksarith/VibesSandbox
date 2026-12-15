# MAINT-220 — Co-Author pass: rulings-owed register execution (Notion intake batch, Parlay confirmations, IG-2 link fix, verifier task)

**Date:** 2026-12-15. **Lane:** Co-Author seat (mandate, Architect/Auditor/Custodian functions), executing Ksarith's 2026-12-15 direction: proceed with the ChatGPT rulings-owed register items outside Decision Metrics; veto freedom granted; Decision Metrics explicitly held out (no vague rules; ON/X=2 and the Vibe veto unchanged; no calibration without runtime evidence). Non-independent, disclosed (T0 for anything touching own prior work).

Run header: 2026-12-15 (~06:00-15:00Z window, Chicago morning). Head reference: MAINT-219's shared daily snapshot used where stable (Parlay `7c0fd878`; VibesSandbox pre-landing `ad58eb01`), re-fetched live where a write depended on it. Live sources read this pass: Notion Fleet Agent Intake database (full SQL read), Parlay GOVERNANCE.md + Records/Decision_Log.md, Nexus ops/README.md + ops/automation, idea-generator-2 README.md, Nexus Outstanding.md, GitHub issues.

## Rulings-owed register execution (Notion Fleet Agent Intake, 26 flagged rows at pass start)

- **Routine batch (18 rows acknowledged, Ruling Owed cleared, Status untouched):** INTAKE-3, 5, 7, 8, 9, 10, 12, 19-29. Each row's Verification Notes gained a dated provenance line: routine acknowledgment only; verified findings stand as recorded; refuted findings (rows 3, 5, 8, 10 carry counts) stay outside the batch per the 2026-12-12 amendment; no terminal disposition; canonical records untouched.
- **INTAKE-1 (Parlay review): flag cleared with evidence.** VP-002 confirmed complete (Parlay Decision_Log Verification Passes: VP-002 at head 7bd239a2, 2026-11-25, PASS); UNK-007 split confirmed executed (PARLAY-012B, GOVERNANCE v0.7, Intake Log and Incident Candidates moved with IDs unchanged); contribution label confirmed to exist live. Residuals recorded: Decision-archive option C unruled; the record-layer label close in the Parlay log awaits Ksarith's one line.
- **INTAKE-2 (idea-generator-2): flag cleared, fix applied.** Live recheck confirmed the README CogitoEngine bullet still pointed at the profile URL; the proposed one-line fix was applied (commit `48947ad5`, reversible). Verified inventory accepted.
- **INTAKE-4 (review→Notion automation proposal): flag cleared.** Retained as historical proposal; superseded in substance by the operative ops/automation folder-runner design (since 2026-12-13) and the live intake database. Nothing enacted.
- **Flags held (5 rows):** INTAKE-6 (judgment findings, separate review), INTAKE-13 (awaits explicit accept/revise/reject), INTAKE-14 (dependency recheck recorded: directions import still pending per Nexus ops/README.md, substance partly superseded by operative ops/automation; retirement stays Ksarith's line per ratification item 10), INTAKE-17/18 (independent verifier authorized; candidate Gemini pending confirmation it took no part in either original check; 17 primary, 18 supplement per the 2026-12-03 ruling; verifier task opened at Nexus `coalition/workers/tasks/2026-12-15_intake-17-18-independent-verifier.md`, commit `326f06e2`).
- **Vetoes/corrections recorded against the ChatGPT register:** "UNK-007: review whether the split still provides enough benefit" is stale — the split was human-directed 2026-11-16 and landed (PARLAY-012B); only option C remains unruled. VP-002 "confirm completion" is confirmed rather than reopened (evidence above). ChatGPT's correction that INTAKE-35/36/44/45 are already Ruling Owed = No was verified true against the live database.

## Other actions

- Nexus Outstanding.md: struck the stale runtime-sync-window line (resolved by design 2026-12-13) and updated Nexus issue #2 with the 2026-12-14 AUTO-06 dedicated-slot retirement (both landed 2026-12-14, commits `1c5177e1` and issue update; separate late-12-14 Co-Author pass, recorded here for the trail).
- Not held / still owed: EIP checkpoint brief before 2026-12-20 (no automatic extension or lapse); MAINT_INDEX standing roll convention (authorized in principle 12-15, execution owed by the maintenance lane); public-archive rescan before any visibility decision; Self-Rule Metric waits for the classification trial; Astroid-miner Gate 5 resumption recorded as direction, execution to a dedicated session; INTAKE-13, INTAKE-14 retirement, INTAKE-6, and the true independent verifier remain with Ksarith/next channels.

## Entries recount

151 files MAINT-69..219 contiguous before this landing; 152 after (MAINT-220 added). Event: (none).
