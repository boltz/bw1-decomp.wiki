# Shared-header findings

A working record of the study of the hard shared headers in `openblack/bw1-decomp`, measured at
upstream commit `c0bfdfc36`. One row per finding, including the tests that failed.

**[Read the table](Header-findings)**

These are notes from a fork, not project documentation. Nothing here has been reviewed upstream.

| File | What it is |
|---|---|
| [findings.csv](findings.csv) | The table. One row per finding. |
| [findings.jsonl](findings.jsonl) | The same rows, one JSON object per line. |
| [Header-findings](Header-findings) | The same rows as a page. |
| [build.py](build.py) | Holds the rows and writes the files above plus `findings.db`. |

## Columns

`id`, `date`, `topic`, `headers`, `finding`, `status`, `versions`, `evidence`, `checked_by`, `limits`,
`next_step`, `base_commit`, `ledger_ref`.

`status` says how far a finding got: `confirmed`, `rejected` (with the test that rejected it in
`evidence`), `withdrawn`, `open`, or a short phrase where none of those fits. `limits` says what the
finding does not show. Evidence paths starting `results/`, `pch-research/`, `peer/` or `study/` are
local working folders and are not published; they are kept so a result can be traced.
`ledger_ref` names an entry in a local research ledger covering the same work.

## Search it locally

```sh
git clone https://github.com/boltz/bw1-decomp.wiki.git && cd bw1-decomp.wiki
python build.py                      # writes findings.db (SQLite, with a full-text table)
sqlite3 findings.db "select id,status,finding from findings where headers like '%BlackPCH.h%'"
sqlite3 findings.db "select id,status,substr(finding,1,90) from findings where id in (select rowid from findings_fts where findings_fts match 'CreateFakeCreature')"
```

Or without the script: `sqlite3 findings.db ".mode csv" ".import findings.csv findings"`.
