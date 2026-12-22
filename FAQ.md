## Where is my data and who can see it?

In `TRUSTWRIGHT_HOME` (default `~/.trustwright`); [Data format](Data-Format) lists the files. The script sends nothing anywhere. The judge, which is on by default, gives your request, the turn's tool calls and the answer to a small model through your own Claude login; [switch it off](Judge-And-Footer#the-judge) if you do not want that. Keep the folder out of public repositories.

## Does it know about other people's reports or vendor changelogs?

No. It records only what you saw, first-hand and dated. The skill's `references/sources.md` lists vendor changelogs and issue trackers as cross-references, but they rarely record behaviour changes.

## What if I don't know the version?

Write `unknown`. It sorts after the numbered versions.

## Why was my category refused?

`--category`, `--kind` and `--source` accept only the names on their lists, so `show` and `diff` group entries the same way every time. `python scripts/trust.py stop --help` prints the lists; [Commands](Commands#stop) has them too.

## `scan` flagged something that wasn't a stop

Since 0.5.0 it reads the fields that a session file has for a stop, so quoted error messages, your own text, your own No and a "permission denied" from the system are not hits. A refusal in the model's own words has no field: there `scan` goes by the wording, and it can be wrong. Confirm each hit before you record it.

## `scan` found nothing, and I know there was a stop

Please open an [issue](https://github.com/m4bwav/trustwright/issues) with the harness and its version. What `scan` looks for after a provider's stop comes from documentation and source code, and the readers for Codex and Gemini CLI have not met a real session yet.

## Does `diff` compare stops?

It counts them on both sides, by source. `show --product NAME` lists the stops for that harness.

## The judge sent back a good answer

That happens; it is a small model. The answer after it is not judged again, so it costs one round. Its reason is in `judge.jsonl`. If it happens often, switch it off or name a stronger model with `TRUSTWRIGHT_JUDGE_MODEL`.

## Can I edit or delete an entry?

trust.py only appends. Edit the JSONL file in a text editor; keep one JSON object per line.

## Is a `gone?` line a fix?

Not by itself. It means the observation was not logged again in the range, which can also mean it did not come up. Log the behaviour as absent when you test for it and it does not happen.
