# Traigent (Traigent/Traigent)

Checked 2026-12-11: `traigent` 0.35.0 from PyPI (`pip install "traigent[recommended]"`), the same version as the repo's `pyproject.toml` at commit b072efb. The LICENSE file is AGPL-3.0, and `COMMERCIAL-LICENSE.md` offers a separate commercial license.

Claim in the list line: runs model and parameter configurations of an agent on your eval dataset and reports accuracy, and cost where it can be measured, for each configuration.

Box: Linux x86_64, Python 3.12. No provider or Traigent API key set; `offline=True`.

No model was used. The function under test is deterministic, so every accuracy number below can be checked by hand: it changes a word's case (`lower`, `upper`, `title`) and optionally appends `!`, on a four-row dataset whose expected outputs are all lower case. Cost per call is reported with `traigent.with_usage(...)` ($0.001, or $0.003 for `title`).

```python
@traigent.optimize(eval_dataset="data.jsonl", objectives=["accuracy", "cost"],
                   scoring_function=exact,
                   configuration_space={"case": ["lower", "upper", "title"], "suffix": ["", "!"]},
                   offline=True)
def normalise(word: str):
    cfg = traigent.get_config()
    out = getattr(word, cfg["case"])() + cfg["suffix"]
    return traigent.with_usage(out, total_cost=price, input_tokens=5, output_tokens=2)

await normalise.optimize(algorithm="grid", max_trials=6, random_seed=1)
```

```
│  #   │  case  │ suffix  │ accuracy  │   cost    │ examples  │
│ ★  1 │ lower  │         │  100.0%   │ $0.00400  │    4/4    │
│    2 │ lower  │    !    │   0.0%    │ $0.00400  │    4/4    │
│    3 │ upper  │         │   0.0%    │ $0.00400  │    4/4    │
│    4 │ upper  │    !    │   0.0%    │ $0.00400  │    4/4    │
│    5 │ title  │         │   0.0%    │ $0.01200  │    4/4    │
│    6 │ title  │    !    │   0.0%    │ $0.01200  │    4/4    │
```

That is the right answer for every configuration.

Two things a first-time user will hit:

- With `with_usage`, the scoring function receives a dict (`{'text': 'paris', '__traigent_meta__': {...}}`), not the returned string. A plain `output == expected` scorer then scores every trial 0.0% and the "best" pick is arbitrary. The table above is after unwrapping `output["text"]` in the scorer.
- With `cost` as an objective and no reported cost, the run stops with `CostTrackingRequiredError` ("An unpriced call is not recorded as $0, because the optimizer would rank it cheapest") and prints "No measured winner". That matches "cost where it can be measured".

The repo's `walkthrough/mock/` examples need no key, but their scorers return a fixed per-model accuracy in mock mode (`get_mock_accuracy`), so they show the flow, not measured accuracy.
