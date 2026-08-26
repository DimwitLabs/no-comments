---
name: no-comments
description: "Strip redundant, narrating, and self-explanatory comments from code so the code speaks for itself. Use when the user asks to clean up comments, remove AI-generated comment noise, de-comment a file or repo, or says things like 'too many comments', 'no comments', 'stop commenting everything'. Also apply while writing or editing code in a repo that follows this convention. Runs on every text file type: JS/TS, Python, Go, Rust, Java, C/C++, shell, SQL, YAML, HTML, and CSS/SCSS."
---

# No comments

Comments are a last resort. Most comments an AI agent writes restate what the line already says, and they rot the moment the code changes. Delete them. Keep only the ones that carry information the code genuinely cannot.

## The rule

For every comment, ask: **would a competent reader learn anything from this that the code doesn't already tell them?**

- No, and it sits inline in the body → delete it.
- No, but it's a doc block on a public function → **rewrite it** so it says something the signature can't (see below).
- Yes, but only because the code is unclear → **fix the code instead**, then delete the comment.
- Yes, and the code can never express it → keep it, tightened to one line.

## Improve signature echoes, don't just delete them

A doc block that only repeats the signature is wasted space, but the slot itself is worth having. Upgrade it instead of dropping it. The signature already gives the name, the type, and the default; the doc block's job is everything else.

Ask of each `@param` / `@returns` / summary line: **what would surprise a caller?** Answer that.

| Echo | Upgrade to |
|---|---|
| `@param userId The user ID` | which ID space it is, and what happens if it's unknown |
| `@param timeout The timeout` | the unit, and whether 0 means "no timeout" or "fail now" |
| `@param retries Number of retries (default 3)` | what gets retried, and what doesn't |
| `@returns {boolean} True if valid` | what "valid" tests, and when it returns false vs throws |
| `"""Gets the user."""` | whether it hits the network, caches, or raises |

Before:

```js
/**
 * Fetches a user.
 * @param {string} userId The user ID
 * @param {number} retries Number of retries (default 3)
 * @returns {Promise<boolean>} True if successful
 */
```

After:

```js
/**
 * Reads through cache; a miss costs one Stripe round trip.
 * @param userId Stripe customer ID, not our internal DB id.
 * @param retries Applies to 5xx and network errors only; 4xx fails immediately.
 * @returns false when the user exists but is soft-deleted.
 * @throws RateLimitError once the retry budget is spent.
 */
```

Two things to try before writing anything:

- **Rename first.** If the only useful content is the unit or the ID space, put it in the name (`timeoutMs`, `stripeCustomerId`) and the line stops being needed.
- **Cut the line, not the block.** If one param has nothing surprising about it, drop that line and keep the ones that do. A doc block does not need an entry for every argument.

Last resort: if after all of that the block still says nothing but the signature, and the function is internal, remove it. Don't leave an echo standing just to fill the slot.

## Delete

- Restatements: `// increment counter`, `# loop over users`, `/* set the color */`
- Section banners and dividers: `// ===== HELPERS =====`, `/* --- Buttons --- */`
- Step narration: `// Step 1: fetch`, `// First we validate`, `// Now render`
- Agent chatter aimed at the reader-of-the-diff: `// Added error handling`, `// Fixed the bug`, `// Changed per request`, `// as requested`
- Commented-out code: version control already has it
- Obvious `TODO`s with no owner or actionable detail
- Type restatements in a typed language: `// string`
- Emoji headers, ASCII art, decorative boxes

## Keep

- **Magic numbers and units**: why *this* value and not another. `retryAfter = 1100 // Stripe rate-limits at 1 req/sec, +10% jitter`
- **Non-obvious "why"**: the rejected alternative, the constraint, the ordering dependency
- **Workarounds**: with the ticket, issue, or browser/version that caused them
- **Genuine gotchas**: mutation of an argument, an intentional fallthrough, a load-bearing side effect
- **Functional directives**: never treat these as comments. `#!/usr/bin/env`, `# -*- coding:`, `// @ts-expect-error`, `// eslint-disable-next-line`, `# noqa`, `# type:`, `/* global */`, `@ts-nocheck`, `/*! preserved license */`, sourcemap and pragma lines, `<!-- prettier-ignore -->`, YAML/CI directives
- **Legal headers and license blocks**
- **Regex, bit math, and hairy algorithms**: one line saying what it matches or implements

## Prefer refactoring over commenting

Delete the comment by making it unnecessary:

| Instead of | Do |
|---|---|
| `// milliseconds` | rename to `timeoutMs` |
| `const d = 86400 // seconds in a day` | `const SECONDS_PER_DAY = 86400` |
| `// check if user can edit` | extract `canEdit(user)` |
| `if (s === 2) // shipped` | use an enum / named constant |
| `// this block validates the payload` | extract `validatePayload()` |
| `fn(true, false)` + a comment explaining the flags | named options object |

Only refactor when it is safe and local. Don't restructure logic while doing a comment pass: rename, extract a constant, or extract a small pure function. Anything bigger, leave the comment and mention it.

## CSS and markup count too

CSS gets the same treatment, and it's usually the worst offender:

```css
/* DELETE */
/* Container styles */
.container {
  display: flex;      /* use flexbox */
  padding: 16px;      /* add padding */
}

/* KEEP */
.sticky-nav {
  top: 64px; /* header height: anchors scroll under it otherwise */
}
.grid {
  min-height: 0; /* Firefox: flex children won't shrink without this */
}
```

Same for HTML (`<!-- nav -->`), YAML, Dockerfiles, shell, SQL, and Terraform. Keep `<!-- prettier-ignore -->`, conditional comments, and anything a tool reads.

## Doing a pass

1. Work file by file; don't bulk-regex the repo: string literals, URLs (`https://`), and regexes contain comment-looking text.
2. Remove the comment and any blank line it leaves orphaned; keep the surrounding formatting intact.
3. Never change behavior. If a "comment" turns out to be a directive, put it back.
4. Only upgrade a doc block when you actually know the answer. If you don't know whether it caches or what it throws, say nothing rather than guessing; a confident wrong doc is worse than an echo.
5. Run the build, linter/formatter, and tests afterward.
6. Report what was kept, what was rewritten, and why, in one short list: that's the interesting part of the diff.

## Writing new code

Same standard applies going forward: write the code so it needs no comment. If a comment feels necessary, first try a better name, a named constant, or a smaller function. If one survives that, write it as a single line about *why*, never *what*.

