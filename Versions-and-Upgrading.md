## Versions

| Version | Date | Changes |
|---|---|---|
| 0.6.0 | 2026-12-23 | `stale`: did a test run after the last code edit of a session, how did it end, and which files changed since |
| 0.5.0 | 2026-12-22 | `scan` reads the structure of session files from four harnesses, and folders. `stop --flagged-as` and `--switched-to`. The judge sees the whole turn. Versions sort by the rules of semver.org. `regress` shows a run that broke as ended without a grade |
| 0.4.1 | 2026-12-22 | `check --type numbers` and a reference page test for tools that invent their numbers |
| 0.4.0 | 2026-12-13 | the evidence footer: each answer ends with what was verified |
| 0.3.0 | 2026-12-13 | `regress run`, `list` and `diff` |
| 0.2.0 | 2026-12-13 | the judge: a small model checks each answer before it is accepted |
| 0.1.3 | 2026-12-13 | nothing for users: version and changelog now come from change files |
| 0.1.2 | 2026-11-29 | the kind `narration`, in `log` and `scan` |
| 0.1.1 | 2026-11-21 | Text versions (`unknown`, `2.1.0-beta`) no longer crash `show` and `diff`. `diff` lists observations not seen again (`gone?`). README gaps filled. |
| 0.1.0 | 2026-11-21 | First release: the skill, references (taxonomy, verify, sources) and `trust.py` (`log`, `stop`, `show`, `diff`, `scan`, `check`). |

Releases: https://github.com/m4bwav/trustwright/releases

## Upgrading

In Claude Code:

<!-- outputs: skip (Claude Code commands) -->
```text
/plugin marketplace update trustwright
/plugin update trustwright@trustwright
```

Restart Claude Code afterwards. The data files need no change: 0.5.0 reads what 0.1.0 wrote.

## From 0.4 to 0.5

- `scan` lists far fewer candidates, because it no longer counts lines that only quote a refusal. Each line of its output now names the harness and, when the file has it, the version. `scan --json` on a folder prints an object with `builds` and `hits`; on one file it still prints a list.
- `diff` has one more line at the end, with the stops on both sides, and prints another text when nothing was logged on one side.
- A prerelease such as `0.180.0-alpha.28` now sorts before `0.180.0`.
- `--date` must be a date. Anything else is refused with exit 2.

## From 0.1 to 0.4

Two hooks came with 0.2.0 and 0.4.0, and both are on by default: a small model checks each answer, at about a tenth of a cent for a short one, and each answer ends with what was verified. [The judge and the footer](Judge-And-Footer) says how to switch them off.

## From 0.1.0 to 0.1.1

**Text versions.** In 0.1.0, one entry with a text part in its version (the skill tells you to write `unknown` when you do not know it) made `show` fail:

<!-- outputs: skip (recorded with 0.1.0) -->
```text
TypeError: '<' not supported between instances of 'str' and 'int'
```

and `diff` failed the same way with `'<='`. 0.1.1 sorts number parts before text parts, so the same record shows:

```text
claude-code 2.1.5 [overcaution] 2026-11-13 : Asks before every read-only git command
claude-code unknown [other] 2026-11-15 : Version not known
```

**`gone?` lines in `diff`.** The README and the skill promised that `diff` shows what appeared and disappeared; 0.1.0 printed only `new` and `same` lines. With the same record, 0.1.0 printed:

<!-- outputs: skip (recorded with 0.1.0) -->
```text
claude-code: 2 observations after 2.1.3 up to 2.1.5
  2.1.5 [hallucination] (same) Reported tests passing with no test run in the log
  2.1.5 [overcaution] (new) Asks before every read-only git command
exit 0
```

0.1.1 adds the `not seen after 2.1.3:` heading and one `(gone?)` line per observation ([Commands](Commands#diff)). A script that reads `diff` output line by line should expect the extra lines.
