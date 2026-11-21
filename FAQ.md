## Where is my data and who can see it?

In `behaviour.jsonl` and `stops.jsonl` under `TRUSTWRIGHT_HOME` (default `~/.trustwright`). Nothing is sent anywhere. Keep the folder out of public repositories.

## Does it know about other people's reports or vendor changelogs?

No. It records only what you saw, first-hand and dated. The skill's `references/sources.md` lists vendor changelogs and issue trackers as cross-references, but they rarely record behaviour changes.

## What if I don't know the version?

Write `unknown`. In 0.1.1 and later it sorts after the numbered versions. In 0.1.0 a text version made `show` and `diff` crash with a `TypeError`, so upgrade if you have such entries (see [Versions and upgrading](Versions-and-Upgrading)).

## Why was my category refused?

`--category`, `--kind` and `--source` accept only the names on their lists, so `show` and `diff` group entries the same way every time. `python scripts/trust.py stop --help` prints the lists; [Commands](Commands#stop) has them too.

## `scan` flagged something that wasn't a stop

It matches phrases, so a model quoting an error message or explaining a refusal can be a hit. Each hit is a candidate; confirm it before recording. Your own typed prompts are skipped, but a tool result containing "permission denied" is not.

## Does `diff` compare stops?

No, only behaviour entries. `show --product NAME` lists the stops for that harness.

## Can I edit or delete an entry?

trust.py only appends. Edit the JSONL file in a text editor; keep one JSON object per line.

## Is a `gone?` line a fix?

Not by itself. It means the observation was not logged again in the range, which can also mean it did not come up. Log the behaviour as absent when you test for it and it does not happen.
