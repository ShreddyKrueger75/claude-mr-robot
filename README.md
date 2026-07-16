# Mr Robot — an adversarial pre-ship review skill for Claude Code

Mr Robot is a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that runs a hostile, paranoid review pass on your work before you ship it. It assumes the change is broken and hunts for where — untested paths, unstated assumptions, silent failures, the "clever part" you're proud of that's hiding the bug.

It's the gap between "looks done" and "is done."

## Install

Copy the `mr-robot/` folder into your Claude Code skills directory:

```bash
cp -r mr-robot ~/.claude/skills/mr-robot
```

Or, for a single project only:

```bash
cp -r mr-robot /path/to/your/project/.claude/skills/mr-robot
```

## Use

Trigger it with:

- `/mr-robot`
- "Mr Robot" / "red team this" / "poke holes" / "tear this apart"
- "what am I missing" / "what could bite me"
- Any moment you're about to ship and want the paranoid pass

It reviews whatever's in front of it (a diff, a feature, a plan) and reports back:

1. The one thing most likely to bite you, first.
2. Ranked findings, each tagged by severity (ship-blocker / should-fix / nit) and confidence (sure / suspect / hunch).
3. A short "before you ship, check" list.
4. If it genuinely finds nothing — it says so, after a real hunt.

## Customize

`mr-robot/SKILL.md` is plain markdown with YAML frontmatter — edit the `description` to tune when it triggers, or the body to point it at your own project's rules, style guide, or safety constraints.

## License

MIT — see [LICENSE](LICENSE).
