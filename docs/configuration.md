# Configuration

Optional. Every setting has a working default, so there is no config file to
create unless you want to change something.

To change something, copy `config.example.toml` to `config.toml` inside the
installed folder and uncomment what you need:

```bash
cp ~/.claude/hooks/devx-statusline/config.example.toml \
   ~/.claude/hooks/devx-statusline/config.toml
```

A global alternative is `statusline.toml` in your Claude config directory
(`~/.claude/statusline.toml`, or under `$CLAUDE_CONFIG_DIR` if set). The
`config.toml` next to the script wins if both exist.

You can also ask Claude Code to change a setting for you instead of editing
TOML yourself.

## The most likely things to want

| Setting | Default | What it does |
| --- | --- | --- |
| `instance_label` | unset | Short orange label on line 1. Set a different one per account to tell them apart. |
| `cost_window` | `"month"` | The second total on line 2. `"month"`, `"week"`, `"billing"`, or `""` to hide it. `"billing"` also needs `billing_start` or `billing_day`. |
| `day_start_hour` | `0` | Hour the daily counter resets. Set to `6` so late-night work counts as the previous day. |
| `cumulative_cost_scale` | `100.0` | Dollar amount where the line-2 totals turn fully red. |
| `cwd_max_length` / `branch_max_length` / `worktree_max_length` | `40` / `32` / `24` | Caps on the variable-width parts of line 2, so a long branch name doesn't push the totals off screen. `0` disables. |
| `[components]` | all on | Turn individual pieces off — see the example file for the full list. |

Every option is documented inline in
[`config.example.toml`](../statusline/config.example.toml).
