# Mr Robot — an adversarial pre-ship review skill for Claude Code

!["youre always on your computer" well ur always on my nerves](mr%20robot.jpg)

Hello, friend.

Mr Robot is a [Claude Code skill](https://code.claude.com/docs/en/skills) that runs a hostile, paranoid review pass on your work before you ship it. It assumes the change is broken and hunts for where — untested paths, unstated assumptions, silent failures, the clever part you're proud of that's hiding the bug.

It's the gap between "looks done" and "is done."

*Fan-inspired homage to the TV series; not affiliated with it.*

## Install

For all your projects:

```bash
mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/mr-robot && cp -r mr-robot ~/.claude/skills/
```

For a single project only:

```bash
mkdir -p .claude/skills && rm -rf .claude/skills/mr-robot && cp -r mr-robot .claude/skills/
```

Run either from the root of this cloned repo. Both are safe to re-run — they replace any previous install cleanly.

## Use

Trigger it with `/mr-robot`, or say:

- "Mr Robot" / "red team this" / "poke holes" / "tear this apart"
- "what am I missing" / "what could bite me"
- "review before I ship / merge / submit"

It finds the target (your diff, or whatever you hand it), states what "done" claims to be, then hunts. What comes back:

1. **The one thing most likely to bite you** — first, in case you read nothing else.
2. **Findings, ranked** — severity (ship-blocker / should-fix / nit) and confidence (sure / suspect / hunch). Verified where possible, reproducible, no padding.
3. **Before you ship, check:** — a short, concrete list.
4. If it finds nothing, it says so plainly — after a real hunt, showing you what it checked.

## Example output

> *(fabricated example, so you can see the shape)*
>
> **The one thing most likely to bite you:** `applyDiscount()` trusts `coupon.percent` straight off the request body. Send `percent: 200` and the order total goes negative — checkout then "succeeds" at $0.00. Reproduced with one curl.
>
> **Findings**
> 1. **ship-blocker / sure** — Negative totals via unvalidated coupon percent (`checkout.ts:142`). Repro: `curl -d '{"percent":200}' /api/checkout`.
> 2. **should-fix / suspect** — `retryPayment()` isn't idempotent; a timeout after capture double-charges (`payment.ts:88`). Couldn't reproduce without a live gateway — the mechanism is the missing idempotency key.
> 3. **nit / sure** — Empty cart renders "undefined items".
>
> **Before you ship, check:** clamp `percent` server-side · add an idempotency key · load checkout once with an empty cart.

## Customize

`mr-robot/SKILL.md` is plain markdown with YAML frontmatter — edit the `description` to tune when it triggers, or the body to point it at your own project's rules, style guide, or safety constraints. Changes take effect the next time Claude Code loads skills (restart your session) — edits aren't picked up mid-session.

## License

MIT — see [LICENSE](LICENSE).
