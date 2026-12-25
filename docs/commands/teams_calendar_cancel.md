## teams calendar cancel

Cancel a meeting you organize

### Synopsis

Cancel a meeting. Only the organizer can cancel; use `teams calendar
decline` to turn down an invitation instead.

Your attendees are told the meeting is cancelled.

```
teams calendar cancel <event> [flags]
```

### Options

```
      --comment string         message to send to the attendees
      --dry-run[=true|false]   print the Graph request without sending it
  -h, --help[=true|false]      help for cancel
      --yes[=true|false]       skip the confirmation prompt
```

### Options inherited from parent commands

```
      --jq string                filter JSON output through a jq expression (implies --json)
      --json[=true|false]        machine-readable JSON output
      --no-color[=true|false]    disable colours (also honours NO_COLOR)
      --no-input[=true|false]    never prompt; fail fast instead
      --profile string           profile to use (default: the configured default_profile)
      --quiet[=true|false]       suppress progress messages on stderr
      --read-only[=true|false]   refuse write commands
      --refresh[=true|false]     ignore cached names and resolve them again
  -v, --verbose count            verbose diagnostics on stderr (-v, -vv)
```

### SEE ALSO

* [teams calendar](teams_calendar.md)	 - List, show and search your calendar, and act on meetings

