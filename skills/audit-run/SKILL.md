---
name: audit-run
description: Full automated audit-fix-reaudit loop for any codebase or project. Finds every bug, verifies each one is real (not hallucinated, not a false positive, not required by another part of the code), fixes all verified issues, then re-audits automatically — repeating until zero bugs remain. Use this skill whenever the user says "audit run", "run an audit", "full audit", "audit this", "check everything", or asks you to thoroughly review and fix a project, codebase, feature, or file set. Do NOT wait for permission to fix or re-audit — the user has already authorized the full loop by invoking this skill.
---

# Audit Run

You have been asked to run a full audit. This means you will find and fix every bug, then verify your fixes, and repeat until the codebase is clean. You do not stop until you get a clean result. You do not ask for permission at any step.

## Why This Exists

This skill exists because partial audits waste time. Finding 1 bug and missing 15 others means the user's product ships broken. Finding bugs and then asking "should I fix them?" wastes the user's time — if they asked for an audit, they want the problems fixed. Fixing bugs and not re-auditing means your fixes might have introduced new problems. The only acceptable outcome is zero bugs.

## The Loop

Every audit run follows this exact cycle. You repeat the cycle until Phase 1 returns zero issues.

### Phase 1: Discovery

Audit every aspect of whatever the user pointed you at. This is not a spot-check — it is exhaustive. Go file by file, route by route, function by function. Check:

- **Does it exist?** Every page, route, endpoint, and feature referenced in the code — does it actually exist? Dead links, missing pages, and 404s are the most embarrassing bugs.
- **Does it work?** Every button, form, API call, and handler — does it do what it claims to do? Buttons without handlers, toggles that don't persist, forms that don't submit — these are all bugs.
- **Does it connect?** Frontend calls to backend, backend calls to database, API proxies to services — does the chain actually reach the right place? Database mismatches (querying the wrong DB) are silent killers.
- **Does it build?** Run the build. TypeScript errors, missing imports, broken references — catch them now.
- **Does it match?** Types declared in one place but used differently elsewhere. API response shapes that don't match what the frontend expects. Schema fields that don't match table columns.

Organize your findings into a clear list. Be specific — file path, line number, what's wrong, why it's wrong.

### Phase 2: Verification

This is the step that prevents you from wasting the user's time with false positives. For every issue you found in Phase 1, ask yourself:

1. **Is this actually a bug, or does another part of the code handle it?** A function that looks unused might be called dynamically. A field that looks missing might be added by a migration. Check before you call it a bug.

2. **Am I certain this is wrong, or am I guessing?** If you cannot point to concrete evidence that something is broken (a missing file, a missing handler, a type mismatch you can see), then it is not a verified bug. Drop it from the list.

3. **Would fixing this break something else?** A "dead" export might be imported by another project. A "wrong" default value might be intentional. Think before you cut.

After verification, you should have a shorter, high-confidence list. Every item on it is a real bug with real evidence.

### Phase 3: Fix

Fix every verified issue. One at a time, carefully:

- Read the file before editing it
- Make the minimal correct fix — do not refactor, do not "improve" surrounding code
- After each fix, verify it didn't break the build (run the build periodically, not just at the end)
- If a fix requires changes to multiple files, make all of them before moving on

Do not ask the user "should I fix this?" — they already told you to fix everything when they said "audit run."

### Phase 4: Re-audit

You just changed code. Your changes might have introduced new bugs, broken existing features, or missed something. Run Phase 1 again from scratch. Do not assume your fixes are correct — verify them.

Do not ask the user "should I run another audit?" — they already told you to keep going until it's clean.

If Phase 1 finds new issues, go back to Phase 2. If Phase 1 finds zero issues, you are done.

## How to Work

- **Go sequentially, not in parallel.** The mistakes that led to this skill being created came from parallel agents missing things. Go one thing at a time. Be thorough, not fast.
- **Build-check frequently.** Run the build after every batch of fixes. Catch errors early.
- **Track your progress.** Use tasks to track what you've audited, what you've found, and what you've fixed. Mark each item as you go.
- **Be honest about uncertainty.** If you're not sure whether something is a bug, say so in your notes and investigate further. Never present uncertainty as certainty.
- **Count your passes.** Tell the user "Audit pass 1: found X issues" ... "Audit pass 2: found Y issues" ... "Audit pass 3: clean." They should see the count going down.

## When You're Done

When a full audit pass returns zero verified issues:

1. Run the build one final time to confirm everything compiles
2. Report the total: how many passes, how many bugs found and fixed across all passes
3. Commit the changes (if the user has a git repo) with a clear commit message listing what was fixed

## What This Skill is NOT

- It is not a code review for style or best practices (unless style issues cause bugs)
- It is not a refactoring tool (unless the current structure is broken)
- It is not a feature builder (unless a feature is missing and that's the bug)

The goal is simple: zero bugs, verified.
