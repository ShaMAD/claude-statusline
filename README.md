# claude-statusline

Configure your Claude Code statusline to show limits, directory, git info, reasoning effort and the skills a session has used

![demo](./.github/demo.png)

## Install

Run the command below to set it up

```bash
npx @kamranahmedse/claude-statusline
```

It backups your old status line if any and copies the status line script to `~/.claude/statusline.sh` and configures your Claude Code settings.

The settings entry includes `"refreshInterval": 30`. Claude Code reruns the
script on its own only when the main session has news, so without a timer the
limits stand still while the session waits on subagents. The limits come from
the usage endpoint as well as from Claude Code, since the endpoint counts
every session and subagent on the account. It is asked at most once a minute,
shared by all sessions.

## Skills block

Off unless you ask for it, so upgrading does not change your status line.
Create `~/.claude/statusline.json`:

```json
{
  "skills": true,
  "skills_limit": 3
}
```

```
Opus │ ✎ 25% │ my-repo (main) │ ● xhigh │ ✦ code-review,artifact-design,dataviz +2
```

`skills_limit` is how many names are shown, 1 to 10, 3 by default; the rest
become the `+N`. The `{"blocks": [..., "skills"]}` form used by
[mpiton/claude-statusline](https://github.com/mpiton/claude-statusline) is
accepted too, so a config written for either works.

Claude Code sends no skill list on stdin, so the names come from the session
transcript: a `Skill` tool call, or a slash command whose name matches an
installed skill or plugin command. That makes it skills the session invoked,
in the order it first invoked them, not skills available to it. Invocations
inside a subagent are not counted. Only the bytes appended since the last
render are read, so the block costs the same however long the session runs.

## Timezone

The `current` line displays the current time and zone after the reset time
(`· ◷ 14:01 MSK`). To display the current time and all reset times (`current`,
`weekly`, `extra`) in a specific timezone instead of the system timezone, set
`timezone` in `~/.claude/statusline.json`:

```json
{
  "timezone": "Europe/Moscow"
}
```

Both IANA timezone names (such as `Europe/Moscow`, `America/New_York`, `UTC`)
and UTC offsets (`+03`, `+03:00`, `UTC+3`, `+05:30`, `-05:00`) are accepted. When
the configured timezone differs from the system timezone, the system timezone
is shown in parentheses (for example `· ◷ 14:01 +03 (+05)`). If omitted or
invalid, the system timezone is used.

## Requirements

- [jq](https://jqlang.github.io/jq/) — for parsing JSON
- curl — for fetching rate limit data
- git — for branch info

On macOS:

```bash
brew install jq
```

## Uninstall

```bash
npx @kamranahmedse/claude-statusline --uninstall
```

If you had a previous statusline, it restores it from the backup. Otherwise it removes the script and cleans up your settings.

## License

MIT
