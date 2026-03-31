# Claude Code Audit Run

Automated audit-fix-reaudit loop for Claude Code. Say "audit run" and Claude will find every bug, verify each one is real, fix them all, and re-audit — repeating until zero bugs remain. No asking for permission, no hand-holding.

## What It Does

When you say "audit run on [project/feature/file]", Claude will:

1. **Discover** — Exhaustive audit of every route, endpoint, button, handler, type, and connection
2. **Verify** — Check each finding is a real bug (not a false positive, not needed by another part of the code, not hallucinated)
3. **Fix** — Fix all verified issues automatically
4. **Re-audit** — Run the full audit again to catch anything missed or broken by fixes
5. **Repeat** — Loop until a pass comes back clean

No stopping to ask "should I fix this?" or "want me to run another pass?" — the full loop runs autonomously.

## Why This Exists

Built from a real production incident where a partial audit found 1 bug, but a full audit after deployment found 15 more — including dead buttons, missing pages, database mismatches, and a karma system that was never wired up. Partial audits ship broken products. This skill ensures the audit runs until the codebase is actually clean.

## Installation

Add to your `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "claude-code-audit-run": {
      "source": {
        "source": "github",
        "repo": "FerniFernDev/claude-code-audit-run"
      }
    }
  }
}
```

Then enable the plugin in Claude Code's `/plugins` menu.

## Usage

Just tell Claude:

- "audit run on this project"
- "run an audit on the frontend"
- "full audit on the API routes"
- "audit this"

Claude handles the rest.

## What Gets Checked

- Every page route — does it exist?
- Every API endpoint — does it connect to the backend?
- Every button and form — does it have a working handler?
- Every database query — is it hitting the right database?
- Every type definition — does it match actual usage?
- The build — does it compile?

## What This Skill is NOT

- Not a style/formatting linter
- Not a refactoring tool
- Not a feature builder

It finds and fixes bugs. That's it.

## License

MIT
