## teams team show

Show one team

### Synopsis

Show one team. <team> is a team name, Team/Channel, a Teams link or an id.
Names are matched case-insensitively and resolved through the entity cache;
--refresh resolves them again.

```
teams team show <team> [flags]
```

### Options

```
  -h, --help[=true|false]   help for show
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

* [teams team](teams_team.md)	 - List and show the teams you belong to

