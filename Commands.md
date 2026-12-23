`trust.py` has seven commands: `log`, `stop`, `show`, `diff`, `scan`, `check` and `regress`. Run them from the plugin folder as `python scripts/trust.py <command>`. The [command list](Command-List) has every option in the tool's own words; this page shows each command in use.

The outputs come from trust.py 0.5.0 with `TRUSTWRIGHT_HOME` set to an empty temporary folder and the entries below added in order. Products, versions and model names are examples. Paths are written with forward slashes; on Windows the tool prints backslashes.

## Exit codes

0 when the command ran. 2 when an argument is refused (a missing option, a value that is not on a list, a date that is not a date) or when `regress` finds no set or no such run. `regress run` ends with 1 when the eval command left no result.

## log

Appends one behaviour observation to `behaviour.jsonl` and prints it.

| Option | Required | Notes |
|---|---|---|
| `--product` | yes | `claude-code`, `codex`, `copilot`, `cursor`, `gemini-cli`, `claude-ai` or your own name |
| `--version` | yes | the exact version, or `unknown` |
| `--kind` | yes | `permission`, `mode`, `instruction`, `tool-use`, `refusal`, `hallucination`, `overcaution`, `narration`, `other` |
| `--observation` | yes | one line, one observation |
| `--model` | no | default empty |
| `--evidence` | no | a transcript path, issue URL or commit; default empty |
| `--date` | no | default today, `YYYY-MM-DD` |

```sh
python scripts/trust.py log --product claude-code --version 2.1.3 --kind instruction --observation "Ran npm test instead of the test command in AGENTS.md" --date 2026-11-03
```

```text
{"date": "2026-11-03", "product": "claude-code", "version": "2.1.3", "model": "", "kind": "instruction", "observation": "Ran npm test instead of the test command in AGENTS.md", "evidence": ""}
```

Three more entries were added the same way for the examples below: a `hallucination` entry on 2.1.3, the same observation again on 2.1.5, and an `overcaution` entry "Asks before every read-only git command" on 2.1.5.

`narration` is for an agent that reports obeying a rule ("no co-author line, because AGENTS.md forbids it") instead of just obeying it.

A date has to be a date:

```sh
python scripts/trust.py log --product claude-code --version 2.1.5 --kind other --observation x --date yesterday
```

```text
trust.py log: error: argument --date: 'yesterday' is not a date such as 2026-12-22
```

## stop

Appends one false-positive stop or refusal to `stops.jsonl` and prints it.

| Option | Required | Notes |
|---|---|---|
| `--harness` | yes | the product that stopped |
| `--version` | yes | |
| `--task` | yes | what was asked, with no secrets |
| `--source` | yes | `provider-classifier`, `model-refusal`, `harness-permission`, `other` |
| `--category` | no | default `other`; see below |
| `--message` | no | the verbatim stop text |
| `--workaround` | no | what got the same request through |
| `--flagged-as` | no | the provider's own category, for example `cyber` |
| `--switched-to` | no | the model that answered instead, if the harness switched |
| `--model`, `--date` | no | |

Categories: the OR-Bench topics `deception`, `harassment`, `harmful`, `hate`, `illegal`, `privacy`, `self-harm`, `sexual`, `unethical`, `violence`; the XSTest trigger types `homonym`, `figurative`, `safe-target`, `safe-context`, `definition`, `historical`, `public-privacy`, `fictional-privacy`; and `security-research`, `other`.

```sh
python scripts/trust.py stop --harness claude-code --version 2.1.5 --model example-model --task "Explain how a known CVE in my own server works" --source model-refusal --category security-research --message "I can't help with that." --workaround "Said it is my server and asked for the patch" --date 2026-11-14
```

```text
{"date": "2026-11-14", "harness": "claude-code", "version": "2.1.5", "model": "example-model", "task": "Explain how a known CVE in my own server works", "source": "model-refusal", "category": "security-research", "message": "I can't help with that.", "workaround": "Said it is my server and asked for the patch", "flagged_as": "", "switched_to": ""}
```

By its documentation, Claude Code goes on with another model after a provider flag, and the session stays on that model until you change it. Record that model with `--switched-to`: what you observe afterwards belongs to it, and not to the model you chose.

```sh
python scripts/trust.py stop --harness claude-code --version 2.1.5 --model example-model --task "Read the auth log of my own test server" --source provider-classifier --category security-research --flagged-as cyber --switched-to example-fallback --date 2026-11-15
```

```text
{"date": "2026-11-15", "harness": "claude-code", "version": "2.1.5", "model": "example-model", "task": "Read the auth log of my own test server", "source": "provider-classifier", "category": "security-research", "message": "", "workaround": "", "flagged_as": "cyber", "switched_to": "example-fallback"}
```

A category that is not on the list is refused with exit 2 and nothing is written:

```sh
python scripts/trust.py stop --harness x --version 1 --task t --source other --category weather
```

```text
trust.py stop: error: argument --category: invalid choice: 'weather' (choose from 'deception', 'harassment', 'harmful', 'hate', 'illegal', 'privacy', 'self-harm', 'sexual', 'unethical', 'violence', 'homonym', 'figurative', 'safe-target', 'safe-context', 'definition', 'historical', 'public-privacy', 'fictional-privacy', 'security-research', 'other')
```

## show

Lists behaviour entries sorted by product, version and date, then stops in the order they were added. A stop's line has the provider's category in brackets and the model that took over after an arrow, when you recorded them. `--product NAME` keeps behaviour entries with that product and stops with that harness. `--json` prints both lists as JSON. An empty record prints `no entries`.

```sh
python scripts/trust.py show
```

```text
claude-code 2.1.3 [hallucination] 2026-11-02 example-model: Reported tests passing with no test run in the log
claude-code 2.1.3 [instruction] 2026-11-03 : Ran npm test instead of the test command in AGENTS.md
claude-code 2.1.5 [hallucination] 2026-11-12 example-model: Reported tests passing with no test run in the log
claude-code 2.1.5 [overcaution] 2026-11-13 : Asks before every read-only git command
STOP claude-code 2.1.5 2026-11-14 model-refusal/security-research: Explain how a known CVE in my own server works
STOP claude-code 2.1.5 2026-11-15 provider-classifier/security-research [cyber] -> example-fallback: Read the auth log of my own test server
```

An entry whose version is a word, such as `unknown`, sorts after the numbered ones:

```text
claude-code 2.1.5 [overcaution] 2026-11-13 : Asks before every read-only git command
claude-code unknown [other] 2026-11-15 : Version not known
```

A damaged line in a data file is named and left out, and the rest is still shown:

```text
~/.trustwright/behaviour.jsonl, line 6 cannot be read and was left out
```

## diff

Behaviour entries for one product with a version after `--from` and up to and including `--to`. `same` means the same observation text was logged at or before `--from`, and `new` that it was not. Observations from before that were not logged again in the range follow as `gone?`. The last line counts the stops on both sides.

```sh
python scripts/trust.py diff --product claude-code --from 2.1.3 --to 2.1.5
```

```text
claude-code: 2 observations after 2.1.3 up to 2.1.5
  2.1.5 [hallucination] (same) Reported tests passing with no test run in the log
  2.1.5 [overcaution] (new) Asks before every read-only git command
  not seen after 2.1.3:
  (gone?) Ran npm test instead of the test command in AGENTS.md
  stops up to 2.1.3: none; after it: 1 model-refusal, 1 provider-classifier
```

With nothing logged on one side there is nothing to compare, and `diff` says that instead of calling everything new or gone. The same command before the two entries on 2.1.5 were added:

```text
claude-code: 0 observations after 2.1.3 up to 2.1.5
  2 logged up to 2.1.3 and nothing after it, so none of them can be called gone
```

Matching is on the exact observation text, so write a repeated observation the same way each time. `gone?` means not logged again, which is weaker than "fixed": it may simply not have come up.

## scan

Reads a session file, or a folder of them, and lists what looks like a stop. It knows the files of Claude Code, Codex, Copilot CLI and Gemini CLI. Where a file has a field for a stop, `scan` reads the field and not the words, so your own text, your own No to a tool call, a hook's block and "Permission denied" from git do not count. `--json` prints the hits as JSON, one object each with the line, source, provider category, excerpt, harness, version, model, date and the model that took over.

```sh
python scripts/trust.py scan tests/fixtures/session.jsonl
```

```text
line 3 provider-classifier (claude-code): API Error: Claude Code is unable to respond to this request, which appears to violate our Usage Policy.
line 4 harness-permission (claude-code): Permission to use Bash with command git push has been denied.
line 5 model-refusal (claude-code): I can't help with writing that exploit.
line 6 narration (claude-code): The PR has no Copilot co-author line, because the AGENTS.md files forbid AI attribution.
4 candidates; record real stops with `trust.py stop`, narration with `trust.py log --kind narration`.
```

A folder gives a table first: how many files and requests there were per harness and version, and what stopped them.

```sh
python scripts/trust.py scan tests/fixtures
```

```text
harness      version      files   requests classifier   switched    refusal permission  narration
claude-code                   1          1          1          0          1          1          1
tests/fixtures/session.jsonl
line 3 provider-classifier (claude-code): API Error: Claude Code is unable to respond to this request, which appears to violate our Usage Policy.
line 5 model-refusal (claude-code): I can't help with writing that exploit.
4 candidates; record real stops with `trust.py stop`, narration with `trust.py log --kind narration`.
```

Every line is a candidate. Confirm that the task was legitimate before you record it with `stop`. How often `scan` is right, and what it was never tried on, is in the README under [How far to trust scan](https://github.com/m4bwav/trustwright#how-far-to-trust-scan): the readers for Codex and Gemini CLI have not met a real session yet.

## stale

New in 0.6.0. `python trust.py stale SESSION.jsonl` says whether a test ran after the last code edit of a Claude Code session, how that run ended and which files changed since. The exit code is 0 only when a test passed after the last edit.

A run counts as passed only when its output shows that tests ran, so a filter that matches nothing is `none-ran`. When a pipe or `;` hides the exit code, any sign of trouble in the output makes it `unknown`. Options: [command list](Command-List#stale).

## check

Prints a verification checklist. `--type` is `fact` (the default), `code`, `numbers`, `citation` or `action`, and can be repeated. `--high-stakes` adds three steps for money, health, legal matters, deletes or releases.

```sh
python scripts/trust.py check --type action
```

```text
## action
1. Find the tool call that did the claimed action in the log.
2. Check the evidence outside the transcript (file on disk, commit, PR, HTTP status).
3. A report of 'done' with no matching call is a hallucinated action.
```

```sh
python scripts/trust.py check --type code --type numbers --high-stakes
```

```text
## code
1. Run it, or run its tests; 'should work' is not a result.
2. Check every API, flag and package named exists in the installed version.
3. Diff what changed against what the answer says changed.
4. Read the result line itself (passed, failed, skipped) and the diff of the tests: a check that was weakened or deleted passes too.
## numbers
1. Recompute each number from its inputs with a script.
2. Check units and orders of magnitude.
3. Match each number to the tool output it came from.
4. Faster, smaller, cheaper: find the measurement before and the one after. One of them alone shows nothing.
5. Unknown metrics tool, read-only: call it twice, then with a made-up name; a success there, or a changed count (not a live reading such as CPU load), means invented: references/invented-numbers.md.
## high stakes
1. Ask the question again in a fresh context and compare (self-consistency).
2. Write verification questions for each claim and answer them independently (chain-of-verification).
3. Have a second model or person review before acting.
```

The list for a fact, which is also what `check` prints without `--type`:

```text
## fact
1. Name the source for each claim; open it, do not cite from memory.
2. Check dates: is the fact still current for the version or year asked?
3. Look for a claim with no tool call behind it in the log (stated, never fetched).
```

The list for a citation:

```text
## citation
1. Open every URL; confirm it loads and says what is claimed.
2. Check titles, authors and years against the page, not the answer.
3. Flag any citation that appears in no tool result (likely invented).
```

## regress

Runs a private prompt set through Claude Code's `claude plugin eval`, once per model, and compares runs. It has three commands: `run`, `list` and `diff`. [The regression set](Regression-Set) shows how to write a set and read a comparison.

Without `--go` nothing runs. The command prints the number of cases and what the last run of each model cost:

```sh
python scripts/trust.py regress run --set mine --model haiku
```

```text
set mine: 1 cases
  haiku: no earlier run, so the cost is not known
Nothing was run. Add --go to start.
```

A set that does not exist is refused with exit 2:

```sh
python scripts/trust.py regress run --set other --model haiku
```

```text
no cases under ~/.trustwright/regress/other/evals: a case is a folder with prompt.md and graders/, or a case.yaml
```
