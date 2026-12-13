# MAINT-213 — Fleet organizer nineteenth pass: folder-runner reconciliation + organizer raised-bar duties

**Date:** 2026-12-13. **Lane:** AUTO-07 organizer pass, Vibe Co-Author seat Organizer lane; non-independent, one agent's view.

## Direction review

- Ksarith's chat direction this pass: the AUTO-01/02 runtime-adoption solution is an automation that runs the entire `ops/automation` folder; and a question — does the organizer role capture all its duties, and how can the bar be raised?
- Runtime verified live via scheduled_tasks (now present in this seat's toolset — superseding the 2026-12-07 no-access finding, board Blocked line corrected): the daily task "Fleet daily repo rotation (CRC v2)" (02:00 CT, prompt updated at the runtime 2026-12-12 ~21:40 CT) now prompts the session to run the whole `ops/automation/` folder. Effect: the folder's repo text is operative, not a mirror; the AUTO-01/02 v2.1 runtime-adoption items (carried since 12-07) are dissolved by design. First-run evidence: VS MAINT-211's same-day consolidated run; residual owed = one unambiguous scheduled run observed producing its landings (organizer heartbeat duty).
- Nexus commits since board head `11d57b16`, all observed-not-acted: EIP v0.9 outline draft + first item-review pilot (`ba2153f7`/`ac3bb2e7` — the board's top suggestion, adopted), `archive/HISTORY.md` started (`f78e84af` — Historian suggestion, adopted), INTAKE-46 registered/verified 13/0 (`d3d82ed4`), Agent-of-Light indexed (`d86c2c88`), Decision Metrics doc edits (`ebe3ee61`/`fe93a2d5`). Adopted suggestion rows retired from the board per rule 5.

## Work (all additive, small, reversible; veto window open)

- `coalition/workers/organizer.md`: raised-bar duties addendum — runtime heartbeat verification, ops/automation reconciliation under the folder-runner model (same-session recording, per the directory's rule 4), dated next-touch schedule on the board, suggestion-adoption tracking, post-push verification + no-redo discipline, a small standing metric set (backlog size, event/abort rate, board age, runtime heartbeat, suggestion adoption), and seat-replaceability (the board is the handoff artifact).
- `ops/automation/README.md`: the folder-runner change recorded same-session per the directory's rule 4 (a runtime prompt-model change without a same-session repo record is a drift finding; this pass both repairs the existing drift and states the rule's new weight).
- `coalition/BOARD.md`: nineteenth-pass refresh — bottleneck #1 resolved (residual heartbeat check), owed runtime-adoption items folded, scheduled_tasks Blocked line corrected, next-touch schedule added, adopted suggestions retired, 12-13 commits observed-not-acted.
- `Outstanding.md`: the two AUTO-01/02 runtime-adoption rows marked resolved-by-design with the residual check; last-reviewed stamp.

## Landing record

- Files touched: Nexus `coalition/workers/organizer.md`, `ops/automation/README.md`, `coalition/BOARD.md`, `Outstanding.md`; VibesSandbox `Maintenance/entries/MAINT-213.md` (new), `Maintenance/MAINT_INDEX.md` (row + recount), `Maintenance/STATE.md` — this VS landing, one coherent commit (MAINT-145 guard).
- Entries recount (X10): `Maintenance/entries/` live at claim time: 144 files, MAINT-69..212, contiguous (min 69, max-min+1 = count); 145 after this landing.
- Next IDs: MAINT-214 / Intake Log entry (no intake artifact created this pass).

## Disclosures

- Non-independence: the same line ran the checks, authored the role addendum, and wrote this entry; disclosed. The organizer.md addendum is self-authored duties for the seat that authored it — the circularity is disclosed and the veto window is open, per the Co-Author Mandate's own disclosure pattern.
- Event: (iii) harness defects — `get_commit` argument name (`ref` vs `sha`) rejected once, corrected in-session; known `get_file_contents` result-shape class worked around. Nothing lost.
