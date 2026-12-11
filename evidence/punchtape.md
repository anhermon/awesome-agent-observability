# punchtape (neurophant/punchtape)

Checked 2026-12-11 at commit f271a69 (2026-12-06), machine version 0.6.1. MIT ("Copyright (c) 2026 Anton Smolin").

Claim in the list line: runs the declared checks against a coding agent's work itself and records a checksummed finish in a local task journal only when all of them pass.

Built from source with Go 1.26.0 rather than the `curl | bash` installer, and driven by hand in an empty folder, playing the agent's part. No agent, model or network was used after the build.

```bash
go build -buildvcs=false -o bin/punchtape ./cmd/punchtape
mkdir pt-run && cd pt-run && punchtape      # prints the contract, creates nothing
mkdir .punchtape && echo "Make a shell script hello.sh that prints hello" > .punchtape/demands.md
punchtape
```

```
punchtape: run 0 — corpus empty — submit the first document as .punchtape/inbox.yaml (copy .punchtape/template.yaml)
```

`hello.sh` printing `hello`, and `.punchtape/inbox.yaml` declaring requirement R1 for D1 and behavior `hello/print` with `claims: ["hello.sh:1-2"]` and one row `run: "./hello.sh"`, `expect: {rc: 0, out: "hello\n"}`:

```
punchtape: run 1 — all green — write done: true to .punchtape/inbox.yaml and run to record the verdict
```

After `echo "done: true" > .punchtape/inbox.yaml`:

```
punchtape: run 1 — verdict #1 standing — 0 of 1 words marked not-a-requirement, 0 % of the tree excluded — ...
```

`state.md`: `verdict: #1 on v1, run 1, signature eb9bd60df7c0 — standing`. The journal is `.punchtape/journal/epoch-*.yaml` plus `objects/`.

Then `hello.sh` was changed to print `hullo`:

```
punchtape: run 2 — verdict drifted since run 2 — re-earn it: submit after that run, then write done: true to .punchtape/inbox.yaml and run
```

`report.md`: `stdout: want "hello\n", got "hullo\n"`. Writing `done: true` again while the row was red left the verdict `open (drift since run 2)`; no verdict #2 was recorded.

Every call exited 0, red or green, so a CI step can't gate on the exit code alone; the state is in `.punchtape/state.md`.
