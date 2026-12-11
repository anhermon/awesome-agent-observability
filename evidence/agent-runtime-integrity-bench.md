# agent-runtime-integrity-bench (tonydzi/agent-runtime-integrity-bench)

Checked 2026-12-11 at commit c1eb592 (2026-12-04). MIT ("Copyright (c) 2026 Palo Alto AI Research Lab").

Claim in the list line: breaks the four session-memory backends of the openai-agents SDK on purpose (redelivered batches, 200 concurrent appends, close and write-after-close races) and reports pass or fail per check as dated JSON, offline and without an API key.

Box: Linux x86_64, Python 3.13.18. No API key set, no model used.

```bash
python3 -m venv venv && venv/bin/pip install -r requirements-full.txt
# installed: openai-agents 0.27.0, aiosqlite 0.22.1, SQLAlchemy 2.1.10
venv/bin/python selftest.py
venv/bin/python run_bench.py --json report.json
```

```
SELFTEST OK: 4 checks held on good store; 16 defects/errors caught across 8 mutants
```

`run_bench.py` took 7 seconds (the README says about 3 minutes) and exited 1, which the README documents as "violations found". Summary lines:

```
VIOL ARIB-REPLAY-001    [sqlite] redelivered batch (same logical message) is visible exactly once
VIOL ARIB-REPLAY-001    [async-sqlite] ...
VIOL ARIB-REPLAY-001    [advanced-sqlite] ...
VIOL ARIB-REPLAY-001    [sqlalchemy] ...
OK   ARIB-CONC-001      [sqlite] 200 concurrent appends -> 200 visible items, 0 lost, 0 duplicated
OK   ARIB-CONC-002      [sqlite] close() is idempotent under concurrency: two concurrent close() never raise
OK   ARIB-CONC-003      [sqlite] a write after close() is refused loudly (exception), never silently committed or dropped
(same three OK lines for async-sqlite and advanced-sqlite; CONC-001 OK for sqlalchemy)
N/A  ARIB-CONC-002      [sqlalchemy] ...
N/A  ARIB-CONC-003      [sqlalchemy] ...
```

The two N/A rows carry a reason in `report.json`: "SQLAlchemySession has no callable close()".

`report.json` has `run_date`, `environment` (Python, platform, openai-agents, aiosqlite and sqlalchemy versions) and one finding per check and backend. Its verdict counts on openai-agents 0.27.0 are the same as the repo's own `results/2026-10-09-openai-agents-0.23.1.json`: 4 violated, 10 held, 2 not applicable. The replay violation is still present four minor versions later.

The selftest needs to run from the repo root (`python -I selftest.py` fails with `No module named 'bench'`).
