## teams auth

Sign in, inspect the session and sign out

```
teams auth [flags]
```

### Options

```
  -h, --help[=true|false]   help for auth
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
* [teams auth login](teams_auth_login.md)	 - Sign in to Microsoft Teams with a browser or a device code
* [teams auth logout](teams_auth_logout.md)	 - Sign out and delete the cached tokens
* [teams auth status](teams_auth_status.md)	 - Show the signed-in account, its scopes and the token store

