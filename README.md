# igor-skills

Igor's personal Claude Code skill marketplace. One plugin so far: **copywriting**.

## Install

```
/plugin marketplace add <your-github-username>/igor-skills
/plugin install copywriting@igor-skills
```

Test locally before pushing:

```
/plugin marketplace add ./igor-skills
/plugin install copywriting@igor-skills
```

## Update

Push changes to the repo. Users refresh with:

```
/plugin marketplace update
```

Versions aren't pinned, so every commit is treated as a new version — push and everyone's current.

## Add another skill later

1. Drop the skill folder at `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`.
2. Add `plugins/<plugin-name>/.claude-plugin/plugin.json` with a `name` and `description`.
3. Add an entry to `.claude-plugin/marketplace.json` under `plugins`.

## Validate

```
claude plugin validate .
```
