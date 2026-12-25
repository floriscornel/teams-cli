## teams user search

Search the directory for a person

### Synopsis

Search the directory with a startswith filter on displayName, falling back
to userPrincipalName and mail when nothing matches. A single quote in the
query is escaped by doubling it, which OData requires and the MCP never does
(PLAN.md:231).

```
teams user search <query> [flags]
```

### Options

```
      --all[=true|false]    fetch every page
  -h, --help[=true|false]   help for search
      --limit int           maximum number of users (default 25)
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

* [teams user](teams_user.md)	 - Search the directory and show users

