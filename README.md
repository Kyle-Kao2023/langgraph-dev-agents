# Multi-agent development kit

A LangGraph experiment in turning a written task into a proposed code change and checking it against a project specification. The trading example uses synthetic data so the evaluation step can be inspected without exchange credentials.

## Run the evaluation example

Use a fresh Python environment. From the repository root, run the two scripts below. This path does not call a language model.

```bash
python -m pip install pandas PyYAML
python scripts/backtest.py --pair ETHUSDT --tf 15m
python scripts/run_gate.py
```

The [generator](scripts/backtest.py) writes a summary to `artifacts/backtest/latest.json` and individual observations to `artifacts/backtest/trade_log.csv`. The [evaluation script](scripts/run_gate.py) compares the summary with [ProjectSpec.yaml](specs/ProjectSpec.yaml) and exits with status 1 if a check fails.

A failed check is a possible outcome of this example. The generator samples random returns. ETHUSDT and 15m label the run, and the 70% win-rate threshold is a test input. No historical prices or realized strategy returns enter this calculation.

## How the agent workflow works

The [graph](graph/app.py) sends a plan to a code generator, passes its output to an executor and evaluates the result. A failed evaluation routes the task back to the generator.

| Stage | Model configuration |
| --- | --- |
| Planning | The OpenAI client reads `planner_llm`, set to `gpt-5`. |
| Code generation | The default `cheap-first` policy starts with `claude-3-haiku-20240307`. If the response lacks the expected file or code fields, the Anthropic client retries with `dev_llm`, set to `claude-4-sonnet`. |
| Document retrieval | The [knowledge base script](scripts/build_knowledge_base.py) sketches a MiniLM-L6-v2 embedding index with FAISS. The embedding and indexing calls are commented out. |

These model IDs reflect the repository configuration. Check provider access and model availability before a paid run.

## Explore the CLI

```bash
python -m pip install -r requirements.txt
python cli/vibe.py --help
```

Review the [executor](executors/cursor_client.py) before running generated changes in a disposable checkout. Configure provider credentials locally using [the environment example](.env.example). The [CLI](cli/vibe.py) currently sets a recursion limit of three steps, which can stop the four-stage graph before evaluation.
