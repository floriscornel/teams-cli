## teams auth status

Show the signed-in account, its scopes and the token store

### Synopsis

Show who you are signed in as, which scopes the current token carries (the
`scp` claim lists every consented scope), and where the token cache lives.

Exits 3 when the profile is not signed in or the refresh token is dead.

```
teams auth status [flags]
```

### Options

```
      --admin-request[=true|false]   print the admin-consent and redirect-URI changes to request
  -h, --help[=true|false]            help for status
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

* [teams auth](teams_auth.md)	 - Sign in, inspect the session and sign out

