# Waiting Is the Work: verdict ledger

Every verdict published on [waitingisthework.com](https://waitingisthework.com/track-record/),
frozen the first time it appears and never rewritten.

## Why this exists

The track-record page recomputes past verdicts with the current scoring function,
over a rolling 12-month window. That is the right way to measure the method, and
the wrong way to prove what was actually said. This ledger is the record of what
was said, and when.

## Files

- `verdicts.csv`: one row per (ticker, day). The `verdict` column holds the internal code (`strong_buy`, `buy`, `interesting`, `monitor`, `speculative`, `avoid`); the label readers see is in METHODOLOGY.md section 8. `date` is the evaluation date,
  `recorded` is the day the row entered this ledger. Rows are only ever added.
- `revisions.csv`: days where the site now shows a different verdict than the
  one frozen here, because a scoring change reached back in time. The ledger
  keeps the original; the difference is listed, not hidden.
- `stamps/<day>.verdicts.csv`, `.sha256`, `.ots`: the exact file as it stood
  that day, its SHA-256, and an [OpenTimestamps](https://opentimestamps.org)
  proof anchoring that hash in the Bitcoin blockchain.

## What is proven and what is not

A git commit date is set by whoever makes the commit, so it proves nothing on
its own. The `.ots` proof does: it shows the file existed no later than the
Bitcoin block it points to, and it can be checked without trusting this
repository, GitHub or the author.

```
pip install opentimestamps-client
ots verify stamps/2026-09-28.ots -f stamps/2026-09-28.verdicts.csv
```

The ledger started on 2026-09-28. Rows with an earlier `date` were first
stamped that day: for them the proof covers "no later than 2026-09-28", not the
evaluation date itself. From then on the gap between `date` and the stamp is at
most a few days.

A stamp shows when something was written, not that it was right. Whether the
verdicts were any good is what the track-record page measures.

## Methodology versions

`METHODOLOGY.md` is the version-controlled copy of the
[methodology page](https://waitingisthework.com/methodology/). Its first line is
the version and date (`v1.1 · 2026-11-19`); every change gets a dated entry in
`CHANGELOG.md` and a commit. Each released version is timestamped the same way
as the verdict files: `stamps/METHODOLOGY-v<X.Y>.sha256` holds the SHA-256 of
`METHODOLOGY.md` as released, and `stamps/METHODOLOGY-v<X.Y>.ots` the
OpenTimestamps proof anchoring it in Bitcoin.

A version is only released when the header carries a higher version number than
the last stamped one and `CHANGELOG.md` has an entry for it with a date and what
changed. Older versions are never deleted: they stay in the git history, each
under its own stamp.

```
ots verify stamps/METHODOLOGY-v1.1.ots -f METHODOLOGY.md
```

(Verify against the file as it stood in the commit that was stamped, e.g.
`git show a22924f:METHODOLOGY.md`, once a later version has replaced it.)

## Score-change observer

`score_changes.csv` lists every change of a company's GBL v3.1 score: no
selection, no examples. One row per (date, symbol): `score_prev`, `score_new`,
`delta_total`, `delta_fund` (criteria that do not look at price), `delta_price`
(price-based criteria), then `excess_21d`, `excess_63d`, `excess_126d`: the
return in percentage points above the equal-weight average of every company in
the tracker, in the stock's own currency, 21 / 63 / 126 trading days after the
first close following the evaluation.

It is an observer, not evidence. It states no signal and promises no return,
and it stays on the page when it shows nothing. `delta_price` is circular: the
price-based criteria rise after a price falls.

Rules, the same append-only spirit as `verdicts.csv`:

- A row already written is never rewritten. A later run that finds different
  numbers for the same (date, symbol) leaves the row as it is.
- An empty horizon cell means the horizon is not complete yet. When it is, the
  cell is filled once, and a filled cell is never changed. This is the only
  edit a row ever gets.
- Only changes between two evaluations by the same method are listed, so a
  change across a method version is left out; days on which more than 100
  companies were re-scored at once are left out as bulk re-scoring; and a day
  appears here only after the 30-day embargo, like the verdicts.
- `score_observer_summary.csv` holds one snapshot per calendar month (mean rank
  IC, top fifth minus bottom fifth, observations, minimum detectable IC), per
  measure and horizon. A month already written is not rewritten.

The pairing, the split of the change and the statistics are the ones
pre-registered in the score-change test, and the generator's tests include
"a written row does not change on a re-run". A mean IC below the minimum
detectable IC cannot be told apart from zero; the track-record page states
which side of it the latest snapshot is on. `score_changes.csv` is not
OpenTimestamps-stamped (its horizon cells are filled over time); its history is
in git.
