## teams unread

Show unread chats and the mentions you have not read

### Synopsis

Show what is waiting for you: chats whose newest message is newer than
their read watermark, and the messages that mention you. It never marks
anything read.

Both halves look at the last 24h by default; --since/--until change the
window and --all removes it, which lists every unread chat however old.

```
teams unread [flags]
```

### Options

```
      --all[=true|false]        every unread chat, however old (no window)
      --chats[=true|false]      only unread chats
  -h, --help[=true|false]       help for unread
      --mentions[=true|false]   only unread mentions
      --since string            window to look back over (default 24h; a duration or a timestamp)
      --until string            ignore activity newer than this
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

