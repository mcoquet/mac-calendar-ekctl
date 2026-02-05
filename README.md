# mac-calendar-ekctl

A Claude Code skill for managing macOS calendars and reminders via the [ekctl](https://github.com/schappim/ekctl) CLI.

## Installation

### 1. Install ekctl

```bash
brew tap schappim/ekctl
brew install ekctl
```

### 2. Install the skill

```bash
npx skills add mcoquet/mac-calendar-ekctl -g
```

## Updating

```bash
npx skills add mcoquet/mac-calendar-ekctl -g
```

## What it does

This skill enables Claude Code to manage your macOS calendars and reminders. Just ask things like:

- "What's on my calendar this week?"
- "Add a meeting tomorrow at 2pm"
- "Create a reminder to call mom"
- "Show my reminders"
- "List my calendars"

## Requirements

- macOS 13.0 (Ventura) or later
- [ekctl](https://github.com/schappim/ekctl) installed
- Calendar and Reminders permissions granted to Terminal/iTerm

## ekctl Quick Reference

```bash
# List all calendars
ekctl list calendars

# List events
ekctl list events --calendar <ID> --from 2026-02-01T00:00:00Z --to 2026-02-07T23:59:59Z

# Add an event
ekctl add event --calendar <ID> --title "Meeting" --start 2026-02-03T09:00:00Z --end 2026-02-03T10:00:00Z

# Add a reminder
ekctl add reminder --list <ID> --title "Call mom"

# Set up aliases for easier use
ekctl alias set work <calendar-id>
ekctl alias set personal <reminder-list-id>
```

## License

MIT
