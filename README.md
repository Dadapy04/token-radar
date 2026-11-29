# token-radar-01 — Build the best token launch radar

Entry for the make.fun bounty "Build the best token launch radar" ($1,325 total;
1st $1,000, 2nd–5th $50, 6th–10th $25). Deadline 14 Dec 2026 17:00 WIB.

## What it is

A dashboard that ranks every protocol DefiLlama tracks which still has no token
(and is not a wrapped/staked product of one that trades) by what its launch
would be worth, with a detail view per protocol and a farm plan for each.

- `main.ts` — Node 22 entrypoint: reads the sealed DefiLlama snapshot and
  writes `out/` (dashboard, `board.json`, `dossier.json`, screenshots).
- `lib/model.ts` — ranking model ("radar-2"): implied value per protocol.
- `vendor/makefun-board.ts` — kit vendor file (board/dossier builder).
- `dashboard/` — static page (board + detail view + filter), renders with no
  network.
- `out/board.json` — 200-row board, the whole watchlist covered, each row with
  an implied value and farm steps.
- `out/dossier.json` — dossier as `buildDossier` writes it (what the judge reads).
- `screenshots/` — the 3 required screenshots (board, detail, filtered).

## Status

Round 2 (built 17 Nov, 81.6% authorship) is the submitted final entry.
This repo is published for review toward a possible round-3 improvement
(resubmission allowed: max 10 total, 5/day; the last submission before the
deadline is final). The 14 Nov entry (33.2% authorship) was dropped.
