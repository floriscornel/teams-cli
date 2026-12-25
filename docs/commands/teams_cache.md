## teams cache

Inspect and clear the local cache

```
teams cache [flags]
```

### Options

```
  -h, --help[=true|false]   help for cache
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

* [teams](teams.md)	 - Search, read and post in Microsoft Teams from the terminal
* [teams cache clear](teams_cache_clear.md)	 - Delete the rebuildable cache (never tokens or config)
* [teams cache info](teams_cache_info.md)	 - List every local path with its size, entry count and age

