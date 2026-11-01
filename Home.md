Watches your project's error logs while you work with [Claude Code](https://claude.com/claude-code). New errors show above the prompt, grouped, with a **Fix** button. When an error appears while Claude is working, Claude reads it right after its next tool call, so it notices what its change broke, even when the page or command only said "There has been a critical error on this website".

![clawd-logs in a real session: a PHP fatal error lands in debug.log three times, the band above the prompt shows it once with ×3, and Fix hands it to Claude](https://raw.githubusercontent.com/itsomidho/clawd-logs/main/docs/logs.gif)

<sub>Recorded: the same fatal error is logged three times and shows as one row, ×3, with the file and line; **Fix** sends it, stack trace included, to Claude, which goes to find the missing function.</sub>

- **Finds the logs itself:** `wp-content/debug.log` (or Bedrock's `web/app/debug.log`) in the project or a folder above it, Laravel's `storage/logs/laravel.log`, and a [wpdev](https://github.com/itsomidho/clawd-logs/wiki/Usage#wpdev)-style stack's nginx error log for the site. Add any other file in a config file.
- **Only what's new:** each log is read from where it ended when the session started. A rotated or emptied log is read again from its start.
- **Grouped:** errors that differ only in values, ids, URLs or numbers are one line with a count, so 2,000 `Duplicate entry '…'` lines are one row `×2000`.
- **Levels:** fatal, error, warning, notice. Notices and deprecations are hidden by default.
- **Tells Claude:** errors that appear during a turn are attached to what Claude reads after the tool call that caused them, with the first one's stack trace. Errors from before the turn are not.

## In this wiki

- [Installation](https://github.com/itsomidho/clawd-logs/wiki/Installation): install, update, uninstall, and install problems
- [Usage](https://github.com/itsomidho/clawd-logs/wiki/Usage): what it shows and how to use it
- [Settings](https://github.com/itsomidho/clawd-logs/wiki/Settings): every option
- [Troubleshooting](https://github.com/itsomidho/clawd-logs/wiki/Troubleshooting): when something does not look right
- [Development](https://github.com/itsomidho/clawd-logs/wiki/Development): tests, working copies and releases
- [Changelog](https://github.com/itsomidho/clawd-logs/wiki/Changelog): every release

## The clawd family

| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
