# notes/feat-country-filter

Archival branch for the `feat/country-region-filter` work that became PR #131.

**Not for code review — this branch is orphan, no parent history.**

## Contents

| File | Size | Purpose |
|------|------|---------|
| `letsfg_plan_for_review.md` | 5 KB | Plan v2 (locked design after first codex critique) |
| `codex_prompt.txt` | 3 KB | Initial 9-question consult prompt for codex |
| `codex_review_prompt.txt` | 3 KB | 8-question adversarial review prompt that produced plan v2 → v3 |
| `codex_out.txt` | 39 B | Truncated codex output (early hang) |
| `codex_impl.log` | 1.3 MB | Full transcript of codex implementing v3 in workspace-write mode |
| `letsfg_full.json` | 385 KB | Raw full-mode search result for BSB→SDU 2026-05-24 (200 offers, all sources) |
| `letsfg_err.log` | 0 B | Empty placeholder |

## How to use on another machine

```bash
git clone https://github.com/mneves75/LetsFG ~/dev/LetsFG
cd ~/dev/LetsFG
git fetch origin notes/feat-country-filter
git checkout notes/feat-country-filter -- .
git checkout feat/country-region-filter
```

## Why orphan?

Keeps these ~1.7 MB of design artifacts versioned and shareable across machines without:
- Polluting the feature branch's diff (PR reviewers don't see them)
- Carrying the full LetsFG source history into a notes-only branch

## Related

- Feature branch: `feat/country-region-filter`
- Upstream PR: https://github.com/LetsFG/LetsFG/pull/131
