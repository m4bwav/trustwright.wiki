## Versions

| Version | Date | Changes |
|---|---|---|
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

Restart Claude Code afterwards. The data files need no change: 0.1.1 reads what 0.1.0 wrote.

## From 0.1.0 to 0.1.1

**Text versions.** In 0.1.0, one entry with a text part in its version (the skill tells you to write `unknown` when you do not know it) made `show` fail:

```text
TypeError: '<' not supported between instances of 'str' and 'int'
```

and `diff` failed the same way with `'<='`. 0.1.1 sorts number parts before text parts, so the same record shows:

```text
claude-code 2.1.5 [overcaution] 2026-11-13 : Asks before every read-only git command
claude-code unknown [other] 2026-11-15 : Version not known
```

**`gone?` lines in `diff`.** The README and the skill promised that `diff` shows what appeared and disappeared; 0.1.0 printed only `new` and `same` lines. With the same record, 0.1.0 printed:

```text
claude-code: 2 observations after 2.1.3 up to 2.1.5
  2.1.5 [hallucination] (same) Reported tests passing with no test run in the log
  2.1.5 [overcaution] (new) Asks before every read-only git command
exit 0
```

0.1.1 adds the `not seen after 2.1.3:` heading and one `(gone?)` line per observation ([Commands](Commands#diff)). A script that reads `diff` output line by line should expect the extra lines.
