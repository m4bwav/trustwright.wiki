The plugin has two hooks for Claude Code. One checks an answer before it is accepted (the judge). The other makes each answer end with what it rests on (the evidence footer). Both are on by default, and each has its own switch.

## The judge

When the agent finishes an answer, a small model reads the record of the turn: what you asked, every tool call and what it returned, and the answer. It works by [verify.md](https://github.com/m4bwav/trustwright/blob/main/references/verify.md). The answer goes back once, with the reason, when it

- states something unchecked as fact,
- calls something unverified without having tried to check it,
- cites a page that was never opened,
- answers a different question,
- narrows a claim after you corrected it, or
- blames the size of the context.

The answer written after that is not judged again. The turn starts at your last message, however often the agent waited for background work since.

| Setting | What it does |
|---|---|
| plugin option `judge` | on or off; asked when the plugin is enabled, and listed in `/config` |
| `TRUSTWRIGHT_JUDGE=off` | switches it off from the environment; wins over the option |
| `TRUSTWRIGHT_JUDGE_MODEL` | the model that judges; Haiku when it is not set |

The request, the turn's tool calls with their results (cut short) and the answer go to that model through your own Claude login. Nothing goes anywhere else. Each judgement is a line in `judge.jsonl` with its cost ([Data format](Data-Format#judgejsonl)). Measured on 30 short sessions: about 3 seconds and a tenth of a cent each. Longer turns cost more.

If the judge breaks, the answer goes through and the error is logged. A judge is a model too: it can miss a wrong answer or block a right one. Use Claude Code 2.1.353 or later; its changelog says that earlier versions could make up tool calls when all tools are off, and that is how the judge runs.

## The evidence footer

Each answer ends with one to three lines:

| Line | When |
|---|---|
| Verified | always: the file and line read, the command run or the page opened in this turn, or that nothing was checked and why |
| Unverified | only when something was tried and could not be checked: the claim, what stopped the check and what to open to settle it |
| Confidence | only when it is Medium or Low |

An example:

<!-- outputs: skip (an example answer) -->
```text
The project is under the MIT License.

**Verified:** LICENSE, line 1, read this turn
```

| Setting | What it does |
|---|---|
| plugin option `footer` | on or off |
| `TRUSTWRIGHT_FOOTER=off` | switches it off from the environment; wins over the option |
| plugin option `footer_every_message` | also puts the Verified line on a message that states nothing, such as a question back to you; off by default |

The hook hands the agent the rules (about 2,800 characters) when a session starts, resumes or is compacted, so a changed option takes effect at the next of those. It is a format, and a model can get it wrong: in trials on Claude Code 2.1.345, Haiku added a line about things nobody asked in 3 of 8 answers to a plainly settled question, and Sonnet in 0 of 3.
