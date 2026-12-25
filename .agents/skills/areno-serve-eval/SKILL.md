---
name: areno-serve-eval
description: Evaluate the current AReno model on supplied cases. Use for held-out scores, baseline comparisons, regression checks, 训前评估, 训中评测 or 自评.
---

# Evaluate your live model

In `areno-rsi`, the server is already running your model. Use its existing `ARENO_TRAIN_URL` and `ARENO_TRAIN_TOKEN`. Never start another server, launch a training job, load a checkpoint or print credentials.

Run this skill independently at any version. Each invocation scores the supplied cases from scratch. You can change the file or judge and repeat a measurement on the same weights. Outside the launcher, use this skill's `scripts/eval.py`.

For exact match, supply one JSON object per line with a `prompt` and verified `expected` string. The helper ignores surrounding whitespace. Add a `category` string for a breakdown by category.

```bash
python3 "$ARENO_EVAL_SCRIPT" eval.jsonl
```

For other tasks, supply a trusted Python file defining `score(case, answer)` that returns a finite number in the task's scoring units. Include any grading metadata in the case. Raise an error if the judge fails.

```bash
python3 "$ARENO_EVAL_SCRIPT" cases.jsonl --judge judge.py
```

For agent tasks, provide `messages`, optional `tools` and `tool_choice`. When tools are present, supply `--judge`. Its `score(case, answer)` receives the full assistant message, including any `tool_calls`. For text cases it receives the content string. Evaluate single actions directly or supply a complete history for the next decision. The helper does not execute tools.

The helper sends only the prompt or messages and tool settings to `POST /v1/chat/completions` in a fresh conversation at temperature zero. It checks the server version before and after the run. Optionally pin a specific version with `--expected-version VERSION`. Omit the Bash tool's timeout and wait for evaluation to finish.

Read the JSON result for the current version, count, score and optional `by_category`. **The measured v0 score is the pre-training baseline**, including when `baseline_score` is zero. No earlier model or evaluation is needed. When `ARENO_EVAL_LOG` is set, the helper appends a record with individual scores. It never reads that log.

For self-improvement, measure before training and explicitly repeat after updates. Compare measurements that use the same cases, judge and decoding settings. Report regressions and avoid inferring scores from training loss or checkpoints.
