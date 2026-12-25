## teams calendar accept

Accept a meeting invitation

### Synopsis

Accept a meeting you were invited to. The organizer is notified unless
--no-notify is passed.

You cannot respond to a meeting you organize: Graph refuses it, so the CLI
does too, before sending anything.

```
teams calendar accept <event> [flags]
```

### Options

```
      --comment string           message to send with the response
      --dry-run[=true|false]     print the Graph request without sending it
  -h, --help[=true|false]        help for accept
      --no-notify[=true|false]   do not tell the organizer about the response
      --notify[=true|false]      tell the organizer about the response (default true)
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

