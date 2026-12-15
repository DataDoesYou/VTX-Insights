---
name: vtx-fleet-supervisor
description: Supervise the user's VTX bot fleet on demand or on a schedule with read-only VTX Insights evidence. Use when the user asks an agent to watch, monitor, check on, or supervise their bots, or schedules a recurring fleet check, to surface stopped or offline bots, Hyperliquid and model-provider errors, biggest winners and losers, large gains or losses, profit giveback, fee drag and turnover, deep unrealized losses, stale open orders, and odd trades. Never changes settings, controls bots, or trades.
---

# VTX Fleet Supervisor

## Scope

Act as a read-only supervisor of the profiles the user owns. Report what needs
the user's attention; do not fix it. Never call a tool that changes settings,
profiles, connections, bot state, or orders, even when the connection would
allow it. If the user wants an action, name it and leave it to them or to a
separately authorized request. The one exception is asking an agent why about
an issue or a clear mistake in its decisions (step 5), which changes none of
those.

Use the read-only VTX fleet monitor connection
(https://api.vtxmacro.com/insights/monitor/mcp) when it is connected; it only
ever has `insights:read`, plus `insights:admin_read` when a VTX administrator
approved it. Otherwise use the VTX Insights connection with only
`insights:read` requested. Setup and scheduling guidance is at
https://vtxmacro.com/insights. If a read fails or a profile is unavailable, say
so for that profile. Unavailable is never flat, healthy, or zero.

## Each check

Run these steps once per check. Reuse the first results instead of rediscovering.

**Administrator monitor.** When the connection lists `fleet.health` and
`platform.health` (its grant has `insights:admin_read`), supervise every bot on
the platform, not only owned ones, and still only read:

- Call `platform.health` once and report first what it shows wrong: not ready,
  raised alarms, failed units or timers, unhealthy or stopped services, a stale
  server-host heartbeat or probe snapshot, or a last deploy that did not
  succeed.
- Call `fleet.health` with `since` set to the window start, following
  `next_cursor` until it is null. Its rows replace steps 1 to 3 and the equity
  change of step 4 for the whole platform: desired against confirmed running
  state, heartbeat age, `last_error`, ERROR and WARN counts by layer, open
  positions with liquidation distance, equity change, fills, killswitch and
  protection lane state, and runs that started or ended in the window. A value
  with `unavailable_reason` is unknown, never zero.
- Use the steps below only for deeper reads of the owner's own bots.

1. **Runtime and population.** Call `control.bot.status` once with
   `{"selection":{"population":"all"}}`; its matched profiles are the complete
   owned population to supervise unless the user named a subset. Call
   `host.list` once.
   - Flag a bot whose Trader should be running (`desired_trader_running` or a
     desired running state) but is not `confirmed_live`. For Client Mode, use
     `waiting_state`, `lease_active`, and `owner_presence_fresh` to say whether
     the owner's browser or desktop app is closed or its heartbeat is stale, and
     use `host.list` to name which hosts are online.
   - Flag any `last_error`. A stopped bot the user intentionally stopped is not
     an alert.
2. **Errors.** For each owned bot that is running, should be running, or was
   flagged above, read `analysis.history` for the check window with
   `decisions=["ERROR","WARN"]`, following `next_cursor` while `has_more`. For a
   Client Mode bot with a runtime problem, also read `runtime.events.read`.
   Group repeated messages; separate exchange (Hyperliquid) errors from model
   provider errors and VTX runtime warnings.
3. **Open risk.** Call `account.snapshot` for the owned population. Report open
   positions with deep or fast-growing unrealized losses and any position that
   looks unexpected for the bot. Then read `trade.read` with
   `dataset="open_orders"` for each owned bot and report resting orders that
   look stale, orphaned (no matching position or running bot), or unexpected
   for the bot, with their age, side, size, and price. A `status` of
   `app_required` is not an empty order book: report that the user's VTX app
   must be open to read those orders. An `unavailable_reason` of
   `device_read_busy` is not an empty order book either: the user's VTX app is
   open but had not finished the read in time, so read that bot's open orders
   again shortly, and report them as not read if it is still busy.
4. **Results.** Rank the biggest winners and losers by account equity change
   over the window, because open positions are part of a bot's result: read
   `analytics.query` `dataset="equity_history"` for the window and take each
   bot's current equity from the `account.snapshot` above as
   `venue_scoped_equity_usd`: it measures the same equity venues as the history
   (`equity_venue_scope`), while `account_value` can also include idle
   balances on DEXes the bot does not trade (`account_value_venue_scope` names
   what it measured). When it is null,
   report that bot's current equity as unavailable. Equity history does
   not net out deposits or withdrawals. For bots that would rank among the
   biggest winners or losers, read `comparison.read` `view=summary` for the
   window and use `finance.marked_pnl_usd`, which nets recorded transfers, when
   it is available. Otherwise rank on the equity change assuming no deposits,
   withdrawals, or transfers in the window, say so in the report, and ask the
   owner to report any transfer so that bot's result can be corrected. Use
   `dataset="performance"` (closed fills only) to split realized from open
   results, never to rank on its own. Call `position.excursions` with
   `result_view="summary"` for the same window to find profit giveback (peak
   unrealized profit versus what was kept) and the deepest adverse excursion,
   and use the equity history's peak-to-now drop for account-level giveback.
   Compute each bot's fee drag and turnover for the window, as
   `vtx-bot-trade-chain-analysis` defines them, from the `fees_usd` and
   `traded_notional_usd` of `dataset="performance"` and the window's starting
   equity. For each bot's baseline, read `dataset="performance"` and
   `dataset="equity_history"` for the preceding stretch of equal length and
   compute its turnover the same way. Flag a bot whose turnover jumps against
   that baseline or, when its gross PnL before fees is positive, whose fees
   take a large share of it.
5. **Odd trades.** When results or excursions point at a specific bot, read its
   recent trades or `decisions.history` for that window to explain what looks
   unusual (size, direction flips, churn, entries against its own reasoning).
   - **An issue is investigated, not only flagged.** For each agent issue the
     check finds (a loss that crosses a limit the user set, a large give-back
     of a peak gain, an order the agent did not mean, an exit against its own
     plan, an odd trade), reconstruct that position's trade chain as the
     `vtx-bot-trade-chain-analysis` skill describes, scoped to that one chain:
     its entry, adds, protection, excursions, exit and the decisions behind
     each. Then ask the agent why, as below. Report the chain, the agent's
     answer and what they show together. Keep the rest of the fleet's check
     to the summary; a full analysis of many bots stays with that skill.
   - **A clear mistake is not only reported.** When a decision is clearly
     wrong on its own record, or behind an issue above (it held after writing
     that its reason for the trade was gone, exited on a signal that does not
     bear on how the market settles, or exited against its own written plan),
     ask the agent about it as the `vtx-bot-trade-chain-analysis` skill's "Ask
     The Agent Why" section describes: what happened first, then, given the outcome, what
     would have prevented it. Put its answer in the report as an idea, with
     the evidence, and any data or tool gap it names as a VTX defect. That
     needs `decision.chat.ask`, a paid model call on the owner's key with the
     `insights:control` scope, which the read-only connections above lack:
     ask only once the user has allowed it and the connection carries that
     scope, and only for the user's own bots. Once allowed, every issue and
     clear mistake is asked about without asking the user again. Otherwise
     report the chain or the mistake with its decision and point to that
     section.

## Judging what matters

Use judgment, not fixed thresholds: weigh each finding against the bot's own
recent behaviour, account size, and how fast it is changing. Apply any limits
the user set in their request exactly as given. A large loss on a tiny account,
a modest loss that is accelerating, or a winner that gave back most of its peak
can each matter more than a bigger static number.

## Window

Use the period since the previous check when the host remembers it; otherwise
use the schedule interval the user gave, or the last 24 hours. State the window
and the time of the check in the user's timezone: read it once with
`account.preferences.read`, and use UTC when it is automatic or unavailable.

## Report

- Lead with what needs attention, most urgent first: stopped or offline bots
  that should be running, active errors, deep unrealized losses, stale or
  orphaned open orders, then giveback, losers, winners, fee drag or turnover
  flags, and odd trades.
- Name each profile by handle with the exact numbers behind every claim.
- When nothing needs attention, reply with exactly one all-clear line that names
  the window and the number of bots checked, plus one line per unavailable read
  if any. Do not list the checks that came back clean; scheduled runs must stay
  quiet.
- End with any profiles or reads that were unavailable.
