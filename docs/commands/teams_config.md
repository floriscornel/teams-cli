## teams config

Read and write the config file

```
teams config [flags]
```

### Options

```
  -h, --help[=true|false]   help for config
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
* [teams config get](teams_config_get.md)	 - Print one config value
* [teams config list](teams_config_list.md)	 - Show the config file location and its contents
* [teams config set](teams_config_set.md)	 - Set one config value

