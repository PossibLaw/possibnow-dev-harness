# Published release verification — v4.4.2

Published: 2026-12-03T04:12:49Z, normal GitHub Release (not draft/prerelease),
merged, tagged and published by the agent on Sal's word ("Merge 95, then tag"; 1A).
Release: https://github.com/PossibLaw/possibnow-dev-harness/releases/tag/v4.4.2
Annotated tag object: `cf1c6cece77198d34dc124f6eb20a5cb8f6cf84f`.
Peeled commit: `6a164e61b44a07eb85c798e9db0f8a207f5bd09d`, PR #95 merge; CI `verify`
passed on that commit before tagging.
Payload: PR #94 (H-EP01): the entry checker ignores `@` inside Markdown code spans and
fenced code blocks; a bare `@path` in prose is still rejected.
Marketplace: PossibLaw/PossibLaw-Plugins PR #20 merged (`108da15`); entry is 4.4.2.

## Pre-tag validation
- R442-1: installer tests pointed at 4.4.2 failed first (8 failed, 12 passed), then
  passed after the pin bump (20 passed).
- R442-2: 584 passed, 5 skipped; verify-pack DONE; `claude plugin validate .` passed;
  CI `verify` passed on PRs #94 and #95 and on the #95 merge commit.

## Public bootstrap smoke (R442-3)
Downloaded the v4.4.2 bootstrap; byte-identical to the tag. SHA-256:
`469b7b2f6fd73fc5b44998a985026590ef865fafbc92fd3866be93dfa8159f52`.
Disposable repository with customized AGENTS, CLAUDE, HANDOFF and .gitignore: all
four preserved byte for byte; 109 created files, 2 pending customized entries;
VERSION.json reports 4.4.2, the peeled commit above, source_dirty false. A repeat
installation changed no bytes or mtimes (114 files). The installed
`tools/entry_policy.py` accepts `` `@scope/package` `` in a code span and refuses a bare
`@README`.

## Installed rollout (first machine)
- Marketplace refreshed; user scope and project scope at the home folder updated 4.4.1 →
  4.4.2. All 200 installed plugin files match the tag byte for byte (plugin and hook
  manifests and `entry_policy.py` included).
- Not updated: the Trazomo local registration stays at 4.4.1 (Sal: don't touch Trazomo
  yet); older worktree-local registrations are unchanged, as in earlier rollouts.
- Restart running Claude sessions to load 4.4.2.

## Follow-ups
- Second machine: plugin update to 4.4.2 owed with the earlier 4.4.0/4.4.1 items (Sal).
- No guard script changed, so no Codex guard refresh is needed.
