---
title: STATE.md Held-Queue Line Worksheet (candidate labels for confirmation)
date: 2026-12-05
prepared_by: Claude (non-independent; labels are candidates, not decisions)
source: ksarith/VibesSandbox Maintenance/STATE.md on main at MAINT-175 (83,995 B); section "Held queue (awaiting human ruling; as recorded at MAINT-68)", lines 70-113 (0-indexed), 39 non-blank lines, 48,528 B
status: Worksheet. Nothing in any repository was changed. Labels use the Living / Retired notation from the Three Fates draft and are based only on the first ~200 characters of each line (full text read only for the lines marked *).
---

# How to use this

Two reviewers (the owner, and one independent agent) label each row **blind** from the live file, then compare. Record every disagreement. Where a candidate is "Retire", the line is copied **verbatim** to `Maintenance/STATE_History.md` (the MAINT-152 precedent) and replaced here by a pointer. "Carry" means keep a one-line live summary even if the detail moves. Any row marked **Confirm** must be settled by the owner before it can move.

# A. Short open items and standing constraints (about 0.3 KB)

| Line | Bytes | Item | Candidate | Note |
|---|---|---|---|---|
| 73 | 41 | AP F1/F2/F3; AP three-phase disposition* | Living | Bare open-item bullets with no resolution text |
| 74 | 23 | Checker investigation* | Living | Same |
| 75 | 34 | MAINT-67 Part B mandate question* | Living | Same |
| 76 | 227 | Astroid-miner re-snapshot trigger (MAINT-71) | Living (standing constraint) | Registered trigger; automations check it weekly |

# B. Lines recorded as executed (about 0.7 KB)

| Line | Bytes | Item | Candidate | Note |
|---|---|---|---|---|
| 70 | 307 | MAINT-65 ratification + F1-F8 ruling lines | Retire | "ruled and executed 2026-11-08" |
| 71 | 226 | GOV-007 repair | Retire | "executed 2026-11-08 (MAINT-82)" |
| 72 | 185 | Unknowns pointer repairs | Retire | "executed 2026-11-08 (MAINT-82)" |

# C. Records of 11-07 to 11-10 intakes and rulings (about 11.8 KB)

| Line | Bytes | MAINT | Item | Candidate | Note |
|---|---|---|---|---|---|
| 77 | 983 | 72 | Rule 5 verification state, tranche-1 | Confirm | State record; tranche-2 verifier was an open gap |
| 78 | 653 | 76 | Intake 16 review, dispositions "executed in part"* | Living | P2 deferred, P4 held, monitoring home owed |
| 79 | 449 | 77 | Intake 17 review, triage "executed in part"* | Living | Meta-work-to-fixes ratio check "still owed" |
| 80 | 874 | 80 | Event tag convention (enacted) | Confirm | May be the only in-force statement of a convention; retire only if its home is elsewhere |
| 81 | 661 | 78 | Intake 18 dispositions ruled (MAINT-81) | Retire | Ruled; landing helper adopted. Confirm helper is recorded elsewhere |
| 82 | 467 | 81 | Batch repairs landed | Retire | "all LANDED" |
| 83 | 767 | 81 | Rules 8+10 F1-F8 redraft delivered (MAINT-83) | Confirm | Likely resolved by line 70's ratification; verify |
| 84 | 1,514 | 85 | MAINT-85 executed (ratified 2026-11-08) | Retire | "executed" |
| 85 | 989 | 86 | Handshake addendum proposal (MAINT-86) | Confirm | Proposal deposited; no resolution visible in first 200 chars |
| 86 | 903 | 87 | Decision-target Brief (MAINT-87) | Confirm | Brief; resolution not visible |
| 87 | 1,253 | 88 | Quick-close ruling worksheet (MAINT-88) | Confirm | Likely executed at MAINT-90; verify |
| 88 | 1,222 | 89 | Owed-rulings register proposal (MAINT-89) | Confirm | Proposal; resolution not visible |
| 89 | 1,111 | 90 | MAINT-90 ruling-set execution | Retire | "ruling-set execution" with his verbatim direction |

# D. Campaign 4 adversarial sweep (about 35.5 KB, 42% of the file)

The kickoff line (90*, 1,199 B, MAINT-91) says the sweep is "findings-only per PKC-020, nothing enacted," names the tracker (`Archive/Audits/CAMPAIGN4_KICKOFF_2026-11-10_ADVERSARIAL_SWEEP_ADMIN.md`), and ends "Awaiting his rulings on the AP/EC findings; no disposition executed." The sweep's per-file findings are deposited in LF `Admin/AAudits/CAMPAIGN4_AUDIT_nn_*.md`, so the STATE lines duplicate deposited content.

| Lines | MAINT | Audit and file | Bytes | Candidate |
|---|---|---|---|---|
| 90 | 91 | Kickoff + AUDIT_01 (Auditor_Protocols), AUDIT_02 (Ethical_Constraints)* | 1,199 | Carry (one-line summary: tracker location, scope, rulings status) |
| 91 | 92 | AUDIT_03 Governance_Charter | 1,568 | Retire |
| 92 | 93 | AUDIT_04 Verification_Gates | 1,253 | Retire |
| 93 | 94 | AUDIT_05 File_Template | 1,494 | Retire |
| 94 | 95 | AUDIT_06 Canonical_Terms | 2,117 | Retire |
| 96 | 96 | AUDIT_07 (inferred from "prior session's AUDIT_07 push result was lost") | 2,406 | Retire |
| 98 | 97 | AUDIT_08 Safety_Protocols | 1,918 | Retire |
| 100 | 98 | AUDIT_09 Repository_Integrity_Protocol | 2,625 | Retire |
| 102 | 99 | AUDIT_10 Governance_Migration_Protocol | 2,091 | Retire |
| 103 | 100 | AUDIT_11 Autonomy_Divergence_Protocol | 2,160 | Retire |
| 104 | 101 | AUDIT_12 Forge_Audit_Kit | 2,762 | Retire |
| 105 | 102 | AUDIT_13 Engineer_Protocols | 1,878 | Retire |
| 107 | 103 | AUDIT_14 External_Intake_Protocol | 1,737 | Retire |
| 109 | 104 | AUDIT_15 INTEGRITY_SWEEP_PROMPT | 2,488 | Retire |
| 110 | 105 | AUDIT_16 PROBE_INVOCATION | 2,190 | Retire |
| 111 | 106 | AUDIT_17 BATTERY_SEED | 2,063 | Retire |
| 112 | 107 | AUDIT_18 Resolution_Methodology | 1,676 | Retire |
| 113 | 108 | AUDIT_19 Operational_Conventions (latest recorded)* | 1,905 | Carry (keep as the live resume-point record unless the owner says the sweep is closed) |

**Important:** retiring these lines loses no data only if (a) they are copied verbatim to history and (b) the deposited `CAMPAIGN4_AUDIT_nn` files exist in LF. The open question is not storage but status: the kickoff says findings were "awaiting his rulings." STATE does not show whether those rulings were made, or whether the sweep resumed after MAINT-108. The carry line should say so plainly instead of implying closure. **Confirm with the owner:** is Campaign 4 complete, paused, or active, and which rulings are still owed?

# Totals (candidates only)

| Group | Bytes | Candidate |
|---|---|---|
| A. Open items and standing constraints (73-76) | 325 | Keep |
| B. Recorded as executed (70-72) | 718 | Retire |
| C. Retire-candidates (81, 82, 84, 89) | 3,753 | Retire after confirmation |
| C. Confirm-before-moving (77, 80, 83, 85-88) | 6,991 | Owner decides |
| C. Keep (78, 79) | 1,102 | Living |
| D. Campaign 4 retire (16 lines) | 32,426 | Retire |
| D. Campaign 4 carry (90, 113) | 3,104 | Carry as one-line summaries |

If every Retire row is confirmed, the held-queue section drops from about 48.5 KB to roughly 5 to 12 KB, depending on how many Confirm rows the owner moves (about 4.5 KB if all move, about 11.5 KB if none do).

# Verification before any landing

1. Verbatim copy to `STATE_History.md` with a diff showing zero change.
2. Pointer line per rolled group, naming MAINT range and history file.
3. Bootstrap recount of heads and counts still passes after the roll.
4. One commit, existing landing guard, post-push byte-exact sweep.
5. Correct the stale section heading by dated note, not by rewriting the original.
