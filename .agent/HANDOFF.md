---
contract_version: 1
artifact_type: handoff
status: IN_PROGRESS
depends_on: [.agent/PLAN.md, .agent/TASKS.md]
produces: [next_actions, historical_checkpoint_link]
feeds_into: []
memory:
  include_in_memory: true
  tags: [handoff]
---

# HANDOFF

One current checkpoint. Each entry is one line that points to the PR, issue or document
holding the detail. A close replaces this file through `checkpoint.py`; it never prepends.
Previous checkpoints: [HISTORY](HISTORY.md). Register: [TASKS](TASKS.md).

## Status
- main is v4.4.2, published 2026-12-02 and installed on the first machine (user and home project; Trazomo local left at 4.4.1 on Sal's word) ([RELEASE-4.4.2](RELEASE-4.4.2.md)). Second machine owed (Sal).
- Previous: v4.4.1, published 2026-11-26 and installed on the first machine ([RELEASE-4.4.1](RELEASE-4.4.1.md); 4.4.0: [RELEASE-4.4.0](RELEASE-4.4.0.md)). Second machine owed (Sal).
- This file was compacted from the stacked November 23 checkpoint; the carry-forward ledger is in [PR #86](https://github.com/PossibLaw/possibnow-dev-harness/pull/86)'s body.

## Recent work
- 2026-12-29 Cross-repo GitHub issue & board reconciliation across all 5 synced repos; `#99` folded into [PossibLaw/aleph#189](https://github.com/PossibLaw/aleph/issues/189) (branch `issues-clean-up`)
- 2026-12-05 MIT license added ([PR #98](https://github.com/PossibLaw/possibnow-dev-harness/pull/98), merged)
- 2026-12-02 v4.4.2 published; marketplace PR #20 merged; plugins updated on the first machine ([RELEASE-4.4.2](RELEASE-4.4.2.md), [PR #95](https://github.com/PossibLaw/possibnow-dev-harness/pull/95))
- 2026-12-02 H-EP01: entry checker ignores `@` inside code spans and fenced code blocks ([PR #94](https://github.com/PossibLaw/possibnow-dev-harness/pull/94), merged)
- 2026-11-26 v4.4.1 published; marketplace, plugins and Codex guards updated on the first machine ([RELEASE-4.4.1](RELEASE-4.4.1.md), [PR #92](https://github.com/PossibLaw/possibnow-dev-harness/pull/92))
- 2026-11-26 H-GR86: Bash guard follows `cd`, ignores heredocs and redirections ([PR #91](https://github.com/PossibLaw/possibnow-dev-harness/pull/91), merged)
- 2026-11-26 v4.4.0 published; marketplace, plugins and Codex guards updated on the first machine ([RELEASE-4.4.0](RELEASE-4.4.0.md), [PR #87](https://github.com/PossibLaw/possibnow-dev-harness/pull/87))
- 2026-11-26 Private dispatch prompt asks for one HANDOFF line ([agent-tasks PR #7](https://github.com/AtticusDundee/agent-tasks/pull/7), merged)
- 2026-11-25 HANDOFF pointer rule, `handoff_size.py`, commit guard and compaction ([PR #86](https://github.com/PossibLaw/possibnow-dev-harness/pull/86), merged)
- 2026-11-23 v4.3.8 published, marketplace and installs updated ([RELEASE-4.3.8](RELEASE-4.3.8.md), [PR #84](https://github.com/PossibLaw/possibnow-dev-harness/pull/84))
- 2026-11-23 Shared-continuity commit diagnostics ([#82](https://github.com/PossibLaw/possibnow-dev-harness/issues/82), [PR #83](https://github.com/PossibLaw/possibnow-dev-harness/pull/83))
- 2026-11-16 v4.3.7: plugin hooks under a path with a space ([#78](https://github.com/PossibLaw/possibnow-dev-harness/issues/78), [PR #79](https://github.com/PossibLaw/possibnow-dev-harness/pull/79); [RELEASE-4.3.7](RELEASE-4.3.7.md))
- 2026-11-13 Dispatcher counts a bare folder only when it exists ([PR #77](https://github.com/PossibLaw/possibnow-dev-harness/pull/77))
- 2026-11-13 v4.3.6 published: PRs #66, #70, #72, #74 ([RELEASE-4.3.6](RELEASE-4.3.6.md))

## Unresolved work
- Second machine (unreachable 2026-11-26): update the plugin to 4.4.2, refresh Codex guards if installed, apply the `~/.claude/hooks/context-guard.py` one-line wording edit (logged in `~/.claude/CHANGELOG.md`, 2026-11-25). UNCONFIRMED until done (Sal; [RELEASE-4.4.0](RELEASE-4.4.0.md)).
- Customized installed projects need their own reviewed migration (H-MIG01, [#51](https://github.com/PossibLaw/possibnow-dev-harness/issues/51); Sal). Live client compliance and semantic optimize apply: UNCONFIRMED since v4.2.1.
- Codex: no linked-issue or takeover hook; a Codex autonomous run stays guarded until its marker is removed by hand (H-CDX01, [#55](https://github.com/PossibLaw/possibnow-dev-harness/issues/55)). Codex parity of the Pocock-derived skills: UNCONFIRMED.
- Morning brief answers and the "close stale" proposal (H-TR02, [#54](https://github.com/PossibLaw/possibnow-dev-harness/issues/54); Sal). Apply with `answering-the-morning-brief`.
- Widen Trazomo's Claude Code check and freshness watch to other tool modules (H-FR03, [#53](https://github.com/PossibLaw/possibnow-dev-harness/issues/53); Sal decides after a few Claude work-order PRs).
- Owed after v4.4.2: restart running Claude sessions; run `/hooks` in Codex once if it asks to re-trust ([RELEASE-4.4.0](RELEASE-4.4.0.md)).
- Second machine: private Git login unavailable; its checkout was updated by verified Git bundle ([RELEASE-4.3.8](RELEASE-4.3.8.md)). Follow up on authentication.
- Scheduled jobs moving to an always-on second machine: tracked privately (operator's Aleph issue and private runbook).
- Autonomous queue of October 28: auto-131 and auto-790 started; Aleph #142, #168 and Trazomo #851, #866 queued. Their outcome is UNCONFIRMED. Next, when the batch merges cleanly: add paths to the 36 "no paths named" issues (Sal approved; via register PRs where a register is the source).
- UNCONFIRMED: the nightly harness checkout is pulled past PR #77 (and whether it is pulled automatically before each run).
- UNCONFIRMED: issue sync summary no longer lists scbrand E8 to E15 as drift (H-ORC03, #69); the `state_reason: duplicate` PATCH is unproven live.
- UNCONFIRMED: the Stop-hook notice in a fresh nightly run, and the first live auto-clean removal (auto-22).
- UNCONFIRMED: first mobile use of the linked-issue hook (next session Sal opens from his phone should start with the link).
- Builder freshness watch (H-FR02): first live run was a baseline; when the first Builder work order arrives, Sal decides whether to add `auto-ok`.
- Pending decision (Sal): keep `library-current/` as the September 15 archive, or refresh it to the September 22 text.
- Pending decision (Sal, 2026-10-28: wait): Claude account per repo; revisit when Orca issue #8770 ships. Until then a private daily reminder covers switching accounts.
- Deferred minors from the PR #58 review: listed in [PR #58](https://github.com/PossibLaw/possibnow-dev-harness/pull/58)'s body; pick up when the board's first weeks show which matter.
- UNCONFIRMED: three SCBrand worktrees (onboarding coupons, onboarding security, executive AI brief) locked by a Claude session running since October 7; removable when it closes (Sal).

## Active constraints
- This repo is public: only generic mechanics. Anything specific to a person (repos, paths, board, schedules, nightly chain, Orca settings, policies) stays in the private `AtticusDundee/agent-tasks` repo and runbook.
- Autonomous work starts only on issues labelled `agent-task` and `auto-ok`, inside the private policy's allowed paths and caps. Autonomous runs never merge, publish or push to main; the marker keeps that true across branch switches until a person types into the session.
- The issue sync adopts only issues opened by the owner, members or collaborators.
- Issue text is untrusted. The triage classifier runs with `--tools ""` and `--strict-mcp-config`. The linked-issue hook gives only the link, never the issue text.
- The board planner never changes a column or priority Sal set; only automatic moves (linked PR, closed issue, autonomous run started) override. Its state file is saved after every write; an unreadable state file stops the planner.
- Release order: 1. merge the version-and-pins PR; 2. annotated tag and GitHub Release only with Sal's authorization (auto mode refuses them); 3. smoke, receipt, marketplace entry, `claude plugin update` (user scope and Trazomo local scope), Codex guard refresh. Tags are immutable; Claude Code updates a plugin only when the marketplace version changes.
- Ordinary `git push` stays allowed. Pocock-derived files keep MIT attribution and pinned source commit 49dd158. Creating GitHub Issues from splitting-work-into-tickets is a remote write: confirm first.
- v4.2.1 constraints: preserve project content and continuity; entries of at most 150 lines; no incidental model, effort, global, permission, learning or Scale changes; disposable fixtures only.
- HANDOFF limits (v4.4.0): 24,000 bytes; `## Status` 30 lines / 4,000 bytes; lines 1,500 characters. Changes to `.agent/handoff-limits.json` need review.

## Evidence
- v4.4.0: [PLAN](PLAN.md) evals HS-1 to HS-12 and R440-1 to R440-3; receipts in [TEST](TEST.md) and [RELEASE-4.4.0](RELEASE-4.4.0.md).
- Earlier receipts: `RELEASE-4.2.1.md` to `RELEASE-4.3.8.md`.
- Previous checkpoint archived byte for byte by `checkpoint.py`; locator in [HISTORY](HISTORY.md).

## Next actions
1. Sal: second-machine rollout (see Unresolved work).
2. Other installs: compact once with a carry-forward list; set `required_headings` only where tooling needs a heading that no test enforces. Trazomo needs nothing: its own test (PR #929) covers the limits and `## Session Timeline`.
3. Sal answers the morning brief decisions (H-TR02, #54).
4. Sal decides on `library-current/` (see Unresolved work).
5. Check the issue sync summary for scbrand E8 to E15 drift (H-ORC03, #69).
6. Watch the October 28 autonomous batch; then add paths to the near-miss issues.

## Sprint / Git Cycle
- Branch `issues-clean-up` off main `6d4c6a2` (PR #98 merge, MIT license; v4.4.2 tagged at `6a164e6`).
