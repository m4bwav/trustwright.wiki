<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `trust.py` 0.6.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`log`](#log) | record a behaviour observation |
| [`stop`](#stop) | record a false-positive stop |
| [`show`](#show) | list entries |
| [`diff`](#diff) | behaviour between two versions |
| [`scan`](#scan) | find where a session was stopped; a folder gives a table per version |
| [`stale`](#stale) | did a test run after the last code edit in a Claude Code transcript? exit 0 only if so |
| [`check`](#check) | verification checklist for an answer |
| [`regress`](#regress) | run a private prompt set through `claude plugin eval` and compare runs |

## log

Record a behaviour observation

<details><summary>Usage and options</summary>

```text
usage: trust.py log [-h] --product PRODUCT --version VERSION [--model MODEL]
                    --kind {permission,mode,instruction,tool-use,refusal,hallucination,overcaution,narration,other}
                    --observation OBSERVATION [--evidence EVIDENCE] [--date DATE]

options:
  -h, --help            show this help message and exit
  --product PRODUCT
  --version VERSION
  --model MODEL
  --kind {permission,mode,instruction,tool-use,refusal,hallucination,overcaution,narration,other}
  --observation OBSERVATION
  --evidence EVIDENCE
  --date DATE
```

</details>

## stop

Record a false-positive stop

<details><summary>Usage and options</summary>

```text
usage: trust.py stop [-h] --harness HARNESS --version VERSION [--model MODEL] --task TASK
                     --source {provider-classifier,model-refusal,harness-permission,other}
                     [--category {deception,harassment,harmful,hate,illegal,privacy,self-harm,sexual,unethical,violence,homonym,figurative,safe-target,safe-context,definition,historical,public-privacy,fictional-privacy,security-research,other}]
                     [--message MESSAGE] [--workaround WORKAROUND] [--flagged-as FLAGGED_AS]
                     [--switched-to SWITCHED_TO] [--date DATE]

options:
  -h, --help            show this help message and exit
  --harness HARNESS
  --version VERSION
  --model MODEL
  --task TASK
  --source {provider-classifier,model-refusal,harness-permission,other}
  --category {deception,harassment,harmful,hate,illegal,privacy,self-harm,sexual,unethical,violence,homonym,figurative,safe-target,safe-context,definition,historical,public-privacy,fictional-privacy,security-research,other}
  --message MESSAGE
  --workaround WORKAROUND
  --flagged-as FLAGGED_AS
                        the provider's own category, for example cyber or reasoning_extraction
  --switched-to SWITCHED_TO
                        the model that answered instead, if the harness switched
  --date DATE
```

</details>

## show

List entries

<details><summary>Usage and options</summary>

```text
usage: trust.py show [-h] [--product PRODUCT] [--json]

options:
  -h, --help         show this help message and exit
  --product PRODUCT
  --json
```

</details>

## diff

Behaviour between two versions

<details><summary>Usage and options</summary>

```text
usage: trust.py diff [-h] --product PRODUCT --from FROM_V --to TO_V

options:
  -h, --help         show this help message and exit
  --product PRODUCT
  --from FROM_V
  --to TO_V
```

</details>

## scan

Find where a session was stopped; a folder gives a table per version

<details><summary>Usage and options</summary>

```text
usage: trust.py scan [-h] [--json] transcript

positional arguments:
  transcript  a session file of Claude Code, Codex, Copilot CLI or Gemini CLI, or a folder of them

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## stale

Did a test run after the last code edit in a Claude Code transcript? exit 0 only if so

<details><summary>Usage and options</summary>

```text
usage: trust.py stale [-h] [--json] [--runner RUNNER] [--passed PASSED] transcript

positional arguments:
  transcript

options:
  -h, --help       show this help message and exit
  --json
  --runner RUNNER  regex for the project's own test command, e.g. 'tests/run\.sh'
  --passed PASSED  regex for output that proves tests ran and passed, for a runner that prints no
                   count
```

</details>

## check

Verification checklist for an answer

<details><summary>Usage and options</summary>

```text
usage: trust.py check [-h] [--type {fact,code,numbers,citation,action}] [--high-stakes]

options:
  -h, --help            show this help message and exit
  --type {fact,code,numbers,citation,action}
  --high-stakes
```

</details>

## regress

Run a private prompt set through `claude plugin eval` and compare runs

<details><summary>Usage and options</summary>

```text
usage: trust.py regress [-h] {run,list,diff} ...

positional arguments:
  {run,list,diff}
    run            show the last cost; with --go, run the set once per model
    list           runs of a set
    diff           what changed between two runs (default: the last two of each model)

options:
  -h, --help       show this help message and exit
```

</details>

## regress run

Show the last cost; with --go, run the set once per model

<details><summary>Usage and options</summary>

```text
usage: trust.py regress run [-h] --set SET --model MODEL [--go]

options:
  -h, --help     show this help message and exit
  --set SET      folder name under TRUSTWRIGHT_HOME/regress/
  --model MODEL  repeat for more models
  --go           start the run; without it nothing is run

Anything after a bare -- goes to `claude plugin eval` as typed, for example: -- --runs 1
```

</details>

## regress list

Runs of a set

<details><summary>Usage and options</summary>

```text
usage: trust.py regress list [-h] --set SET

options:
  -h, --help  show this help message and exit
  --set SET
```

</details>

## regress diff

What changed between two runs (default: the last two of each model)

<details><summary>Usage and options</summary>

```text
usage: trust.py regress diff [-h] --set SET [--from FROM_R] [--to TO_R]

options:
  -h, --help     show this help message and exit
  --set SET
  --from FROM_R
  --to TO_R
```

</details>
