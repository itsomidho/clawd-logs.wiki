Every release of clawd-logs, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-logs/releases).

## v0.2.2 · 2026-10-29

- On a narrow screen the band takes two rows: the message across the first, the file and line, the count and the buttons on the second, so the message is no longer cut to a few words. A wide screen keeps the one row.

## v0.2.1 · 2026-10-29

- The band fits its row at any width: the message is cut with … to leave room for the file and line, the count and the buttons, instead of wrapping onto a second line with a gap in the middle.

## v0.2.0 · 2026-10-28

- With clawd-debug installed, an error that points at a PHP, Python or JavaScript file and line gets a Debug button: it opens the file in the debugger with a breakpoint on that line.
- The level shows as a chip; the band uses the family frame.
- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.1.1 · 2026-10-26

- **Framed band:** the band above the prompt has a round, dim border, like clawd-statusbar's section.
- **file:line stays readable:** on a narrow screen the message is cut first; a long path is cut from the middle, keeping the file name.

**Full Changelog**: https://github.com/itsomidho/clawd-logs/compare/v0.1.0...v0.1.1

## v0.1.0 · 2026-10-22

- First release: watches your project's error logs while you work with Claude Code.
- **Finds the logs itself:** WordPress's `wp-content/debug.log` (or Bedrock's `web/app/debug.log`), Laravel's `storage/logs/laravel.log`, and a wpdev-style stack's nginx error log for the site; add other files in `.claude/clawd-logs.json`.
- **Only what's new,** grouped: repeats that differ only in values, URLs or numbers are one line with a count. Notices and deprecations are hidden by default.
- **A band above the prompt** with the newest error, **Fix** (send it to Claude) and **Dismiss**.
- **Claude hears about it:** an error that appears during a turn is attached to the result of the tool call that caused it, with the first one's stack trace.
- `/logs` lists the session's errors; `fix <n>`, `clear`, `off` and `on`.
