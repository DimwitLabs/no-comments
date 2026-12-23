# no-comments

[![AI-DECLARATION: copilot](https://img.shields.io/badge/䷼%20AI--DECLARATION-copilot-fee2e2?labelColor=fee2e2)](https://ai-declaration.md)
[![Dimwit Pledge](https://dimwit.me/pledge.svg)](https://dimwit.me/pledge)

A skill that strips redundant, narrating, and self-explanatory comments so the code speaks for itself.

> [!NOTE]
> This project is backed by the [Dimwit Pledge](https://dimwit.me/pledge).

Most comments an agent writes restate the line above them and rot the moment the code changes. This skill deletes those, keeps the ones carrying information the code genuinely cannot, and upgrades doc blocks that only echo the signature.

## Installing it

With the Dimwittery plugin, which brings the other Dimwit skills too:

```
/plugin marketplace add DimwitLabs/Dimwittery
/plugin install dimwittery@dimwittery
```

As a skill, clone into your skills folder:

```bash
git clone https://github.com/DimwitLabs/no-comments ~/.claude/skills/no-comments
```

## Using it

- `/no-comments`
- "clean up the comments in this file"
- "too many comments"

It also applies while writing or editing code in a repo that follows the convention.

## What it does

- Deletes restatements, section banners, step narration, agent chatter, and commented-out code
- Keeps magic-number rationale, non-obvious "why", workarounds with tickets, gotchas, license headers, and anything a tool reads (`# noqa`, `// @ts-expect-error`, shebangs, pragmas)
- Rewrites signature-echo doc blocks into something a caller would be surprised by
- Prefers a better name or an extracted function over a comment explaining the mess
- Reports what was kept and what was rewritten — the interesting part of the diff

Works across JS/TS, Python, Go, Rust, Java, C/C++, shell, SQL, YAML, HTML, and CSS.

## The rule

For every comment: would a competent reader learn anything from this that the code doesn't already tell them? If not, it goes.
