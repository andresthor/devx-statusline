# Where the cost numbers come from

Claude Code writes a log of every session to `~/.claude/projects`. This script
reads those logs, adds up the tokens, and multiplies by the published per-model
prices. Nothing leaves your machine, and nothing is sent to Anthropic or
anywhere else — no network calls, ever.

Pricing is per model. Cache rates are derived automatically from each model's
base input rate by fixed multipliers, so the price table only lists base input
and output prices. A few newer models price cache hits lower, and carry their
own cache-read multiplier. Models with a fast-mode tier have a second, separate
table of fast rates.

There are three cost horizons: this session (line 1), today, and a rolling
30-day, 7-day, or billing-period window (line 2). Pick the window with
`cost_window` in the [configuration](configuration.md).

## Caching

Parsed logs are cached in your temp directory, keyed by modification time, so
a render only re-reads files that changed. The first render after a reboot
rebuilds it and is slower.

## Two consequences worth knowing

- The totals are an **estimate**. They should track your real bill closely, but
  they are computed locally from published rates, not read from your account.
- Prices change. The `⚠` appears when you use a model the price table doesn't
  know, or when a price change recorded ahead of time in the table's watch list
  comes due. A rate change nobody recorded shows no warning, because the script
  never goes online. Fixing it is a one-line edit that Claude Code can make for
  you — see [CLAUDE.md](../CLAUDE.md).
