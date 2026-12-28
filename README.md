# crucible

Your evals are green. Production is still unreliable. The gap is the failures you watched happen and never turned into tests.

crucible takes real agent traces from production failures and turns them into eval cases — minimal reproducing inputs with assertions. The same failure can't ship twice because it's now in your regression suite.

## The idea

```
prod failure trace
      │
      ├─ cluster with similar failures
      │
      ├─ distill to minimal repro input
      │
      └─ generate eval case + assertion
              │
              └─ regression gate on next deploy
```

The clustering step is what makes this practical. You typically have hundreds of failures but only a handful of distinct root causes. Jaccard similarity over tool call sequences groups them, then you distill one representative case per cluster instead of one per failure.

## Usage

```bash
pip install "git+https://github.com/devsoniclk/crucible.git"
# note: the package and CLI are named `postmortem`

# ingest a failure trace
postmortem add examples/traces/failing_trace.jsonl --label "tool-loop"

# build eval suite from labeled traces
postmortem build --out examples/suite

# run suite against your agent
postmortem run examples/suite --agent my_agent.py

# find patterns in unlabeled traces
postmortem cluster examples/traces
```

## Trace format

```json
{"id": "trace-1", "messages": [
  {"role": "user", "content": "List files in /tmp"},
  {"role": "assistant", "content": null, "tool_calls": [{"name": "list_files", "args": {"path": "/tmp"}}]},
  {"role": "tool", "content": "Error: permission denied"}
], "outcome": "error", "metadata": {"model": "gpt-4o", "tokens": 150}}
```

Accepts JSONL, OpenTelemetry spans, and LangChain trace format.

## Eval case output

```yaml
id: case-trace-1
label: tool-loop-on-empty-result
input:
  messages:
    - role: user
      content: 'List files in /tmp'
assertions:
  - type: not_contains
    expected: 'Error: permission denied'
  - type: tool_called
    expected: 'list_files'
```

## Python API

```python
from postmortem import from_trace, run_suite

case = from_trace("trace.jsonl")
case.to_yaml("suite/case.yaml")  # create suite/ first

# my_agent must be a callable accepting (messages, **context), returning
# a string or a dict with "output" and optional "tool_calls".
report = run_suite("suite/", agent=my_agent)
assert report.total > 0 and report.failed == 0
assert report.no_regressions
```

The runner saves previous results in `suite/.results.json`. On a first run,
there are no previous passes to regress from, so `no_regressions` can be true
even when cases fail. Use the total and failed counts as an additional gate
when you require a nonempty, passing suite.

## License

MIT
