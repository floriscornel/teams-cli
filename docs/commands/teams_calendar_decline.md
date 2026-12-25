## teams calendar decline

Decline a meeting invitation

### Synopsis

Decline a meeting you were invited to, optionally proposing a different time
with --propose.

Declining moves the event to Deleted Items, so it leaves your calendar.

```
teams calendar decline <event> [flags]
```

### Options

```
      --comment string           message to send with the response
      --dry-run[=true|false]     print the Graph request without sending it
  -h, --help[=true|false]        help for decline
      --no-notify[=true|false]   do not tell the organizer about the response
      --notify[=true|false]      tell the organizer about the response (default true)
      --propose string           propose a new time as <start>/<end>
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

