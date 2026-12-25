## teams chat list

List your chats, newest activity first

```
teams chat list [flags]
```

### Options

```
      --all[=true|false]      page through every chat (slow on a busy tenant: each page expands the members)
  -h, --help[=true|false]     help for list
      --limit int             maximum number of chats, newest first (default 50)
      --topic string          only chats whose topic contains this text
      --unread[=true|false]   only chats with unread messages
      --with string           only the 1:1 chat with this person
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

* [teams chat](teams_chat.md)	 - List, show, read and manage your chats

