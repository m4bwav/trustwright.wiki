## Layout

| Path | What |
|---|---|
| `.claude-plugin/plugin.json`, `marketplace.json` | plugin and marketplace manifests (the version lives in `plugin.json`) |
| `skills/trustwright/SKILL.md` | the skill: log, register a stop, compare, verify |
| `skills/trustwright/` | the evergreen unit: `evergreen.json`, `RESEARCH.md`, `LEARNINGS.md`, `TESTS.md`, `MAINTENANCE.md`, `evals/`; its changes are logged in the plugin's `CHANGELOG.md` |
| `references/` | `taxonomy.md` (stop sources, categories, kinds), `verify.md` (the method behind `check`), `sources.md` (vendor sources) |
| `references/evidence-footer.md`, `invented-numbers.md`, `media-judgement.md` | the footer's rules; a test for tools that invent numbers; how to judge copyright and media |
| `scripts/trust.py`, `scripts/sessions.py` | the script and its reader for session files, standard library only |
| `hooks/` | `judge.py` (Stop hook) and `footer.py` (SessionStart hook) |
| `changes/`, `scripts/bump.py` | change files, and the script that turns them into a version and a changelog entry |
| `tests/` | unit tests per script and hook, and a sample transcript in `fixtures/` |

## Tests

```sh
python -m unittest discover -s tests
```

or `python -m pytest`. Each test sets `TRUSTWRIGHT_HOME` to a fresh temporary folder, so your own record is never touched. 0.5.0 has 80 tests. They run on every pull request, on Linux, macOS and Windows with Python 3.14 and on macOS and Windows with 3.9.

## Evals

`skills/trustwright/evals/evals.json` holds the skill's eval cases, run with the skill and without it. Results are in `skills/trustwright/TESTS.md`; scratch homes go under a temporary folder through `TRUSTWRIGHT_HOME`.

## Adding to the lists

`KINDS`, `SOURCES` and `CATEGORIES` at the top of `trust.py` are the allowed values, and `references/taxonomy.md` explains them; change both together. What `scan` reads per harness is in `scripts/sessions.py`, one function each (`claude_code`, `copilot`, `codex`, `gemini`). A new sign of a stop goes there, with a test in `tests/test_sessions.py`. Prefer a field of the session file to a phrase: wordings change between versions, fields rarely.

## Releasing

A pull request adds one file, `changes/<branch>.md`: `bump: patch`, `minor` or `major`, an empty line, then the entry with its reason. It never edits the version or the top of `CHANGELOG.md`. After the merge the `version` workflow sets the version, writes the changelog, tags the commit and publishes the release. Then update [Versions and upgrading](Versions-and-Upgrading), the [command list](Command-List) and the footer of this wiki.
