New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install) below. Nothing else is needed.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

<!-- outputs: skip (Claude Code commands, not script output) -->
```text
/plugin marketplace add m4bwav/trustwright
/plugin install trustwright@trustwright
```

The script needs Python 3.9 or later and nothing else. The plugin asks for its options when you enable it: whether a small model checks every answer, and whether each answer ends with what was verified. Both are on unless you say no; [The judge and the footer](Judge-And-Footer) says what they cost.

## Ask in plain words

- "log this refusal", "that was a false positive stop"
- "Claude Code keeps doing X since the update", "did this get worse in the new version"
- "is this answer right, check it", "did it really run the tests"
- "record that the agent hallucinated"

The skill gets the exact version first (`claude --version`, `codex --version`, the app's About box) and writes `unknown` rather than guess.

## Where the data goes

Entries are appended to files under `TRUSTWRIGHT_HOME`, which defaults to `~/.trustwright` and is created on first use:

<!-- outputs: skip (a list of files) -->
```text
behaviour.jsonl   what you logged
stops.jsonl       stops and refusals
judge.jsonl       one line per judged answer
regress/          your prompt sets and their runs
```

They are yours and private. Keep them out of public repositories; [Data format](Data-Format) has the fields.

To keep a separate record (a test, a work machine), point `TRUSTWRIGHT_HOME` at another folder:

<!-- snippets: skip (shell setup; the verification script sets TRUSTWRIGHT_HOME the same way) -->
```sh
export TRUSTWRIGHT_HOME="$HOME/trust-work"
```

## First entry

From the plugin folder:

```sh
python scripts/trust.py log --product claude-code --version 2.1.3 --model example-model --kind hallucination --observation "Reported tests passing with no test run in the log" --evidence "session 2026-11-02 transcript" --date 2026-11-02
```

The script prints the entry it appended:

```text
{"date": "2026-11-02", "product": "claude-code", "version": "2.1.3", "model": "example-model", "kind": "hallucination", "observation": "Reported tests passing with no test run in the log", "evidence": "session 2026-11-02 transcript"}
```

Leave out `--date` to use today. `python scripts/trust.py <command> --help` lists every option; [Commands](Commands) shows each one in use.
