# Reading the statusline

```
  18% ◼◼◼◼◻◻ ◻◻◻◻ 185k/1M  12t $4.2  ◷ ══─── 1:22 • ◉ ══─── 13m • Opus 5 ●●●○○ high  work  ◷ 14:07
  ~/projects/my-app  ⎇ main • Σ $19.1·day • Σ $284.0·mo
```

## Layout

```
Line 1:  [⚠]  [context]  [turns $session]  [usage or duration]  • [model effort]  [label]  [◷ last reply]
Line 2:  [cwd]  [branch]  [worktree]  [pr]  • [Σ today]  • [Σ window]  • [↑ behind]
```

The `[worktree]` and `[pr]` slots only appear when relevant — no worktree or
open PR and line 2 stays as before. In a worktree the `[cwd]` slot is dropped:
the directory is named after the branch, so the two would say the same thing.

## Line 1 — how this session is going

| Element | Meaning |
| --- | --- |
| `18% ◼◼◼◼◻◻ ◻◻◻◻` | Context used. Filled blocks go green → yellow → orange → red as it fills. |
| `185k/1M` | Tokens used out of the model's context window. |
| `12t` | Messages you've sent in this session. |
| `$4.2` | What this session has cost so far. |
| `◷ ══─── 1:22` | How long the session has been open (wall clock). |
| `◉ ══─── 13m` | How much of that was spent waiting on Claude. |
| `Opus 5  ●●●○○ high` | The model in orange, and a five-dot meter for its reasoning effort, from `●○○○○ low` to `●●●●● max`. Corti models render in their brand lime instead. |
| `work` | Your label for this account, in orange. Off unless you set one. |
| `◷ 14:07` | When Claude last replied. |

### The context bar

The bar adapts to the window. Smaller models get a single fill bar. On
1M-token models it splits at 256k into a fine-then-coarse bar, so a normal
session moves the bar instead of sitting at one filled block all day. On models
Claude Code doesn't recognize (proxied models), occupancy is recovered from the
session log.

### Usage limits or session duration

On plans that publish usage limits, the two duration bars are replaced by your
actual limit usage — a 5-hour window and a 7-day window, each with a percentage.
On plans without published limits (enterprise, typically) you get the session
duration bars shown above: wall-clock and API time for the current session.

### The account label

The label is for running more than one account. If you have a personal Claude
Code account and a work one, give each a different `instance_label` (see
[configuration](configuration.md)) and every window tells you which is which.
With one account, leave it unset and nothing shows.

### The ⚠ indicator

Occasionally a `⚠` appears at the far left of line 1. That means the built-in
price list needs updating — a model isn't in the table yet, or a dated price
change is due. See [CLAUDE.md](../CLAUDE.md), or just tell Claude Code "the
statusline is showing a warning" and it will handle it. More in
[costs](costs.md).

## Line 2 — where you are and what you're spending

| Element | Meaning |
| --- | --- |
| `~/projects/my-app` | Working directory. Clickable in most modern terminals. |
| `⎇ main` | Current git branch. |
| `[fix-bug]` | Worktree name, when the session runs in one. Shown only when it differs from the branch. |
| `✓ #1234` | The current branch's PR, with its review state. Clickable to open the PR. |
| `Σ $19.1·day` | Everything you've spent today, across all projects. |
| `Σ $284.0·mo` | Same, for the last 30 days. Set by `cost_window`: 30 days, 7 days, or your billing period (which needs `billing_start` or `billing_day`). |
| `↑ 3` | Your checkout is 3 commits behind its upstream. Only for git installs, and only as current as your last `git fetch` — the statusline never fetches. |

### PR review state

The PR glyph reflects its review state:

| Glyph | State |
| --- | --- |
| `✓ #1234` | Approved (green) |
| `↻ #1234` | Changes requested (peach) |
| `⧖ #1234` | Pending review (yellow) |
| `☐ #1234` | Draft (muted) |
