---
name: ekctl
description: macOS calendar and reminder management via CLI using EventKit. Use when the user wants to list calendars, view events, create events, add reminders, mark reminders complete, or manage calendar aliases. Triggers on requests like "show my calendar", "add an event", "create a reminder", "what's on my schedule", "list my reminders", or any calendar/reminder management task.
---

# ekctl

CLI tool for managing macOS Calendar events and Reminders using EventKit.

## Installation

```bash
brew tap schappim/ekctl
brew install ekctl
```

Requires macOS 13.0 (Ventura) or later. Grant Calendar and Reminders permissions when prompted.

## Quick Reference

```bash
# List all calendars and reminder lists
ekctl list calendars

# List events (requires --from and --to in ISO8601)
ekctl list events --calendar <ID|alias> --from 2026-02-01T00:00:00Z --to 2026-02-07T23:59:59Z

# List reminders
ekctl list reminders --list <ID|alias>
ekctl list reminders --list <ID|alias> --completed false

# Add event
ekctl add event --calendar <ID|alias> --title "Meeting" --start 2026-02-03T09:00:00Z --end 2026-02-03T10:00:00Z
ekctl add event --calendar <ID|alias> --title "Vacation" --start 2026-02-10T00:00:00Z --end 2026-02-12T00:00:00Z --all-day

# Add reminder
ekctl add reminder --list <ID|alias> --title "Call mom"
ekctl add reminder --list <ID|alias> --title "Pay bills" --due 2026-02-05T17:00:00Z --priority 1

# Complete a reminder
ekctl complete reminder <reminder-id>

# Delete
ekctl delete event <event-id>
ekctl delete reminder <reminder-id>

# Aliases (use names instead of UUIDs)
ekctl alias set work "CALENDAR-UUID-HERE"
ekctl alias list
ekctl alias remove work
```

## Workflow

1. **First run**: List calendars to get IDs: `ekctl list calendars`
2. **Set aliases** for frequently used calendars: `ekctl alias set work <id>`
3. **Use aliases** in commands: `ekctl list events --calendar work --from ... --to ...`

## ISO8601 Date Format

All dates use ISO8601 format: `YYYY-MM-DDTHH:MM:SSZ`

Examples:
- `2026-02-03T09:00:00Z` - 9 AM UTC on Feb 3, 2026
- `2026-02-03T00:00:00Z` - Midnight UTC on Feb 3, 2026

## Priority Values (Reminders)

- `0` - None
- `1` - High
- `5` - Medium
- `9` - Low

## Output

All commands return JSON with `"status": "success"` or `"status": "error"`.
