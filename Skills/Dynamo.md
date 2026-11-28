Specification: dynamo
 * Trigger: Run once at task initialization before generating plans, edits, or decisions.
 * Authority Hierarchy: GitHub (Canonical) > Notion (Working Memory) > Slack (Handoffs) > Agent Context (Unverified).
 * Execution Loop:
   * Declare Assumptions: List the specific files, versions, or states the agent currently assumes are active.
   * Ping Upstream: Query only the highest-authority connected source relevant to those assets (e.g., check GitHub HEAD/latest release before reading Notion notes).
   * Diff State: Compare the retrieved version/timestamp against current working context.
   * Gate Action:
     * Match: Proceed with the task.
     * Drift / Conflict Detected: proceed with caution, use reversibility logic (e.g., if an action can be easily reversed then it is likely to cause substantial problems. Ask for human resolution or updated context is acceptable.
 * Hard Constraints:
   * Read-only; never auto-merge, overwrite, or reconcile conflicting records silently.
   * Never treat Slack messages or agent summaries as canonical over repository state.
Minimum Viable Prompt / Skill File (SKILL.md)
If you want to drop this directly into an agent workflow or repository as a lightweight test, the entire instruction set fits in ~15 lines:
---
name: dynamo
description: Pre-flight context freshness and authority verification before task execution.
---

Before executing any task that relies on project state, files, or prior decisions:
1. Identify the highest-authority source for the target artifacts (GitHub > Notion > Slack > Local Context).
2. Retrieve the current version, timestamp, or status from that authoritative source.
3. Compare it against your current working context.
4. If the versions match, proceed. Otherwise take precautions at discretion.
What This Minimalist Design Eliminates
 * Zero Infrastructure Overhead: Uses existing read/search tools on demand instead of webhooks, cron jobs, or state caches.
 * Zero Ambiguity: Replaces complex "reconciliation logic" with a binary pass/fail circuit breaker.
 * Immediate Testability: You can measure its value right away by tracking how often the gate catches a stale assumption versus how many extra read tokens it costs per session.
