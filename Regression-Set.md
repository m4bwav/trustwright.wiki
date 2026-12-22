A fixed set of your own prompts that you run after a model or Claude Code release, to see what changed against the last run. It runs only when you type the command: no hook, schedule or workflow starts it.

## Write a set

A set is a folder under your data folder, with one folder per case:

<!-- outputs: skip (a list of files) -->
```text
~/.trustwright/regress/mine/evals/
  one-line-answer/
    prompt.md
    graders/
      names-it.md
```

`prompt.md` is what the model is asked. Each file in `graders/` is one thing the answer has to meet. The runner is Claude Code's own `claude plugin eval`; `claude plugin eval init --help` shows how to start a case, and [its documentation](https://code.claude.com/docs/en/plugin-evals) describes the graders. Prompts and results stay in this private folder.

## Run it

First without `--go`. Nothing runs; you see how many cases there are and what the last run of each model cost:

```sh
python scripts/trust.py regress run --set mine --model haiku
```

```text
set mine: 1 cases
  haiku: no earlier run, so the cost is not known
Nothing was run. Add --go to start.
```

Then the same command with `--go`. Each `--model` gets one run of the set.

- The first run in a folder asks whether you trust it. Answer once in a terminal, or add `-- --trust-plugin`.
- Anything after a bare `--` goes to `claude plugin eval` as typed, for example `-- --runs 1 --max-cost-usd 2`. Without `--runs` each case runs three times.
- The report is never uploaded: `--no-publish` is always passed.

Measured on Claude Code 2.1.345 with two one-line cases, one run each, on Haiku: 5 seconds and about a quarter of a cent. One such case was about 2 cents on Sonnet and about 5 on Opus. Cases that use tools or run long cost more.

## Compare two runs

`python scripts/trust.py regress list --set mine` prints one line per run, with an id. Before the first run it prints `no runs`.

`python scripts/trust.py regress diff --set mine` compares the last two runs of each model: the cases that got better or worse, and the change in cost and time. `--from ID --to ID` compares any two runs, for example two models.

A run that ended on an error, such as a usage limit, is shown as ended without a grade. It is not counted as a wrong answer: Claude Code scores such a run 0 without grading it, and before 0.5.0 `diff` called that a worse answer.

## What it writes

| Path under `regress/mine/` | What |
|---|---|
| `runs/<id>/` | the result of one run and its HTML report |
| `runs.jsonl` | one line per run ([Data format](Data-Format#regressrunsjsonl)) |
