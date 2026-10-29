## The band

```
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│  FATAL  2 new errors · Fatal Uncaught Error: Call to undefined function foo() · src/Foo.php:42 ×3  Fix  Debug  Dismiss │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

It is framed like [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar)'s section. On a narrower screen it takes two rows, so the message keeps its room:

```
╭─────────────────────────────────────────────────────────────────────────────────────────────╮
│  FATAL  1 new · Uncaught Error: Call to undefined function shop_cart_items()                │
│                 wp-content/plugins/shop/cart.php:12 ×3        [ Fix ] [ Debug ] [ Dismiss ] │
╰─────────────────────────────────────────────────────────────────────────────────────────────╯
```

**Fix** sends the error and its stack trace to Claude. **Debug**, shown when [clawd-debug](https://github.com/itsomidho/clawd-debug) is installed and the error points at a PHP, Python or JavaScript file and line, opens that file in the debugger with a breakpoint on the line; press `t` there for a run with test data. **Dismiss** hides the band until the next new error. It sits with [clawd-guard](https://github.com/itsomidho/clawd-guard)'s band and [clawd-git](https://github.com/itsomidho/clawd-git)'s panel when you have them.

## Commands

| | |
|---|---|
| `/logs` | The new errors this session, newest first, and the files being watched |
| `/logs fix <n>` | Puts a fix request for error *n* in the prompt box, to send with Enter |
| `/logs clear` | Empties the list |
| `/logs off` / `/logs on` | Pauses or resumes watching for this session |

## wpdev

With a stack laid out as `<stack>/sites/<site>` and nginx logs in `<stack>/logs/nginx/<site>_error.log`, a session in a site (or a theme or plugin inside it) watches that site's `debug.log` and its nginx error log. File paths from inside the PHP container (`/var/www/<site>/…`) are shown from the project folder.
