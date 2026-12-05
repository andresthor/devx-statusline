<h3 align="center">
  devx-statusline
</h3>

<p align="center">
  Live context, cost, and session timing in your Claude Code statusline.
</p>

```
  18% ◼◼◼◼◻◻ ◻◻◻◻ 185k/1M  12t $4.2  ◷ ══─── 1:22 • ◉ ══─── 13m • Opus 5 ●●●○○ high  work  ◷ 14:07
  ~/projects/my-app  ⎇ main • Σ $19.1·day • Σ $284.0·mo
```

## Features

- **Two lines instead of one**: session state on top, location and spend below
- **Context bar that adapts to the window**: splits at 256k on 1M-token models
  so a normal session still moves it
- **Costs computed locally** from Claude Code's own session logs, with no
  network calls, ever
- **Three cost horizons**: this session, today, and a rolling 30-day, 7-day, or
  billing-period window
- **Per-model pricing**: a `⚠` appears when a model isn't in the table yet
- **Works on plans without published usage limits**: falls back to wall-clock
  and API-time bars for the session
- **Per-account labels** on line 1, and **PR and worktree awareness** on line 2
- **Never raises**: a malformed payload drops one element instead of replacing
  your statusline with a traceback
- **Python 3.11+, standard library only**: no dependencies, no build step, no
  Nerd Font

&nbsp;

## Install

Ask Claude Code to do it:

> Install the statusline from https://github.com/andresthor/devx-statusline

<details>
<summary>By hand</summary>

Copy the folder and point Claude Code at it:

```bash
git clone https://github.com/andresthor/devx-statusline
cp -R devx-statusline/statusline ~/.claude/hooks/devx-statusline
```

Then add this to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "python3 ~/.claude/hooks/devx-statusline"
  }
}
```

</details>

Start a new Claude Code session and the statusline appears. There is no config
file to create: everything has a working default.

&nbsp;

## Configuration

Optional. Copy `config.example.toml` to `config.toml` in the installed folder
and uncomment what you need, or ask Claude Code to change a setting. The ones
people reach for first:

- `instance_label`: a short orange label on line 1, to tell a personal and a
  work account apart
- `cost_window`: the second total on line 2, `"month"`, `"week"`, `"billing"`,
  or `""` to hide it
- `day_start_hour`: when the daily counter resets
- `[components]`: hide any single element

&nbsp;

## Documentation

- [Reading the statusline](docs/reading-the-statusline.md): every element on
  both lines, the PR glyphs, and what `⚠` means
- [Configuration](docs/configuration.md): settings, defaults, and where the
  config file lives
- [Costs](docs/costs.md): where the numbers come from and how far to trust them

&nbsp;

## Uninstall

Remove the `statusLine` block from `~/.claude/settings.json` and delete
`~/.claude/hooks/devx-statusline`.

## License

MIT, see [LICENSE](LICENSE).
