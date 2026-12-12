---
name: vtx-bot-trade-chain-analysis
description: Reconstruct complete VTX bot trade chains to explain wins, losses, overtrading, low-liquidity entries, execution problems, settings-generation effects, and systemic failure modes. Use when the user asks why one or many bots are performing well or poorly, requests a deep bot review, wants recent settings judged only after they became effective, wants a prompt, setting, or model change tested with a decision replay or backtest before applying it, or needs evidence-backed keep, tune, pause, or optimization recommendations.
---

# VTX Bot Trade-Chain Analysis

## Outcome

Explain how settings and decision-time evidence became executions, fills,
positions, exits, fees, funding, and PnL. Distinguish repeatable bot problems
from adverse variance and recommend the smallest useful changes without
diagnosing from aggregate PnL alone.

Asking the agent is part of every analysis. Before concluding why an agent made
a decision that matters to the question, ask the agent itself with
`decision.chat.ask` on that decision (step 4), then check its answer against
the stored record. Its answer replaces guessing at its reasons; it does not
replace the record.

## Boundaries

- Keep the analysis read-only unless the user separately authorizes an exact
  settings, runtime, profile, connection, or trading action. The one write the
  analysis itself makes is asking the agent about its decisions
  (`decision.chat.ask`, step 4), once the user allows it.
- Resolve the requested population explicitly: owned profiles, named public
  handles or wallets, or the whole public platform.
- Use profile names in the answer. Do not expose internal IDs, credentials,
  tokens, or unauthorized private data. When an authorized owner explicitly
  requests exact retained prompts, responses, or reasoning—or those bytes are
  materially necessary—use the verbatim tool contract and state the scope.
- Treat model reasoning as evidence, not truth. VTX supplies tools and
  calculations but does not grade, correct, or rewrite the final analysis.
- Never impose a population, row, byte, history, or analysis-duration cap.
  Transport pages and artifact chunks are flow control only.
- Do not retrieve irrelevant data merely because it is available. Start with
  the complete cohort that can change the requested decision, then expand when
  a broader population is material or explicitly requested.
- Keep a completed-call ledger keyed by capability, selection, cutoff, view,
  and interval. Reuse returned evidence and never issue an identical call
  twice.

- Read [Analysis contracts](references/analysis-contracts.md) for generation
  attribution, activity and comparability, economic and systemic analysis,
  semantic compliance, market regime and news, Insights evaluation, and
  completion reporting. Read [Evidence contracts](references/evidence-contracts.md)
  before a durable or raw artifact, exact chain expansion, reasoning-body
  retrieval, execution/policy/excursion detail, counterfactual replay, or a
  performance verdict. If your host installed only this file, read them at
  https://raw.githubusercontent.com/DataDoesYou/VTX-Insights/main/plugins/vtx-insights/skills/vtx-bot-trade-chain-analysis/references/analysis-contracts.md
  and https://raw.githubusercontent.com/DataDoesYou/VTX-Insights/main/plugins/vtx-insights/skills/vtx-bot-trade-chain-analysis/references/evidence-contracts.md.
- A direct call that returns `delivery=artifact` has already completed that
  exact request. Consume its handle; never start the same request again through
  `analysis.start`.
- `decision.context` defaults to `execution_linkage=linked`, which silently
  drops HOLDs and every other decision without an execution record. Pass `execution_linkage=all` on every
  population-wide view; narrow it only for a literal executed/blocked claim, and
  name that population in the report.
- Treat complete server-computed compact metrics as population evidence, not a
  sample. Preserve zero-event profiles, included/excluded counts, denominators,
  source coverage, typed missingness, and conservation rows. Prompt delivery is
  not semantic compliance, and execution is not proof that an instruction was
  valid, compliant, or economically correct.
- Treat broken cursors, missing rows or chunks, count/hash mismatches, corrupt
  artifacts, authorization/schema errors, cutoff crossings, and incomplete
  transport as blockers for the affected claim. Keep unavailable, inactive,
  missing, false, and zero distinct, and never backfill current settings,
  inputs, account state, news, or market values into a historical decision.

- Judge cutoff drift from the explicit requested end, the result cutoff or
  effective end, and data-bearing business-row timestamps. A later job or
  artifact `data_cutoff`, `as_of`, `created_at`, authorization, invocation, or
  materialization timestamp is not business-data drift. When every business
  bound and row remains at or before the requested end, use the artifact; do
  not discard or narrow it because processing finished later.

## 1. Define The Question

Confirm or infer from the request:

- exact profiles or account population;
- one immutable cutoff and the requested time window;
- recent settings, prompt, model, scheduler, symbol, or variable changes that
  must define a new configuration generation; and
- the decision the user is trying to make.

Exact supplied handles identify the requested population but do not establish
whether the caller owns them. Before the first named-profile analytical call,
call `profiles.discover` exactly once, match every requested selector to its
`owned_by_caller` label, and pass the handles or wallets through the matching
exact `owned_profiles` or `public_profiles` selection. If any selector remains
unresolved, stop and report it instead of shrinking the population. Reuse that
resolved selection for the rest of the unchanged request and do not rediscover
it. When a route in this skill fully specifies the needed calls, do not call
`help.search`, `list_mcp_resources`, `read_mcp_resource`, a capability catalog,
or any other Help/schema-discovery surface before starting that route.

Restate the literal question and its required claims, select one route, and
stop when those claims are answered. Do not widen the route to chase adjacent
findings; report material ones with their evidence and the change that would
address them.

Replay the exact selection and cutoff on every independent profile-scoped call.
Do not assume `scope=profile` selects a named profile. A same-thread follow-up
inherits only the exact selection, cutoff, interval, symbols, and scenario
values already established; never infer new thresholds or broaden the
population, reuse completed evidence, and run only the missing claim-specific
view. A follow-up about current state (now, still, live, or an open
position) moves the cutoff to now: read `account.snapshot` again and label
earlier results with their cutoff instead of presenting them as current.

Every `positions.episodes` `window_matrix` or `event_detail` request is a
deterministic known-large read. Start it directly through `analysis.start`
with no synchronous probe, then consume its immutable artifact. References
below to calling, completing, or consuming those views inherit this rule.

## 2. Establish Performance And Generations

A bot's current success is its cashflow-adjusted marked equity: realized and
unrealized PnL net of costs, including open positions without a closing fill.
Lead every performance verdict with that equity result. Closed-trade metrics,
win rates, and campaign detail explain how the equity was earned; they never
replace or discount it, including for possible future giveback or because gains
predate the comparison window. To explain that equity, keep three economic
views distinct:

- **Requested period:** cashflow-adjusted marked account return includes the
  change in unrealized PnL. Read it from `comparison.read view=summary` with the
  same selection, `start`, and `end`: each profile's `finance.marked_pnl_usd` is
  end minus start equity minus net cashflows, and `finance.return_pct` divides it
  by account capital; `performance_status` and `unavailable_reason` say when
  either is unavailable. When it is unavailable because transfer history is
  incomplete, `performance_status` is `equity_change_cashflows_unverified` and
  `finance.equity_change_usd` gives end minus start equity (when the window
  ends now, use `account.snapshot` `venue_scoped_equity_usd`, the same
  venue scope as the history, never `account_value`, which can also
  measure other DEXes); it holds only assuming no
  deposits, withdrawals, or transfers in the window, so state that assumption. Reconcile realized PnL plus ending minus starting
  unrealized PnL, fees, funding, and other material account components on the
  same equity boundary. Do not subtract costs already included in a source.
- **Open at cutoff:** enumerate every selected profile's open positions,
  including inherited positions and those with no fills during the period.
  Report symbol, direction, quantity/notional, entry and mark prices, unrealized
  PnL, account equity, and exposure/equity where available. Use the latest
  retained decision-time position and account state at or before the cutoff
  from `decision.context`; use `account.snapshot` only when the cutoff is now,
  because it reports each bot's latest reported state, as of its `observed_at`. State freshness and missingness;
  unavailable is not flat. The Trade page's Positions ROI is unrealized PnL
  over the bot's venue equity without that PnL, not margin ROE.
- **Campaign since entry:** for material winning and losing open positions,
  trace entry, adds, reductions, and HOLDs through the cutoff. Include realized
  reductions and remaining unrealized PnL, with covered costs, without requiring
  an exit. Label open campaigns ongoing; keep them out of completed-campaign win
  rates. Separate gains inherited at the window start from changes during the
  window and attribute actions to their actual generations. If entry history is
  unavailable, report the observed open result with partial attribution.

Reuse complete compact evidence and expand only the missing material view. Do
not add the current unrealized PnL stock to marked account or leaderboard PnL;
that double counts gains. Use supported account-capital denominators for ROI,
not margin, and never sum percentages across positions. Include these views in
the verdict so a short-window drawdown does not erase an earlier profitable
entry or successful scaling, while preserving the requested period unchanged.
Keep missing valuations and campaign history explicit rather than falling back
to closed trades as the verdict.

For ROI or model-performance comparisons with an established exact interval,
check readiness before costly matrix, invocation, or exposure scans, reusing
completed results. A route calling `comparison.read view=summary` reads each
profile's `roi_readiness` from it; otherwise run `view=roi_readiness` through
`analysis.start` with the same selection, `start`, and `end`, reusing any
since-change composite boundary. Inspect every profile's `comparable_anchors`,
`retained_marked_return_ready`, observed anchor offsets, and `streams` for ledger,
fills, and funding: status/reason, required and covered bounds, acquisition time,
wallet match, and uncovered prefix/suffix seconds. Unknown gaps remain unknown.
Readiness checks retained cutoff-visible anchors and coverage only; it computes
no ROI, scans no decisions/fills, and performs no exchange refresh. Complete
ledger coverage supports marked returns; fill/funding coverage separately
qualifies those components. Coverage certification does not establish correct
cashflow classification.

When transfer history is incomplete, assume the selected accounts had no
deposits, withdrawals, or transfers in the window and judge, compare, and rank
them on their equity change. State that assumption with the result and ask the
user to report any transfer so it can be accounted for. Use the bundled
`vtx-wallet-cashflow-check` skill only when the user reports a transfer or asks
to verify cashflows, and only from the user's local machine/network, never the
VPS or a server refresh. Retain original
cutoff-visible readiness and label later-acquired historical recovery separately
with its acquisition time, full-interval coverage, and wallet/pool scope. There
is no local-data import step in this route. Normalize deposits and sends by
sender/recipient and equity boundary; internal transfers are not new wallet
capital. A reported transfer replaces the no-transfer assumption for that
account and window.

Before any cross-profile or before/after performance attribution, apply the
**Activity And Comparability Contract** in
[analysis contracts](references/analysis-contracts.md). A composite result does
not waive that check, and missing evidence does not authorize new tooling or
production changes.

For trades since settings, configuration, or prompts changed, follow the
**Settings-Change Trade Review Route** below instead of the provenance-first
and matrix steps in this section. It starts from one `trade_chain.since_change`
job, and its boundary replaces any matrix-chosen start.

Otherwise, read complete change provenance first when recent configuration
changes matter. Identify when each material change became effective and do not
judge the new generation using earlier results.

Start `positions.episodes` with `result_view=window_matrix` and
`matrix_projection=compact` exactly once through `analysis.start` for the full
selection and cutoff.
Use `matrix_projection=full` only when a literal setting or input-cohort claim
requires the high-cardinality detail omitted by compact. When recent changes define the requested cohort,
resolve each selected profile's latest relevant material change and keep
qualifying timestamps within the advertised material-change lookback. If exactly one qualifying timestamp
remains, use it as `adaptive_start`; if multiple remain, use their latest
timestamp (`max(timestamps)`) as the one shared `adaptive_start`. This includes
a single selected profile and a multi-profile selection where only one profile
changed recently. Never split the matrix by profile or change timestamp. If no
qualifying change remains, omit `adaptive_start` so the config-owned fallback
applies. For performance questions without change attribution, do not retrieve
change provenance solely to choose a window and omit `adaptive_start`. Verify
`source_load_count=1` and use the returned rolling, adaptive, and disjoint
windows without repeating them as separate calls.

When the user supplies exact custom periods, include them in the same matrix as
timezone-aware `custom_intervals` with explicit `end_inclusive` values. Verify
that `window_count` equals the returned standard, adaptive, and disjoint
windows plus `custom_count` and that there was one source load; use the one frozen cutoff
for a "to now" interval instead of issuing separate reads.

Compact and summary matrices report their `schema_version`. `detail_counts`
and omission reasons distinguish unrequested detail from missing evidence. Raw
enabled settings and ordered behavior runs are omitted; `generation_detail`
advertises full-projection paths `behavior_generations.settings_catalog` and
`behavior_generations.contiguous_runs`. Compact retains generation action
aggregates and group identities; summary omits those groups. Request full only
when the exact claim needs omitted settings, ordered runs, cohorts, or campaigns.
Economics, coverage, conservation, and inherited management remain complete.

For scaling questions, use `decision.context result_view=exposure_metrics`
with `execution_linkage=all`; inspect `metrics.by_profile[].scaling`. Report
position observations, unavailable profitability/headroom, profitable positions,
and the profitable-with-unit-headroom denominator before instruction counts or
executed additions. Profitability is retained estimated after-fee profit > 0;
headroom requires at least one global, asset, and per-prompt unit. Other limits,
collateral, and suitability are not inferred. Repeated HOLD observations are not
independent opportunities. Same-direction requests are not fills; executed adds
require explicit cutoff-visible Add Long/Add Short execution evidence. Maximum
position units and exposure/equity percentages are separate extrema, not one
snapshot. Compare actual capital-normalized exposure and matched conditions;
nominal unit differences alone do not invalidate a comparison. More adds or
higher exposure does not establish better ROI or a correct trading decision.

Use the matrix to compare:

- net and gross PnL, fees, funding, volume, win rate, expectancy, drawdown,
  completed campaigns, and open campaigns at the cutoff;
- instruments, directions, settings generations, sessions, and action
  sequences; and
- recent performance against non-overlapping earlier evidence without blending
  old and new settings.

Do not call every fill a trade. A campaign is the strategy outcome; fills are
execution accounting.

### Platform Aggregate Observability Route

When the question is an aggregate whole-platform asset, behavior-generation,
source-coverage, campaign, or execution-cost question:

1. Choose one explicit cutoff and call `analysis.start` directly for one
   `positions.episodes result_view=window_matrix` request with
   `matrix_projection=compact` (or `summary` when only overall, profile, and
   asset economics and coverage are needed) and
   `selection={"population":"whole_platform"}`. Do not make a synchronous
   probe, discover a ranked profile subset, or start a second position-episode
   source job.
2. Before parsing result data, persist the source handle, cutoff, scope,
   custom intervals, and planned query paths in the completed-call ledger.
3. Make `artifact.query` with `path=[]` the first artifact access. This commits
   the handle to query mode; never call `artifact.manifest` or download the full
   raw artifact for this aggregate question. Recursively query every needed
   disclosed object path, following `next_structure_offset`, then query a
   disclosed list parent for `available_index_range` before batching exact
   child paths. This discovery is stateless; earlier queries do not create
   index entries.
4. Retrieve only the complete compact matrix paths needed for the answer: window
   metadata, cohort and per-profile stream coverage, per-profile asset coverage,
   and window-local campaign metrics by profile/asset/generation. Preserve every
   returned zero-event profile and conservation row; targeted retrieval is
   transport selection, not analytical sampling.
   After the paths are disclosed, use `artifact.query_many` to retrieve several
   small indexed paths in one round trip or to stream typed predicates over one
   exact indexed list/object. A large predicate scan still examines every
   member of that parent, so submit the unchanged batch through `analysis.start`
   if it exceeds the response window. Continue an advertised filter page with
   its exact `next_match_offset`, and narrow the disclosed parent when the scan
   budget rejects it. Keep each returned path's exact versus structure
   projection and continuation separate. Use individual
   `artifact.query` for legacy unindexed artifacts or durable exact retrieval.
5. When execution cost is part of the question, call
   `execution.quality result_view=summary` separately with the same explicit
   cutoff and `selection={"population":"whole_platform"}`. This is the compact
   execution source; it is not a child path in the position-episode matrix
   artifact. Record and reconcile both calls without downloading execution
   detail rows.
6. If a targeted query itself becomes durable, keep the matrix source handle in
   query mode and treat the query-result handle as a separate artifact. Record
   it before parsing and follow its advertised manifest/resume contract without
   changing the original handle's retrieval mode.

Platform scope never authorizes private profile data.
Do not retrieve an all-history event ledger, raw decision reasoning, or complete
artifact for this route unless a separate causal question genuinely requires
exact chains. If it does, start that expansion as a separate, cutoff-identical
request and state the unresolved claim first.

For fleet-wide premature-close, same-candle reversal, or unchanged-evidence
questions, use `decision.context result_view=adjacent_transition_audit` with
`execution_linkage=all` and an exact start and end before requesting raw
reasoning. It returns the complete
selected non-HOLD transition population with the preceding same-profile/symbol
typed action, body-free candle-identity delta, reasoning availability, and
cutoff-safe execution outcome.

### Settings-Change Trade Review Route

When the user asks to review trades since settings, configuration, or prompts
changed:

1. Read current settings with `settings.read view=current_bot_settings` and
   `result_view=enabled_only`.
2. Start one `trade_chain.since_change` request through `analysis.start` with
   the exact selection and cutoff, and consume its one immutable body-free
   artifact. Prompts are settings, so keep the default
   `change_kind=configuration_or_prompt` unless the user names only
   configuration or only prompt changes. Leave `scope` at its default, and do
   not set `changed_paths` or `discovery_start` unless the user narrows the
   change. Its exact
   retained boundary, effective-consumption prompt lineage, compact campaign
   economics, provider reliability, coverage, and conservation are the core
   evidence. If any selected profile lacks an exact boundary, preserve the
   typed missingness and do not infer an adaptive fallback.
3. Read `comparison.read view=summary` with the same selection and cutoff and
   the artifact's exact `shared_start` as `start`. It supplies the
   marked-equity verdict that leads the answer, which the since-change
   artifact does not carry.
4. Make any other read only for a named unresolved claim, with the same
   selection, cutoff, and `shared_start` as `start` (as `adaptive_start` for
   the matrix): `runtime.provenance change_causality aggregate_metrics` through
   `analysis.start`, the one full-selection `window_matrix` with
   `matrix_projection=compact`, `policy.evaluate summary`,
   `decision.context exposure_metrics`, `position.excursions summary`, or
   compact decision context. For open positions at the cutoff, read compact
   `decision.context context_rows` with `execution_linkage=all`,
   `content_view=audit`, and both include flags false. When the server says a
   read must start through `analysis.start`, rerun that exact request there and
   consume its artifact.
5. Complete the comparison and any other compact reads before starting ledger
   or reasoning expansion.
6. Start an `event_detail` ledger, scoped as **Reconstruct Complete Chains**
   describes, only when the compact reads leave a named row-level claim
   unresolved, such as exact event
   order across the change boundary or an inherited position, or when the user
   or host explicitly requests the complete ledger.
7. Wait for an exact user-supplied counterfactual scenario or threshold
   follow-up before calling `policy.replay`; never invent default replay inputs.

When a same-thread follow-up explicitly supplies a warning/critical threshold
pair after Max Drawdown, the six-hour window, selection, start, and cutoff were
established, inherit only that context and run exactly one
`policy.replay result_view=comparison` with `enforcement=hard`. Do this even
when the pair matches current settings: replay evaluates deterministic
enforcement, not configuration novelty. Do not infer a threshold pair from
settings or replay a policy/window-only question.

When this route needs exposure, make one synchronous
`decision.context exposure_metrics` attempt with `execution_linkage=all`. If it times out before returning an
artifact, recover that same exact request once through `analysis.start`; this
is one logical exposure request, not an executed-then-all expansion. That
general expansion rule applies only to `context_rows`, and a completed exposure
request must never be repeated. Treat
`policy.evaluate summary` as complete unless the user's literal question
explicitly asks for a per-decision enforcement audit; a nonzero or unavailable
summary value alone does not justify `decision_rows`. After the compact reads
and any ledger, make at most one optional `decision.context context_rows`
expansion for the general settings-change review, and consume it completely
before starting another job. Before starting it, name the exact unresolved
claim in the working analysis. If the compact evidence already answers every
material claim, stop without a ledger or reasoning expansion.

Current settings are current state, not historical generation authority. Use
enabled path/catalog, behavior hash, and prompt hash metadata for generation
comparison. Do not treat disabled, unset, inherited, or UI-only values as active;
request the complete settings view only when an exact raw value or prompt body
can materially change the claim.

For this route, call `execution.quality` only when the user explicitly asks
about execution, fills, fees, failures, or latency, or when compact ledger
evidence leaves a material execution question unresolved. Call
`market.history` only for an explicit candle or market-path question, or when
the excursion summary leaves material path ambiguity. Expand complete decision
reasoning only after compact evidence identifies a material unresolved claim.

### Campaign-Loss And Systemic-Problem Route

When the user asks why a bot lost and whether the problem is systemic, without
asking for settings-change attribution:

1. Resolve the exact requested profiles, one cutoff, and any investigation
   start already supplied by the user, host, or existing thread. If no explicit
   handle was supplied, discover the intended public comparison population
   once. Never invent an investigation start from an unrelated settings change.
2. Call the one full-selection `window_matrix` with `matrix_projection=compact`
   and `adaptive_start` omitted.
   Do not call change provenance merely because this is a performance question.
   If no investigation start was already established, use the returned
   `standard_windows.all.complete_metrics.time_coverage.first_event_at` as the
   exact investigation start. If it is null, report that no retained campaign
   exists instead of issuing a schema-invalid excursion request.
3. Call direct `comparison.read view=summary`, direct `execution.quality
   summary` with `decision_target_settings=omit`, and direct
   `position.excursions summary`, using the exact established investigation
   start, selection, and cutoff. The comparison summary supplies the
   marked-equity verdict on whether and how much each bot lost. Execution
   summary is material here because it separates execution failure from
   strategy failure even when the user did not mention fills explicitly.
4. Complete the matrix and all three summaries first. Start an `event_detail`
   ledger, scoped as **Reconstruct Complete Chains** describes, only when they
   leave a named campaign-level causal claim unresolved or the user or host explicitly
   requests the complete ledger, then consume it completely.
5. Start one complete `decision.context context_rows` reasoning audit with the
   same established investigation start, `execution_linkage=all`,
   `content_view=audit`, and `include_reasoning=true` only when decision logic
   can change the verdict or the user or host explicitly requests it, after the
   compact reads and any ledger, and consume it completely.

Compare losing campaigns with profitable counterexamples and explicit
zero-event profiles, from compact campaign economics or the ledger when one was
needed, before calling the behavior systemic. Do not add
runtime provenance unless the literal question asks for change attribution.

### Run And Drawdown Attribution Route

When the user asks which periods went well or badly and why (a settings or
prompt change, a market regime change, a VTX or model outage, guidance in the
prompt, or how positions were closed), for one bot, an account, or the
platform:

1. Start `period.attribution` through `analysis.start` with the exact
   selection, `start`, and cutoff. It splits equity into runs and drawdowns and
   overlays settings and shared-prompt changes, balance flows, traded symbols'
   moves, Hyperliquid read degradation, closing PnL by exit type and by guidance
   present in the deciding prompt, and model, runtime, and inference failures.
2. Read `aggregate.periods` first, then each profile's `periods` for the
   periods that change the answer. `likely_causes` ranks correlation only;
   confirm a named cause with the route that owns it (settings change, exit
   timing, execution quality) before stating it as the reason.
   Before naming a cause for a run or drawdown, check the period's
   `closes.opened_before_period` and `largest_closes`: a realized spike may be
   a much older position being closed, not something that happened in the
   period (`inherited_position_realized`).
3. Treat `profile_days_unavailable`, `status: unavailable`, and
   `population_complete: false` as missing evidence, never as zero.

### Gain-Giveback And Exit-Timing Route

When the user asks whether one campaign gave back gains or exited late:

1. Resolve the exact requested profiles, campaign symbol, campaign start, and
   one cutoff from the user, host, existing thread, or retained matrix. Do not
   rediscover an exact profile selection that is already established.
2. Complete one full-selection `window_matrix` with `matrix_projection=compact`,
   `adaptive_start` omitted, and the campaign interval as one `custom_intervals`
   window (`window_matrix` takes no top-level `start`), then call direct
   `position.excursions summary` and direct `execution.quality summary` with
   `decision_target_settings=omit` for the exact campaign symbol and
   selection, `start` at the campaign start, and `end` at the pinned cutoff,
   not the campaign's last fill: the summaries need the history through the
   cutoff to account for the whole campaign.
3. Complete the matrix and both summaries before starting any durable
   expansion. Then retrieve only what the claim still needs, or what the user
   or host explicitly requests, and consume each completely: the exact
   campaign's `position.excursions episode_rows` and cutoff-pinned fully
   completed `market.history` candles when exact path or timing is material,
   and an `event_detail` ledger for the campaign interval when exact event
   order remains unresolved.
4. When decision logic can change the verdict, or the user or host explicitly
   requests it, start exactly one `decision.context context_rows` audit for the
   campaign through `analysis.start` with `execution_linkage=all`,
   `content_view=audit`, `include_reasoning=true`, and
   `include_candle_coverage=false`; consume it completely. Do not make an
   `executed` precursor or repeat the reasoning request.

For this route, the matrix and both summaries must complete before any durable
call starts. Make at most one all-linkage reasoning request and no executed
precursor.

For a claim that the campaign gave back gains, use only the exact
`actual_position_path.confirmed_profit_giveback_usd` aggregate. Its eligible
rows require confirmed positive MFE. Do not count legacy `giveback_from_mfe`
as profitable campaigns: it is a generic confirmed peak-to-exit delta that can
include a never-profitable loss that merely worsened. Keep confirmed and
possible MFE/MAE, candle gaps, boundary uncertainty, and exit efficiency
explicit. Decision-to-fill elapsed
time can separate decision delay from end-to-end execution delay, but it is not
pure exchange latency and unavailable pre-trade spread or slippage stays
unavailable.

### Execution-Quality And Cost Route

When the user asks whether a specific loss was caused by fills, fees, failures,
or latency and the exact profiles, loss symbols, investigation start, and cutoff
are already established:

1. Reuse the exact supplied selection, loss symbols, investigation start, and
   cutoff. Do not call `profiles.discover`, broaden the cohort, or replace the
   established interval with a settings-change boundary.
2. Call exactly one full-selection `window_matrix` with
   `matrix_projection=compact` and `adaptive_start` omitted. Call direct
   `execution.quality summary` with
   `decision_target_settings=omit`, the exact selection, investigation start,
   and cutoff, but no `symbols` filter. When decision context is material or
   explicitly requested, call direct `decision.context context_rows` for the
   exact loss symbols with `execution_linkage=executed`, `content_view=audit`,
   `include_reasoning=false`, and `include_candle_coverage=false`, replaying the
   same selection, start, and cutoff.
3. Complete the matrix, execution summary, and any compact decision context
   first. Start one `execution.quality detail_rows` request through
   `analysis.start`, again with `decision_target_settings=omit`, the same
   selection, start, and cutoff, and no `symbols` filter, only when raw
   execution rows or target-versus-executed evidence can change the answer or
   the user or host explicitly requests them. Consume the complete artifact.
4. Do not retrieve an event ledger or decision reasoning unless a separate
   causal question makes that evidence material.

Inspect the relevant exact-symbol groups and rows returned by each complete
`execution.quality` population. Loss symbols narrow only the
`decision.context` request; they are not accepted execution-quality arguments.

For this route, decision-to-fill timing is only retained end-to-end elapsed
time, not pure exchange latency. When no pre-trade BBO or reference price was
retained, spread and slippage are unavailable, not zero.

### Guardrail Effect And Max-Drawdown Replay Route

When the user asks whether a guardrail blocked or warned, with an exact
selection, investigation start, and cutoff already established:

1. Reuse the exact selection, investigation start, and cutoff. Do not call
   `profiles.discover`, Help, or schema discovery.
2. Call one `settings.read current_bot_settings` when current configuration is
   material, then direct `policy.evaluate summary` with the same selection,
   start, and cutoff.
3. Complete the compact calls first. Start one `policy.evaluate decision_rows`
   request through `analysis.start` with the same selection, start, and cutoff
   only when per-decision enforcement, evidence mode, comparator, threshold, or
   incomplete reason is material, or the user or host explicitly requests it.
   Consume its complete artifact exactly once.
4. Only when the user supplied an exact counterfactual, and after the compact
   evidence and any decision rows are complete, call exactly one direct
   `policy.replay result_view=comparison` with the same selection, start, and
   cutoff. Build the advertised versioned scenario only from the user's values;
   its `scenario_version` is the string `"2"`. For example, a 1.5/2.5 over six
   hours Max Drawdown comparison is
   `{"scenario_version":"2","scenario_type":"max_drawdown","window_hours":6,"warning_pct":1.5,"critical_pct":2.5,"enforcement":"hard"}`.

Keep observed retained, observed repair, unavailable, and recomputed replay
evidence separate. A prompt restriction is not a deterministic block, and a
completed-candle count proves nothing without an active applicable
machine-readable rule.

### Exposure, Scaling, And Re-Entry Route

When the user asks whether a bot overtraded, added, or re-entered without new
evidence and the exact selection, investigation start, and cutoff are already
established:

1. Reuse the exact supplied selection, established start, and cutoff. Do not
   call `profiles.discover`, Help, schema discovery, or `market.history` unless
   a separate explicit candle or market-path question makes it material.
2. Call exactly one full-selection `window_matrix` with
   `matrix_projection=compact` and `adaptive_start` omitted. Call direct
   `decision.context exposure_metrics` with
   `execution_linkage=all`, `content_view=audit`, `include_reasoning=false`,
   and `include_candle_coverage=false`, plus direct `policy.evaluate summary`,
   replaying the same selection, start, and cutoff on both interval calls.
3. Complete the matrix, exposure metrics, and policy summary before starting
   any durable expansion. Then start only the expansions a named unresolved
   claim needs, or that the user or host explicitly requests, one at a time and
   each completely consumed: an `event_detail` ledger scoped as **Reconstruct
   Complete Chains** describes; one relevant `decision.context context_rows` request with
   `execution_linkage=all`, `content_view=audit`, `include_reasoning=true`, and
   `include_candle_coverage=false`; and one `policy.evaluate decision_rows`
   request with the established start. Replay the exact selection and cutoff on
   every call and consume each artifact exactly once.

Use policy evidence, not decision-context absence, to distinguish a warning,
deterministic block, or unavailable enforcement evidence. Every compact call
must be complete before each durable expansion starts, and one durable artifact
must be fully consumed before starting the next.

Use exact retained inputs and candle close/event times to distinguish genuinely
new evidence from duplicate evidence, thesis relabeling, or unsupported adds.
Preserve profitable trend scaling while testing whether concentration, loss
velocity, or re-entry controls remove a measured loss cluster.

Measure trading cost with each bot's turnover and fee drag over the window, as
defined under **Claim Labels**, against the gross result it earned. Take
traded notional from the price times size of the `event_detail` ledger's fill
rows and starting equity from the performance already established for this
window. Do not add calls to this route for them; when either is not in
evidence, report fee drag and turnover as unavailable.

## 3. Reconstruct Complete Chains

The platform aggregate route also skips this generic section unless a separate
causal question makes a ledger material.

Skip this generic section for the dedicated execution-quality and guardrail
routes above unless a separate causal question makes a ledger material. Reuse
every completed execution-quality call and never repeat it.

Outside the dedicated execution-quality route above, only when the user
explicitly asks about fills, fees, execution failures, or
end-to-end timing, or complete ledger evidence leaves such a material question
unresolved, start
`execution.quality result_view=summary` synchronously with
`decision_target_settings=omit`. Start
`execution.quality result_view=detail_rows` through `analysis.start` only when
complete raw execution rows or target-versus-executed evidence are material.

Use the summary's complete per-profile and exact-symbol fill, closing-outcome,
fee/PnL, execution/audit-category, and timing aggregates to identify the cohort
that can change the answer. Treat unavailable PnL, fees, and chronology as
unknown, not zero, and do not relabel decision-to-fill elapsed time as pure
exchange latency.

Use prospective attempt rows to distinguish prepared, send-started,
acknowledged, failed, retry, and outcome-unknown dispatches in Server and Client
Mode. Keep intent audits separate, retain legacy absence as unavailable, and do
not infer BBO, spread, or latency from nearest timestamps.

Raw expansion is never a default step. Retrieve `positions.episodes`
with `result_view=event_detail` through `analysis.start`, without a synchronous
probe, only for a named unresolved row-level causal claim or an explicit user
or host request, bounded to the smallest exact interval, campaign, profile, and
symbol that can resolve it. Omit `start` only for an explicit all-history claim
or when inherited exposure cannot be resolved from a narrower boundary.
Reuse one completed ledger for every interval it covers.

Select complete-chunk retrieval for this ledger: make `artifact.manifest` the
first access to its handle. That manifest call commits the handle to complete
mode, so never call `artifact.query` for it. Consume every advertised artifact
chunk exactly once in bounded batches, acknowledging consecutive `{ordinal,
content_hash}` rows through `artifact.resume`. Resume only from its durable
confirmed checkpoint and stop when it reports complete. Reconcile event,
canonical-fill, funding, linked,
ambiguous, unmatched, and manifest counts before making completeness claims.

For every `artifact.read`, branch on the returned `encoding`: encode `text` as
UTF-8 bytes when `encoding=utf-8`, or decode `base64_data` when
`encoding=base64`. Verify raw `byte_count` and `content_hash` before
acknowledging the chunk.

If your host runs tool calls inside a fresh code sandbox per step, follow
**Code-Sandbox Hosts** in [Evidence contracts](references/evidence-contracts.md)
and its dependency-free verification helper.

Trace each material campaign without gaps:

```text
settings generation -> analysis -> decision -> execution or block
-> canonical fill -> position change -> later decisions and HOLDs
-> reduction/exit or open at cutoff -> realized/marked result
```

Start from executed campaigns. Select losing and winning contrasts, both sides
of material change boundaries, and every suspected failure class. Selection
may reduce illustrations in the answer, never the complete cohort used for a
systemic claim.

## 4. Inspect Decisions And Market Context

Outside the dedicated gain-giveback/exit-timing and
exposure/scaling/re-entry routes above, start `decision.context` for entry,
exit, fill, slippage, latency, or timing questions with
`execution_linkage=executed`. Expand to `execution_linkage=all` when unexecuted
decisions or HOLDs can materially change the conclusion. When a decision must be
tied to the campaign it opened, managed, or closed, add
`include_position_episodes=true` (through `analysis.start`) instead of joining
by time: each execution then carries the canonical `position.<hash>` episode IDs
and realized campaign economics that `positions.episodes` and
`position.excursions` use.

After compact evidence identifies a material unresolved reasoning claim, use
exact start/end for the relevant campaign or complete cohort,
`result_view=context_rows`, `content_view=audit`, and
`include_reasoning=true` through `analysis.start`, then consume the complete
artifact. Add only advertised exact `settings_paths` needed by the question;
never guess or flatten a settings path. Use `content_view=verbatim` only when
exact stored prompt, response, or full-context bytes are necessary.

For model/provider reliability questions, first use `decision.context
result_view=model_reasoning_outcome_metrics` with `execution_linkage=all`
over the complete cohort. Compare
requested/actual primary and review lineage, fallback/retry/failure/parse/
refusal state, review changes, final action, execution linkage, and reasoning
availability. Keep `legacy_unknown` separate and expand exact text only for a
compact cohort that can change the conclusion.

Inspect:

- decision-time effective settings and dynamically defined variables;
- final reasoning and available Primary/Review reasoning;
- position, account, and market context available at that moment;
- linked execution, block, fill, or absence of execution; and
- whether repeated evidence, thesis drift, review behavior, or stale context
  affected the chain.

An Agent Mode decision's row carries `agent_evidence`: how many reads the agent
made through VTX, by capability, and how many outside pages and source lines
its host recorded. For each material entry, add, exit, and a HOLD that kept a
losing position, read what it used with `decision.evidence` and the row's
`decision_reference` (`include_read_answers=false` unless an answer's content
changes the claim). Its reads are VTX's record; its outside reads and sources
are reports, and its `evidence` is the agent's own untrusted words. Unrecorded
reads are unknown, not none. A decision made before its host recorded reads has
none to show. On an exchange whose markets settle (a binary contract), a
campaign the market ended closes at its settlement row with no decision, so
judge the last decision before it as the exit.

### Ask The Agent Why

For every decision that matters to the question (a loss, a missed opportunity,
an odd choice, a skipped market, an unusual check interval), ask the agent why
before concluding, in Standard and Deep mode alike:

- **Contract.** `decision.chat.ask` takes the owned `profile`, the exact
  `decision_reference` from `decision.context`, a `message`, a new
  `idempotency_key` per question, and optionally `timezone` (default `UTC`). The
  decision's own AI answers, with the decision's retained context: for a Deep
  decision, the agent's AI app; otherwise the historical final model (the one
  that actually answered, after any fallback), never the agent's current
  model. It saves the question and answer in that decision's Ask the Agent
  conversation, and never trades or changes settings. It needs the
  `insights:control` scope, which read-only access lacks, and is a paid model
  call, so ask the user once for both when the analysis starts. Owned agents
  only: public and other owners' agents cannot be asked.
- **Before asking,** read `decision.chat.read` for that decision: an earlier
  conversation may already answer the question, and every earlier message in it
  shapes the next answer.
- **How to ask.** One decision at a time, with neutral, non-leading questions:
  what it was looking for, what it considered and rejected and why, what would
  have changed its mind, and whether any data it wanted was missing or
  unreadable. Never give it the outcome or any hindsight before it answers;
  later questions in the same conversation see everything said before them.
- **Results.** A timeout or `in_progress` result is not a failure: retry with
  the same `idempotency_key`, which never starts a second model call, or read
  `decision.chat.read`, and use a new key only for a new question. A decision
  whose model ran only in the owner's browser needs `host_reference` from
  `host.list`, and its answer is read through `host.command.read`. When VTX
  refuses to ask a decision (its error says why, such as a model or AI app VTX
  cannot reach now), record the question as not answerable, use the
  decision's stored reasoning and, for a Deep decision, its
  `decision.evidence`, and never present your own reading as the agent's.
- **Using the answer.** It is a new answer about the decision, written after the
  fact, not the reasoning that made it. Check it against the stored record: the
  decision's reasoning, prompt and context, and for a Deep decision its reads.
  Where the answer and the record disagree, that disagreement is a finding.
- **A clear mistake is asked about, not only reported.** A clear mistake or
  inconsistency in a decision is one the record shows without hindsight: it
  held after writing that the reason for the trade was gone; it exited on a
  signal that does not bear on how the market settles (rain at other weather
  stations while the station the contract settles on stayed dry); it exited
  against its own written plan. For each one:
  1. ask what happened, with the neutral questions above, before it hears the
     outcome;
  2. after that answer, in the same conversation, give it the outcome and ask
     what would have prevented the mistake: what it would change in its
     prompt, in the data it was shown, or in its tools;
  3. record its answer as an idea for step 6, with the decision, its reasoning
     and the answer as evidence. A missing, wrong or unreadable figure or tool
     it names is a VTX data or tool defect: report it to VTX as one, apart
     from the ideas.
- **Cost.** Each question is a model call on the owner's own key or AI app
  subscription, plus the Server Mode call fee where the agent runs in Server
  Mode. Ask about the decisions that matter to the question, not every row.

Use `decision.context result_view=exposure_metrics` with
`execution_linkage=all` for complete max-exposure and retained trading-limit
arithmetic. Use `account.snapshot` for current positions, as of its
`observed_at`; unavailable does not mean flat.

Retrieve market history only for an explicit candle or market-path question, or
when excursion evidence leaves material path ambiguity. Do not call it merely
to validate an excursion summary. Preserve canonical symbols, verify candle
coverage, and use fills or executions for event timing. Candles alone do not
prove event order inside one interval.

## 5. Test The Mechanism

Derive hypotheses from complete chains, then measure each across the relevant
cohort and profitable counterexamples. Separate:

- signal or reasoning error;
- low liquidity, market-session, symbol, or regime mismatch;
- overtrading, rapid re-entry, scaling, reversal, or correlated exposure;
- sizing, leverage, stop, take-profit, and exit management;
- spread, slippage, fees, funding, latency, or rejected execution;
- runtime, provider, or stale-data failure; and
- ordinary adverse variance.

Retrieve `policy.evaluate result_view=summary` synchronously before making a
guardrail claim. Start the same request with `result_view=decision_rows` through
`analysis.start` only when a per-decision enforcement claim is material.

The summary keeps every selected profile explicit and separates evidence mode,
machine-rule state, effect, compliance, bounded execution category, incomplete
reason, and completed-candle evidence. Keep prompt restrictions, observed deterministic
blocks, observed repair, unavailable evidence, and recomputed replay evidence
distinct.

Use `policy.replay` only for deterministic counterfactual gates and thresholds,
with the advertised versioned scenario (`scenario_version` `"2"` and a
`scenario_type` of `tradability_threshold`, `loss_count`, or `max_drawdown`)
built only from the user's values. Use replay `event_detail` only when
individual transition rows can change the answer. For Max Drawdown, also report
candidate, trusted, and excluded point counts.
Wait for the user to supply the exact scenario or threshold, including its
window and enforcement when applicable; never invent or preemptively replay
default values before that question is asked.
Never describe a replay as live performance or add independent replay gains
together. For Max Drawdown, require each selected profile, its trusted current
wallet-assignment history counts, retained/recomputed status, and any
pre-window divergence that makes later events unobserved. Same-decision
request-local repair must remain distinct from retained and unavailable
evidence and must not write history. Test a combined recommendation with a
combined replay.

Treat replay causal fields as binding. If the overall comparison or relevant
profile has `causal_claim_allowed=false`, do not say the scenario would or
would not have changed the run. Report only `known_immediate_change` for the
evaluable recorded population, disclose the typed incompleteness, and state
that `first_divergence=null` is not proof of no effect.

Use `position.excursions result_view=summary` synchronously first. Start the
same request with `result_view=episode_rows` through `analysis.start` only when
exact campaign rows are material.

Use the summary for complete per-profile and exact ledger-market/market/basis
campaign coverage and extrema. Keep actual-position-path and closing-event
economics separate. Keep population completeness separate from exact-economics
completeness; quarantined or non-exact fills remain enumerable even when
excluded from exact campaign economics. Filter realized-PnL claims on
`economics_status` and price-path claims on `path_status`; `status` is their
union, so a market-history gap must not drop a final realized outcome.

Keep external news and bot-seen news separate. VTX serves no news to agents:
for any news, current or historical, search the web yourself. Whenever exogenous
historical news is material, independently research timestamped primary-source
external web evidence for market context. VTX news variables (`{news_telegram}`,
`{news_benzinga}`, and the retired `{news}`) are only bot-seen or
prompt-inclusion evidence, never a news source for your own analysis. Only
retained `decision.context` effective-input evidence can prove what entered a
historical bot prompt. Use `market.calendar` only within its returned
cached coverage, and keep event, publication, ingestion, decision, and
prompt-inclusion times distinct. Missing retention is not confirmed absence,
and external relevance never proves prompt inclusion. For market regime claims, follow **Market
Regime And News** in [analysis contracts](references/analysis-contracts.md).

## 6. Recommend The Smallest Useful Experiment

Use current settings and advertised evidence to recommend the smallest useful
experiment. Do not search Help or the writable schema merely to name a
read-only recommendation. Discover the writable schema only when the user
explicitly asks for a concrete settings change; then map each supported
mechanism to the least disruptive existing setting, prompt rule, scheduler
change, symbol-universe change, or agentic variable.

For every recommendation, state:

- current and proposed behavior;
- mechanism and supporting chains;
- confidence and evidence limitations;
- profitable behavior that must be preserved;
- collateral risk; and
- a prospective checkpoint measured only after the change becomes effective.

Use `High confidence` only when detailed chains, a material cohort, profitable
counterexamples, and validation agree. Use `Do not change yet` when the sample
or generation is too new.

### Decision Replay Route

Use `decision.replay` to test a proposed prompt, model, or model-setting change
on the decisions the bot already made, before the user applies it. A replay
calls models on the bot's own keys, or on the owner's own inference host for a
host model (a Server Mode bot pays its call fee per call either way), so start
one only when the user explicitly asks for it, with the exact variants they
approved.

1. Choose the decisions the change must fix and those it must keep. Use
   `decision.replay.positions` for decisions on held positions (by `actions`,
   `sides`, `depth_pct_min`/`depth_pct_max`, `giveback_pct_min`/`giveback_pct_max`,
   `at_peak`, `first_underwater_hold`, `outcomes`, `recovered_to_win`), or
   `decision.replay.scenarios` for executed entries labelled by the market path
   after them. For `decision.replay.positions`, keep `per_campaign` and `seed`
   so the sample can be drawn again, and report `incomplete_reasons` and
   `counts`: a decision a filter could not judge is counted there, never a
   non-match. Save the chosen set with
   `decision.replay.sets.save` when it will be replayed after later changes.
2. Express each change as a variant. Edit the Main system prompt setting with
   `settings_patch` (path `trading_system_prompt`: `set`, `append`, or
   `find`/`replace` once) rather than editing the rendered prompt, and name a
   host model with `controller` (`inference.status` lists the owner's hosts'
   models) instead of `model`; add
   `current_baseline: true`, and `settings_base: "current"` on variants, when the
   bot's settings have changed since the decisions, so the change is measured
   against the bot as it is now. A variant `not_applicable` for a scenario says
   why; never rewrite it to force a match.
3. Start it through `analysis.start` with an `idempotency_key`, poll
   `analysis.status`, then read the artifact.
4. Read each arm against the arm in `compared_with`: `repeat_rate` and
   `comparison` for whether the original action repeats, and `scoring` for
   held positions (`action_shares`, `mean_cut_share`, `cut_value_usd` and its
   change, `harm`, `harm_unjudged`) and entries (`keep_share`, `net_kept_usd`).
   Report every null and unknown as unavailable, never as zero. A `baseline`
   arm with `status: "recorded"` was not asked again (an Agent mode decision,
   or a host model no host of the owner's serves now; its `reason` says which):
   it is the decision as recorded, `baseline_reproduced` is null, and only the
   variants that name a model were asked, so read those by their own
   `repeat_rate` against the recorded decision, never as a change from a
   baseline.

A replay's readings are the model's answers to past situations, not what would
have happened next: never present `cut_value_usd` or `net_kept_usd` as realized
or forecast PnL, and recommend a live change only with a prospective checkpoint
measured after it becomes effective.

### Decision Backtest Route

Use `decision.backtest` to test whether a prompt, setting, or model change makes
money over whole past markets, not only on single decisions: it runs the bot's
Main prompt step by step over past windows on a simulated account and reports
each version's trades and equity. Like a replay, it asks the bot's own model on
its own keys at every step (a Server Mode bot pays its call fee per step), so
start one only when the user explicitly asks for it, with the exact versions,
windows, and step interval they approved.

1. Pick windows of both kinds, trending and choppy or falling, at least two of
   each, so a version that only cuts losers or only rides trends shows it.
   Candles VTX has not stored are read first (by the owner's open app for a
   Client Mode Hyperliquid bot, by the bot's MetaTrader 5 terminal, by VTX for
   a Server Mode bot; a Client Mode bot on another exchange runs on what VTX
   stores); a window a candle still can't be had for is refused before
   anything is asked, naming what is missing.
2. Express each version as a variant: `settings_base` `current` (the bot as it
   is now) or `defaults`, with `settings_patch` edits of any AI-page setting.
   Name a different model with `model` (a provider model) or `controller` (one
   of the owner's inference-host models, as `inference.status` lists them), not
   by patching the model settings. Include an unchanged control, the bot as it
   is or the default prompt. Every version trades the same symbols over the
   same windows.
3. Start it through `analysis.start` with an `idempotency_key`, poll
   `analysis.status` (its progress counts steps, and `progress.waiting_for`
   says what a paused run waits for, such as the owner's app or, for a Server
   Mode bot, VTX credit), then read the artifact. A backtest interrupted by a
   VTX update carries on from its last finished steps.
4. Judge each version window by window against the control: net after fees,
   the average winner against the average loser, hold times, adds, the worst
   drawdown, and time in the market, and read the trade chains (each step's
   decisions and reasoning) before a verdict. Count each path's step `error`s:
   a step the model did not answer is not a HOLD. When the same version ran
   more than once, the spread between those runs is the noise, and a difference
   inside it is a tie.

A backtest is the model's answers to past markets on a simulated account, with
no funding, slippage, partial fills, or liquidation: never present its PnL as
realized or forecast, and recommend a live change only when it beats the control
in both kinds of window, with a prospective checkpoint measured after it becomes
effective.

## Claim Labels

- Distinguish historical account/position snapshot retention from parseability
  and coverage. Say no snapshots were retained only when evidence proves zero
  retained snapshots; otherwise say complete parseable historical snapshot
  coverage is unavailable.

- When pre-trade BBO/reference price, bid-ask spread, realized slippage, or pure
  exchange latency is unavailable, do not exclude execution quality as a cause
  or call it non-primary solely from that incomplete evidence. If retained fees,
  failures, rejections, fill outcomes, or other execution evidence positively
  identifies a contribution or cause, report it precisely. Otherwise state that
  retained evidence did not identify execution as the cause, and name the
  unavailable dimensions.

- `Executed` is an execution fact. Do not call an entry, add, exit, or reversal
  `valid`, `compliant`, or `correct` unless the relevant policy and decision-time
  evidence establish that judgment.
- Decision units describe the instruction. Say the model `issued an N-unit`
  instruction unless canonical executions and fills prove the exact filled
  quantity and resulting position change.
- Preserve every aggregate's operator and denominator. Label MAE/MFE totals as
  sums across their eligible campaigns; never present a total as one campaign's
  maximum or excursion.
- Compare blocked instructions only with the complete ledger's one-row-per-
  decision counts and `recorded_executed` state. Do not use policy-summary
  execution-action counts for that denominator; one flip decision can produce
  multiple execution actions.
- For a multi-action chain, reconcile the realized component as eligible
  realized PnL minus every included fee. If exact economics are incomplete,
  label the realized net unavailable instead of dropping a fee. An open chain's
  result also needs its marked unrealized component.
- When reporting a fee share, name whether its denominator is realized PnL
  before fees, net PnL after fees, or notional. Never label net loss as gross.
- Compare fees across bots or periods as fee drag (fees divided by starting
  equity, in basis points) together with turnover (traded notional divided by
  starting equity), because dollar fees are not comparable across account
  sizes. Report fees as a share of gross PnL only when gross PnL is positive.
  A fee rate per notional that departs from the bot's usual rate is an
  execution or fee-tier question, not overtrading.
- Attribute observed blocks to their exact retained status and reason category.
  A block count shared across policy rows is not proof that the named policy
  caused those blocks.

- Label an agent's `decision.chat.ask` answer as the agent's own account, given
  after the fact, and say whether the stored record confirms or contradicts it.
  A reason the agent was not asked, or could not be asked, is unknown, not
  inferred.

## Output

Lead with the verdict. Include:

1. population, cutoff, coverage, and configuration generations;
2. a compact interval performance table;
3. representative winning and losing chains;
4. systemic mechanisms ranked by economic impact;
5. execution and market-context findings;
6. profitable behavior worth preserving;
7. a keep, tune, pause, or observe recommendation matrix; and
8. limitations and the evidence that would change the verdict.

For each conclusion about why the agent acted, quote the agent's answers that
support it, beside the stored evidence that confirms or contradicts them, and
name the decisions it could not be asked about. List each clear mistake with
the agent's account of it, the fix it proposed as an idea, and any data or
tool defect it named.

Mark every requested claim `complete`, `partial`, or `blocked`; do not call the
analysis complete while a material requested claim is partial or blocked.

Avoid false precision. A model mistake is possible; missing, misleading,
incomplete, unauthorized, or incorrect VTX tool evidence is the connector issue
to report.
