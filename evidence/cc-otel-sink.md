# cc-otel-sink (Marcello00921/cc-otel-sink)

Metadata: created 2026-10-07, MIT, standard library only, single file `otel_sink.py`. Submitted by its author.

Run on 2026-12-23, Windows 11, Python 3.13, Claude Code 2.1.354 signed in with a subscription (no API key in the environment), cc-otel-sink at commit 31665b9.

1. Collector on a free port with a throwaway data directory:
   `OTEL_SINK_DIR=<tmp> OTEL_SINK_PORT=<free> python otel_sink.py --serve`
2. One headless Claude Code call with telemetry pointed at it. The env block went through `--settings`, because an `env` block in `~/.claude/settings.json` wins over shell variables:
   `claude -p "Reply with the single word: ok" --model haiku --max-turns 1 --settings '{"env": {"CLAUDE_CODE_ENABLE_TELEMETRY": "1", "OTEL_METRICS_EXPORTER": "otlp", "OTEL_LOGS_EXPORTER": "otlp", "OTEL_EXPORTER_OTLP_PROTOCOL": "http/json", "OTEL_EXPORTER_OTLP_ENDPOINT": "http://127.0.0.1:<free>", "OTEL_METRIC_EXPORT_INTERVAL": "2000", "OTEL_LOGS_EXPORT_INTERVAL": "1000"}}'`
   Result: rc 0, reply `ok`.
3. Files written: `<date>_logs.jsonl` with 2 bodies (`user_prompt`, `api_request`), `<date>_metrics.jsonl` with 2 bodies (`claude_code.session.count`, `claude_code.token.usage`, `claude_code.cost.usage`). The prompt text was not in either file.
4. `python otel_sink.py --summary` returned one session: `{"cost_usd": 0.00477635, "input": 2, "output": 4, "cache_read": 30795, "requests": 1}`.
5. Same call with no collector running and a `SessionStart` hook of `OTEL_SINK_PORT=<free> OTEL_SINK_DIR=<tmp> python otel_sink.py --ensure`: the hook started the collector, it stored the session's events (3 log and 2 metric bodies), and it was still listening after the session ended. The two variables have to be on the hook's command line: in this run Claude Code did not pass `OTEL_*` variables from its environment to the hook, so without them the hook uses the default port 14318.
6. Test suite (`python -m unittest`): 13 tests OK on Windows (Python 3.13). The project's CI runs it on Ubuntu, Windows, and macOS.

Not tested: traces (`OTEL_TRACES_EXPORTER` with the enhanced-telemetry beta), and the hook in an interactive session (step 5 was headless).
