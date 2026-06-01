# autolearn

A Claude Code skill for self-imposed learning. You direct, Claude gates.

When you are working on a real problem and want to understand it instead of just getting the answer, autolearn flips the roles: you give the orders, but Claude will not act on a weak or unreasoned instruction. You reason out each next step, Claude executes it for real only once your direction holds up, and the solution is never handed to you for free.

## How it triggers

It fires only when you explicitly ask to be challenged, with phrases like:

- "don't give me the answer, make me figure it out"
- "coach me through this without solving it"
- "Socratic mode" / "gate me"
- "I want to learn this, quiz me as we go"

Ordinary "help me build X" requests do not trigger it, so it stays out of the way during normal work.

## How it works

- **You pick the strictness** at the start: lenient, medium, or strict.
- **Claude holds the destination privately** as invariants and constraints, not a fixed answer key, so a good direction it did not anticipate still passes.
- **The gate scores your reasoning**, not whether you matched a hidden plan.
- **Hints are unlimited** but escalate toward better thinking, never toward the decision itself.
- **"I give up"** on any step reveals and explains it.
- **A retrospective** at the end walks back through the key decisions.

## Install

```bash
npx skills add marcelo-earth/autolearn
```

Or symlink (or copy) the skill folder into your Claude Code skills directory:

```bash
ln -s "$(pwd)/skills/autolearn" ~/.claude/skills/autolearn
```

The skill loads from `skills/autolearn/SKILL.md`.
