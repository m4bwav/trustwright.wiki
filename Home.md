trustwright is an agent plugin that keeps your own dated record of how AI agents and their harnesses behave, product by product and version by version, and gives checklists that stop a wrong answer from being accepted. It has one skill, `trustwright`, one standard-library script, `scripts/trust.py`, and two hooks for Claude Code. These pages describe version 0.5.0.

Vendor changelogs rarely say "the model now refuses more" or "it started claiming test runs it never made". trustwright keeps first-hand entries so you can tell.

## What it does

- Logs a behaviour observation: product, version, model, kind, the observation and evidence someone else could open.
- Registers a false-positive stop or refusal: harness, version, model, task, stop source, category, the verbatim message, what got it through and which model took over.
- Scans the session files of Claude Code, Codex, Copilot CLI and Gemini CLI for candidate stops, one file or a whole folder with a table per version.
- Shows entries per product and compares two versions: what is new, what stayed and what was not seen again.
- Prints a verification checklist for a fact, code, numbers, a citation or a claimed action, with extra steps for high stakes.
- Checks every answer before it is accepted, and makes each answer end with what was verified ([The judge and the footer](Judge-And-Footer)). Both can be switched off.
- Runs your own prompt set after a model or harness release and shows which cases changed ([The regression set](Regression-Set)).

Entries live in private JSONL files on your machine, never in the plugin. The judge sends the turn it checks to a small model through your own Claude login; nothing else leaves the machine.

Not for Windows host quirks (quirkwright), context size (context-health) or whether a skill is worth its tokens (evergreen-worth).

## Pages

- [Getting started](Getting-Started): install, first entries.
- [Commands](Commands): each `trust.py` command in use, with real output.
- [Command list](Command-List): every command of `trust.py` 0.5.0 with its options, from the tool's own help.
- [The judge and the footer](Judge-And-Footer): the two hooks, what they cost and how to switch them off.
- [The regression set](Regression-Set): your own prompts, before and after a release.
- [Data format](Data-Format): the data files, field by field, and how versions compare.
- [Recipes](Recipes): common jobs, step by step.
- [FAQ](FAQ)
- [Versions and upgrading](Versions-and-Upgrading)
- [Development](Development): tests, evals, layout.
