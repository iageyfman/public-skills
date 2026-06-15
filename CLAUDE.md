# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Claude Code **plugin marketplace** named `public-skills`. There is no application code — the repo is a tree of Markdown skills and JSON manifests that Claude Code consumes via `/plugin`. "Building" means editing those files correctly; the only check is the validator.

## Commands

```
claude plugin validate .          # validate all manifests + skills (the build/lint/test of this repo)
```

There is no compiler, package manager, or test runner. `claude plugin validate .` is the single gate before committing.

## Architecture: the three-layer manifest hierarchy

A working marketplace requires all three layers to line up. Reading any one alone is misleading — the relationship is the architecture:

1. **`.claude-plugin/marketplace.json`** (repo root) — the catalog. Lists every plugin with a `source` path, `description`, `category`, `keywords`. Claude Code reads this first; a plugin that isn't listed here does not exist to users.
2. **`plugins/<plugin>/.claude-plugin/plugin.json`** — per-plugin manifest (`name`, `description`, `author`).
3. **`plugins/<plugin>/skills/<skill>/SKILL.md`** — the actual skill: YAML frontmatter (`name`, `description`) + the procedure in the body, plus optional `references/` files.

### The description invariant

The same plugin appears with a description in **all three** layers, and they serve two different audiences — keep that distinction, don't just copy one string everywhere:

- `marketplace.json` and `plugin.json` carry the **catalog blurb** (human-facing, one sentence — these two should match each other).
- `SKILL.md` frontmatter `description` is the **routing spec** (agent-facing). It is longer and trigger-oriented: it tells Claude *when* to invoke the skill — "Use this whenever…", concrete "Triggers include…", and an explicit "Do NOT use for…". This is the most important field to get right; it is what makes the skill fire at the right time and stay silent otherwise.

## Authoring skills

A SKILL.md body is a *procedure*, not prose — the copywriting skill is the reference example: an explicit pipeline of ordered stages, hard gates ("no copy gets written until…"), and named pass/fail checks. Match that style for new skills.

Keep depth out of SKILL.md. Long material (worked examples, source citations, lookup tables) lives in `references/*.md` and is pulled in on demand — SKILL.md should point to those files and say when to read them, rather than inline everything.

## Adding a plugin or skill

1. Create `plugins/<plugin>/skills/<skill>/SKILL.md` (frontmatter + body; add `references/` if needed).
2. Add `plugins/<plugin>/.claude-plugin/plugin.json` (`name`, `description`).
3. Add an entry under `plugins` in the root `.claude-plugin/marketplace.json`.
4. Run `claude plugin validate .` and confirm all three descriptions are consistent per the invariant above.

## Distribution model

Versions are **not** pinned — every pushed commit is treated as the new version. Users get changes with `/plugin marketplace update`. There is no release step; pushing to the default branch *is* the release, so every commit must leave `claude plugin validate .` passing.
