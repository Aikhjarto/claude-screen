# claude-screen

Start [Claude Code](https://claude.com/claude-code) sessions at boot, each in a
detached `screen` of its user, resuming a given conversation. Attach later with
`screen -r SCREEN` as that user.

```
claude-screen check NAME   exit 1 if screen SCREEN of the configured user already runs
claude-screen start NAME   run "claude --resume SESSION" in screen SCREEN as USER in DIR
claude-screen set NAME     write the session id of the claude now running in screen SCREEN into the config
```

One systemd instance per session: `claude-screen@NAME.service` reads
`/etc/claude-screen/NAME.conf` (see [example.conf](example.conf)):

| Key | Meaning |
|---|---|
| `USER` | user the session runs as (`runuser -l`, so with its login environment) |
| `DIR` | working directory, the project Claude Code opens |
| `SESSION` | session id for `claude --resume` |
| `SCREEN` | screen session name, default NAME |

`check` is the unit's `ExecCondition`: if the user already has a screen of that
name (started by hand), the unit does nothing. When `claude` exits, the screen
stays open with a shell. Stopping the unit ends the screen; the conversation is
on disk anyway.

`set NAME` finds the `claude` process in screen SCREEN of USER (by its `STY`)
and takes the session id from `~/.claude/sessions/<pid>.json`; run it after
starting a new conversation in that screen. The previous config is kept as
`NAME.conf.bak`.

## Installation

```
install -m 755 claude-screen /usr/local/sbin/
install -m 644 claude-screen@.service /etc/systemd/system/
install -d /etc/claude-screen
cp example.conf /etc/claude-screen/NAME.conf     # edit
systemctl daemon-reload && systemctl enable claude-screen@NAME
```

If the session needs other services first (e.g. a monitoring site it works in),
add a drop-in with `After=` for the instance or the template.

Note: Claude Code asks to trust the folder on every start when DIR is a home
directory; such a session waits for that answer until someone attaches.

## License

GPL-2.0, see [LICENSE](LICENSE).
