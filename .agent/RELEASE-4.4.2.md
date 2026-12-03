# Release v4.4.2 — the entry checker ignores code spans and fenced code blocks

Status: version and pins prepared (branch `release/4.4.2`); not yet tagged or published.
Payload: PR #94 (H-EP01): `scripts/entry_policy.py` no longer reads `@` text inside
Markdown code spans or fenced code blocks as an eager import; a bare `@path` in prose
is still rejected.

## Pre-tag validation
- R442-1: installer tests pointed at 4.4.2 failed first (8 failed, 12 passed), then
  passed after the pin bump (20 passed).
- R442-2: full suite 584 passed, 5 skipped; verify-pack DONE; `claude plugin validate .`
  passed. CI `verify` result is on the release PR.

## Publication (pending Sal)
Tag the release PR merge commit, publish the GitHub Release, then record here: tag
object, peeled commit, public bootstrap smoke, marketplace PR, plugin updates. No guard
script changed, so no Codex guard refresh is needed (`entry_policy.py` is an installer
and pack-verification tool).
