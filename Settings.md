## Settings

Under `/config` → clawd-logs:

| Setting | Default | |
|---|---|---|
| Show from level | warning | `fatal`, `error`, `warning` or `notice` |
| Tell Claude | on | Attach new errors to Claude's tool results during a turn |
| Check every (seconds) | 2 | While Claude is idle; logs are also checked after each tool call |

## Config file

`~/.claude/clawd-logs.json` for every project, `.claude/clawd-logs.json` for one. The project's wins.

```json
{
  "sources": ["storage/logs/worker.log", "~/logs/php-fpm.log"],
  "minLevel": "error",
  "tellClaude": true
}
```

Relative paths are from the project folder.

## Every option

As `clawd-logs` declares them; set them in `/plugin` (or `/config`), or from a shell with `claude plugin configure clawd-logs@itsomidho`.

| Setting | Key | Default | What it does |
|---|---|---|---|
| Show from level | `minLevel` | `warning` | The least severe errors that show: fatal, error, warning (the default; hides notices and deprecations) or notice (everything). One of: `fatal`, `error`, `warning`, `notice`. |
| Tell Claude | `tellClaude` | `true` | When an error appears while Claude is working, add it to what Claude reads after its next tool call, so it notices what its change broke. |
| Check every (seconds) | `refreshSeconds` | `2` | How often the logs are checked while Claude is idle. They are also checked after each of Claude's tool calls. |
