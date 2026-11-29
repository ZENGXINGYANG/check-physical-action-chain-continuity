# check-physical-action-chain-continuity

**Version:** v0.1.0

A small skill for anyone who reviews a draft — fiction, a script, a case narrative, or any text where people handle things: **trace objects, places, and knowledge to identify contradictory or unsupported transitions.**

## Use when

- Before you accept a draft or a revised passage.
- When a draft was written or rewritten in pieces and the sequence was never checked end to end.
- When a reviewer keeps finding small contradictions — an object in two places, a character who knows something they never learned, a step that was skipped.

## The problem

Continuity breaks can hide in drafts that read fine one paragraph at a time: an object changes state or location, a quantity changes, or a character knows a detail without a transition or source that the reader can reasonably infer.

## The fix

Three habits, in order:

1. **Trace every state.** List each object, place, and piece of knowledge, and write its current state after every change.
2. **Check every action for its enabling step.** Read the actions in order and flag an action when its enabling step contradicts the draft or cannot reasonably be inferred.
3. **Re-check after each revision.** A redraft is a new source of breaks. Run the check again on every revised paragraph and the ones next to it, and return the draft for one more pass when a single break remains.

## Example

A draft says a character tightens the cap on a capped fountain pen, immediately writes a note, then tightens the cap again. If there is no opportunity to infer an uncapping, add one before the writing.

## Install

Run the commands below from the root of the cloned repository.

If a folder with this skill's name already exists in the destination, inspect it before copying.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r check-physical-action-chain-continuity ~/.claude/skills/
```

Claude Code normally detects changes to this directory during the current session; if the skill does not appear, run `/reload-skills`.

**Codex** (user skills):

```sh
mkdir -p ~/.agents/skills/
cp -r check-physical-action-chain-continuity ~/.agents/skills/
```

Check that the skill appears with `/skills` in a Codex session; if it does not, restart Codex.

**Other tools:** copy the `check-physical-action-chain-continuity` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first.

## Contents

- `check-physical-action-chain-continuity/SKILL.md` — the skill itself.

## Scope

- For: reviewing any draft where people handle objects, move between places, or learn things — fiction, scripts, case narratives, and similar texts.
- Not for: checking facts against an outside source (pair with a source-verification check for that), or work with no draft sequence to trace.

## Origin

Distilled from practical lessons in catching continuity breaks in drafts: objects in two states at once, actions without enabling steps, and characters who know things they never learned.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
