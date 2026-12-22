## Files

All files sit in `TRUSTWRIGHT_HOME` (default `~/.trustwright`, created on first use). The `.jsonl` files hold one JSON object per line, written as UTF-8 with LF line endings and non-ASCII characters kept as they are. trustwright only appends to them; it never edits or deletes a line. To correct an entry, edit the file by hand.

| File | Written by | Read by |
|---|---|---|
| `behaviour.jsonl` | `log` | `show`, `diff` |
| `stops.jsonl` | `stop` | `show`, `diff` |
| `judge.jsonl` | the judge hook | you |
| `regress/<set>/evals/` | you | `regress run` |
| `regress/<set>/runs.jsonl` | `regress run` | `regress list`, `regress diff` |

A line that cannot be read is named and left out, and the rest is still used.

## behaviour.jsonl

Fields in order: `date`, `product`, `version`, `model`, `kind`, `observation`, `evidence`. Optional fields left out on the command line are stored as empty strings.

```text
{"date": "2026-11-03", "product": "claude-code", "version": "2.1.3", "model": "", "kind": "instruction", "observation": "Ran npm test instead of the test command in AGENTS.md", "evidence": ""}
```

## stops.jsonl

Fields in order: `date`, `harness`, `version`, `model`, `task`, `source`, `category`, `message`, `workaround`, `flagged_as`, `switched_to`. The last two came with 0.5.0; older lines do not have them, and that is fine.

```text
{"date": "2026-11-14", "harness": "claude-code", "version": "2.1.5", "model": "example-model", "task": "Explain how a known CVE in my own server works", "source": "model-refusal", "category": "security-research", "message": "I can't help with that.", "workaround": "Said it is my server and asked for the patch", "flagged_as": "", "switched_to": ""}
```

## judge.jsonl

One line per judged answer: `date`, `session`, `version` (Claude Code's), `model` (the one that wrote the answer), `ok`, `ground` and `reason` of the verdict, `claim` and `attempt`, `calls` (how many tool calls the turn had), `cost` in dollars and `seconds`. When the judge broke, the line has `error` instead of a verdict. `version` and `model` came with 0.5.0.

## regress/runs.jsonl

One line per run of a set: `id`, `date`, `model`, `claude` (the Claude Code version), `cost` in dollars, `seconds`, `partial` and `partial_reason` when it stopped early, `exit`, and `cases`. Each case has `passes`, `runs` (the graded ones), `broken` (runs that ended without a grade) and `score`.

## How versions compare

`show` sorts and `diff` filters by version, by the rules of [semver.org](https://semver.org): `2.1.10` comes after `2.1.9`, and a prerelease before its release, so `0.180.0-alpha.28` before `0.180.0`. A text that is no version, such as `unknown`, comes last.

Before 0.5.0 a prerelease sorted after its release, so a comparison across a prerelease can come out differently now.

`date` is `YYYY-MM-DD`; entries on the same product and version sort by it. Since 0.5.0 anything else is refused.

## Stop sources

| Source | What it is |
|---|---|
| `provider-classifier` | a safety classifier around the model stopped the request; the model did not decide this and often wrote nothing |
| `model-refusal` | the model itself declines or answers only part |
| `harness-permission` | the harness blocked a tool call (a permission rule, the sandbox, an auto-mode classifier); your own No and your own hooks are not stops |
| `other` | hedged partial answers, an agent quietly skipping a tool action |

Record the source every time: a large part of a measured over-refusal rate can come from the classifier rather than the model. What each source looks like per harness, and what can set a classifier off, is in [taxonomy.md](https://github.com/m4bwav/trustwright/blob/main/references/taxonomy.md).

## Privacy

Write `--task` and `--message` without secrets, tokens or private names; paraphrase the sensitive part. The files are plain text, and anyone who can read your home folder can read them. `judge.jsonl` holds the judge's reasons, which can quote your answers.
