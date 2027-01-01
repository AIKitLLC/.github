# UI/UX guidance

**Why:** agents that design from habit miss the same accessibility, touch and form problems each time. A searchable reference catches them before review.

**Source:** [ui-ux-pro-max `SKILL.md`](https://github.com/AIKitLLC/ui-ux-pro-max-skill/blob/9838a92c2c8218916dec0d6b95b6855041346f83/.claude/skills/ui-ux-pro-max/SKILL.md), pinned at `9838a92c2c8218916dec0d6b95b6855041346f83`. Use it when a change affects how something looks, moves or is used. Skip it for changes with no visible effect.

## How it applies here

- **Look up, then decide:** search one concern at a time, for example `search.py "error summary validation" --domain ux`. Results are recommendations, not rules.
- **Check first:** accessibility, then touch and interaction, then performance. These are the skill's top three priorities.
- **Existing design system:** do not take its palettes, fonts, component library or animation library into a repository that already has its own.
- **No second source:** do not run `--persist` in a repository that already has a design document. It writes a competing `MASTER.md`.
- **Do not copy the skill** into a repository. Link to this file.

## Order when rules disagree

1. The repository's UI foundation, such as [AGUL](https://github.com/AIKitLLC/Adaptive-Generative-UI-Library-AGUL), and its own design document and UI tests.
2. This file.
3. The skill's suggestions.

A repository with no design system may use the skill to start one.
