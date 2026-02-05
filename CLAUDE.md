# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a Claude Code skill package that enables calendar and reminder management on macOS via the `ekctl` CLI. It contains no buildable code—only skill documentation files (SKILL.md, README.md).

## Structure

- `SKILL.md` - The skill definition loaded by Claude Code when users ask about calendars/reminders
- `README.md` - Installation instructions and user documentation

## Testing the Skill

To test locally, the skill can be installed from the local directory:

```bash
npx skills add . -g
```

Requires `ekctl` to be installed: `brew tap schappim/ekctl && brew install ekctl`

## Editing Guidelines

When modifying SKILL.md:
- Keep the YAML frontmatter (name, description) intact—Claude Code uses this for skill matching
- The description field determines when the skill is triggered
- Include practical command examples with realistic dates
- Document JSON output format expectations
