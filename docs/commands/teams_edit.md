## teams edit

Edit a message you sent

### Synopsis

Edit a message's body (and, with --subject, its subject).

Only properties of the message are editable - the body, the subject and the
importance - which is what the delegated PATCH documents
(refs/graph/api-reference/v1.0/api/chatmessage-update.md:44-45). Attachments
cannot be added to an existing message, so this command has no --file flag.

```
teams edit <message> [text|-] [flags]
```

### Options

```
      --dry-run[=true|false]   print the Graph request without sending it
  -h, --help[=true|false]      help for edit
      --html[=true|false]      send the text as HTML, sanitized against the Teams allow-list
      --importance string      message importance: high or urgent (default normal)
      --md[=true|false]        treat the text as markdown (the default) (default true)
      --mention stringArray    person to mention (repeatable); the text must name them, e.g. @alice
      --subject string         subject line (channels and chats both store one)
      --team string            team the channel belongs to, when the reference does not say
      --text[=true|false]      send the text verbatim, without markdown or HTML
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

