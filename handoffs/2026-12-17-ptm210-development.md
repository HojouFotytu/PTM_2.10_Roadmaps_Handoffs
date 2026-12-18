# PTMagic 2.10 development handoff

**18 December 2026 KST** · [Application branch](https://github.com/HojouFotytu/PTMagic/tree/phase1/market-data-foundation) · [Decisions](../DECISIONS.md) · [Status](../STATUS.md)

**Development head** · [0a0e5e79](https://github.com/HojouFotytu/PTMagic/commit/0a0e5e79fdcdc06f601f99f46e7a743e01201145) · expected build `121820262102` KST. Offline verification only.

**Next step** · Preserve `_data/BreadthHistory` and `_data/NormalizedOhlcvCache`. Check the first raid for `Metric history H1/Breadth` and `Metric history M15/Breadth`, recovered ages or a specific blocking market. Confirm timing and shared Binance usage on both instances. Keep the 5m source and D-053 exclusions. Commit and update this handoff at each stage.

## Development checkpoints

### 12 · Recover earlier events from a full baseline

[Run 61](https://github.com/HojouFotytu/PTMagic/actions/runs/50291109742) passed the Release build and 426 offline groups. Tests cover 515 simulated markets, both 24h windows, verified listings, same-close restart and a targeted older candle download.

Stage 11 could stop with 289 levels and no strict high or low. Resume from the oldest checked window until both events are found or a source is unavailable. A missing event stays unavailable. Full present-day coverage no longer produces a coverage warning. A rally without pullback leaders has no overlap excess. Keep it in the trend log and warn if a trigger needs it.

The 216h analyzer settings cover the 24h baseline and another lookback. Search all available candles first. A shorter cache may request up to one additional lookback under the existing shared limits. No new feeds, changes to live settings or deployment.

### 11 · Automatic metric history recovery

[Implementation](https://github.com/HojouFotytu/PTMagic/commit/d84659aad0c5382893af7f9ed24d5c83acc1d8fa) · [Run 60](https://github.com/HojouFotytu/PTMagic/actions/runs/50282962605) built the Release solution with no warnings or errors and passed 422 offline groups, including a ten-market, two-batch recovery and restart.

Uncapped breadth extremes, acceleration, streaks and volume extremes replay closed candles for the current market group. Original readings take precedence. Missing inputs keep affected comparisons unavailable until a gap is repaired or a complete newer window exists. Separate settings histories survive restarts. Historical ticker ranks cannot be inferred.

Normal candle repair runs first. If a comparison lacks history beyond configured retention, a later warm refresh can request the missing older ranges. The shared limiter applies. Each instance can request up to eight 499-candle pages with a five-second cancellation budget per raid. PTMagic estimates up to 32 additional Futures request-weight units across both instances before retries. The 384h sample covers daily and weekly comparisons without this extension. No new feeds or strategy changes.

### Previous deployment preparation · [ae8b209c](https://github.com/HojouFotytu/PTMagic/commit/ae8b209cf11e1ebf2c972a59631512bf2b947f2b)

The application code matches [run 58](https://github.com/HojouFotytu/PTMagic/actions/runs/49984695949), which passed 418 offline groups. Only development documentation and offline tools changed afterward. All five budget checks and three interval replay checks passed again. No settings, deployment scripts or running processes changed.

### 10 · Feed feasibility assessed, collection deferred

[f2eb506b](https://github.com/HojouFotytu/PTMagic/commit/f2eb506bd64bab704bc862708ff2f6c8f71bc2ed) · [Findings and offline budget calculator](https://github.com/HojouFotytu/PTMagic/tree/f2eb506bd64bab704bc862708ff2f6c8f71bc2ed/_Development/binance) · 5 Python checks passed. No runtime or configuration changes.

The 17 December 12:38–15:11 KST sample contains 52 LONG and 51 SHORT raids over 518 markets with 384 hours of 5m data. The 3m raids were staggered. No rate-limit errors or PTM IP weight summaries appeared in these slices. At a modeled 2,400/min limit, simultaneous warm refreshes plus up to 200 weight from data sync leave 602 for both PT bots and other load at PTM’s 80% target. Independent premium passes exceed that target by 434 before PT traffic. Cold candle and first-seen acquisition can require 28,054 weight across both instances. The shared PTM limiter cannot govern external clients.

One historical OI pass per closed 5m period would use 518 of the conservative combined 800 requests. Both OI and positioning need 1,036 even with one collector. No candidate has demonstrated incremental trading value. The older November failure returned successful but incomplete histories. Do not reduce coverage to fit. Reproduction uses the archived log mirror at `a6b8f92293d9`, UTC slices 03:40–06:10, with separate LONG and SHORT subdirectories.

### 9 · Offline 3m and 5m comparison

[b88769bd](https://github.com/HojouFotytu/PTMagic/commit/b88769bd60aa60435cd55084f4a2b82f06758884) · 3 Python tests passed · [Replay results](https://github.com/HojouFotytu/PTMagic/blob/b88769bd60aa60435cd55084f4a2b82f06758884/_Development/replay/README.md)

Replayed 10,241 archived 1m candles across 43 symbols at 15m, 30m and 60m horizons. Source mirror `data/market/klines_1m` at `f9653d49` with 65 files. A second episode counter confirmed all six comparisons. On 15m direction, 3m caught 158 more switches, including 139 additional brief episodes. Warm requests increased 67% in the model. This tests sampling only. Profitability, true false-signal rates, live shared-IP peaks and end-to-end latency remain unverified. No application code changed after run 58.

### 8 · Track volume extremes at completed trend boundaries

[66975c09](https://github.com/HojouFotytu/PTMagic/commit/66975c09b15a976a5229e7342d6b9cdf111faa6f) · [Run 58](https://github.com/HojouFotytu/PTMagic/actions/runs/49984695949) success

VolumeConcentration and TopNVolumeShare now support HighAgeMinutes, LowAgeMinutes, DistanceFromHigh and DistanceFromLow suffixes. Breadth supports both distances. Distances are current minus saved event level. Existing breadth ages survive the upgrade. Older events without stored levels need a new strict extreme to publish distance. Volume history uses BreadthExtremeLookbackMinutes in whole trend periods and resets on membership changes. Stage 6 and 7 tests now increment the reported group count. Run 58 passed 418 offline groups with zero build warnings or errors.

### 7 · Breadth acceleration and consecutive changes

[acd63e1b](https://github.com/HojouFotytu/PTMagic/commit/acd63e1bf4dc37cf4d15355bfb7c8741d5a3ecfa) · [Run 57](https://github.com/HojouFotytu/PTMagic/actions/runs/49984401467) success

BreadthAcceleration measures the second difference in percentage points per source close. BreadthStrengtheningCount and BreadthWeakeningCount reset on ties. A change in valid constituents or a missed source close restarts the comparison. Repeated reads do not advance it. This first implementation covers rolling Global breadth. Run 57 passed 415 offline groups with zero build warnings or errors.

### 6 · Trade-count expansion and average trade-size change

[30b881e8](https://github.com/HojouFotytu/PTMagic/commit/30b881e8bd8700d1f9dacd521cb20733f7eaa461) · [Run 56](https://github.com/HojouFotytu/PTMagic/actions/runs/49984112648) success

SMS TradeCountExpansion uses VolumeExpansionLookback. AverageTradeSizeChange compares quote volume per trade over two completed periods. Prefix either name with Median for Global coverage. Both read existing cached candles. No changes to acquisition, retention or settings. Live request counts and incremental trading value remain unmeasured. Implementation `a49a6a7e`. Run 55 exposed the old registry total. The follow-up checks the new count and scopes. Run 56 passed 415 offline groups with zero build warnings or errors.

### 5 · Nested trigger voting

[935c8fdf](https://github.com/HojouFotytu/PTMagic/commit/935c8fdfb098afc69b24570fe9fe4876d89c93ac) · [Run 54](https://github.com/HojouFotytu/PTMagic/actions/runs/49982849892) success

Global and SMS activation and persistent OffTriggers share `AtLeast`, `AtMost` and `Exactly`. Votes may nest or mix with Boolean expressions. Custom OffTriggers require unique tags on every time, volume and metric input. Only a confirmed true can remove an active SMS. Monitor help and architecture notes cover the syntax. Run 54 built the full solution with zero warnings or errors and passed 415 offline groups. The matrix verified all 6,012 vote cases and 27 comparisons with the expanded two-of-three expression. Lifecycle and Monitor round-trip tests passed. [Application handoff](https://github.com/HojouFotytu/PTMagic/commit/d4809e202a28ff4f87a8d03a2d8f5b09d415c7f9) is a documentation-only follow-up.

### 4 · UTC candle scheduling and latency

[9d98ca5a](https://github.com/HojouFotytu/PTMagic/commit/9d98ca5a395ce44dca633ed5a24c9f5936b38401) · [Run 53](https://github.com/HojouFotytu/PTMagic/actions/runs/49982246167) success

Matching Binance Futures schedules now target UTC closes with a deterministic 2–15 second offset per instance and directory. This is an initial engineering choice pending ordinary runtime timings. Immediate startup and preset reloads remain. CANDLE TIMING distinguishes acknowledged transfers, unchanged settings, previews and unconfirmed attempts. Review median and p95 latency and shared IP peaks on both instances before rollout. Run 53 passed 391 offline groups with zero build warnings or errors.

### 3 · Local cross-process Binance coordination

[75a0bbcf](https://github.com/HojouFotytu/PTMagic/commit/75a0bbcf22aae3a4504ad4e736915fb6cfd14f11) · [Run 52](https://github.com/HojouFotytu/PTMagic/actions/runs/49981925213) success

Atomic file replacement under an exclusive lock protects per-host counters, in-flight weight and cooldowns. Defaults to the operating system user’s local application data. The optional `PTMAGIC_BINANCE_STATE_DIR` groups processes on one host. Other machines and ProfitTrailer traffic remain external. A two-process test launches local child executables with a simulated clock. Run 52 passed 389 offline groups with zero build warnings or errors. The two processes admitted exactly 80 out of 120 large-page attempts. A restart retained the quota and longest cooldown.

### 2 · Funding quota by page size

[13ff95fa](https://github.com/HojouFotytu/PTMagic/commit/13ff95fa08f2074a1c2e3dd276ee735880c71de7) · [Run 51](https://github.com/HojouFotytu/PTMagic/actions/runs/49981555813) success

Scheduler and dispatch now use the same requested limit. Large pages cost five units against the same 400-unit rolling budget as small pages. This caps all-large traffic at 80 and avoids assuming the two allowances add together. Added boundary, mixed-use and deadline checks. Run 51 passed 385 groups with a clean solution build.

### 1 · Binance request accounting

[382148c5](https://github.com/HojouFotytu/PTMagic/commit/382148c58409e0242b8a048809af1f96f3bf8456) · [Run 50](https://github.com/HojouFotytu/PTMagic/actions/runs/49981304223) success

Both transport paths record dispatch attempts by endpoint and page tier, retries, estimated weight, peak IP usage, waits, 429/418 counts and failed markets per raid. The isolated control sends 81 simulated large-page admissions across two trackers. This establishes the regression case before coordination. The release summary was restored in `302eda3e`. Run 50 passed 383 groups, including the isolated control.

**Verification boundary** — Offline tests only. No deployment, live Binance requests, trading settings or bot changes. Recheck the branch tip before continuing. The original plan below describes the starting state at `1df6173` and includes proposed work. The checkpoints above take precedence.

## Original plan and acceptance criteria

Priority comes first. Within a priority, easier work goes first unless there is a dependency. Effort includes regression tests. Small means one focused change, medium spans a few components, and large involves coordination or persistent state.

| Rank | Priority | Work | Effort | Added Binance traffic |
|---|---|---|---|---|
| 1 | P0 | Measure both instances and reproduce quota failures offline | Small | None |
| 2 | P0 | Correct funding quotas by requested page size | Medium | None |
| 3 | P0 | Coordinate request reservations and cooldowns across both PTM processes | Large | None |
| 4 | P1 | Align existing 5m acquisition with candle closes | Medium | Same intended count, different peak |
| 5 | P1 | Add nested vote operators to Globals, SMS and OffTriggers | Medium | None |
| 6 | P2 | Add trade-count expansion and average trade-size change | Small–medium | None at existing retention |
| 7 | P2 | Add acceleration and consecutive strengthening or weakening | Medium | None from stored observations |
| 8 | P2 | Generalize extreme age and distance to other metrics | Medium–large | None from local history |
| 9 | P3 | Compare synchronized 5m and 3m on identical historical periods | Small offline, after 4 | None offline, higher at 3m live |
| 10 | Hold | Premium-index history, open interest and positioning | Large | New acquisition required |

**Parallel work.** Voting and the two trade metrics can proceed independently of the request limiter. The first timing improvement should use 5m. Test request peaks before enabling synchronized acquisition on a shared IP.

## 1–3 · Protect the shared Binance IP

**Why this comes first.** In November, 519 symbols across open interest and account ratios required 1,038 requests per five minutes for complete coverage. Even 90% needed 936. The previous collector reached its conservative allowance of 800 and left a different set of symbols missing on each cycle. [Decision D-053](https://github.com/HojouFotytu/PTM_2.10_Roadmaps_Handoffs/blob/6cd7af75ee68542b2b8ed1f9c5eb1284b370a7e3/DECISIONS.md#L562) removed both families. December 7 diagnostics separately recorded Binance `-1003` errors on both ProfitTrailer bots sharing an IP. The available evidence does not isolate PTMagic’s share of those incidents.

**A current discrepancy.** [Funding collection](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/FuturesFundingDataService.cs#L37) requests 1,000 rows for both bulk and per-symbol pages. The [client](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/BinanceFuturesFundingClient.cs#L34) sends that limit. The [scheduler](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/BinanceFundingAcquisitionScheduler.cs#L44) estimates delay using a URL without it, and the [limiter](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/BinanceRateLimiter.cs#L117) applies a single 500-request allowance with an 80% ceiling inside each process. The discrepancy matters when funding is enabled, especially during backfill or fallback. It does not establish the cause of the December errors.

| USDⓈ-M funding request | [Binance limit per IP over five minutes](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data) | PTM ceiling at 80% before other usage |
|---|---:|---:|
| `fundingRate` with limit ≤ 200, shared with `fundingInfo` | 500 | 400 combined |
| `fundingRate` with limit > 200, including 1,000 | 100 | 80 combined |

1. **Measure at dispatch.** Extend [the HTTP transport](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/BaseAnalyzer.cs#L235) with a summary per instance and raid. Record endpoint, page-size tier, attempts including retries, estimated weight, peak observed `X-MBX-USED-WEIGHT-1M`, wait time, cooldowns, missing observations and close-to-decision time. Sum local attempts across PTM processes. Take the maximum of the IP headers per window, since both see the same counter. Include ProfitTrailer traffic in the headroom assessment.
2. **Use the same request description for preview and dispatch.** Apply the correct quota when scheduling, reserve once per actual attempt, and keep bulk collection first. Test omitted limit, 200, 201, 1,000, `fundingInfo`, mixed requests and rolling expiry. With no external use, verify the 401st small and 81st large request wait in their respective tests. Avoid assuming both quotas are additive. Shrinking all pages can multiply fallback calls when many symbols settle at one timestamp.
3. **Share reservations.** Coordinate both PTM processes on the same host through an atomic local store keyed by outbound IP group, service and quota. Retain active windows and cooldowns across restarts. Reconcile in-flight work with [Binance IP usage](https://developers.binance.com/en/docs/products/derivatives-trading-usds-futures/general-info) and the limits from existing exchange metadata. Leave room for PT and other clients that cannot participate in PTM’s reservations. When shared state is inaccessible, defer optional work and report it. Never grant a fresh full allowance to each instance. Keep rate management internal to PTM so users do not have to tune per-raid request budgets.

**Acceptance.** Use a simulated clock and HTTP responses for simultaneous cold starts, warm raids, gap repair, restarts, slow or missing headers, late responses, retries and a third client consuming capacity. Respect `Retry-After` when supplied, pause on 429 and do not retry a banned 418 request. Expired work remains unavailable. Confirm combined peaks and coverage during ordinary operation before expanding deployment. Never load-test Binance to discover its limit.

## 4 · Shorten the time from close to decision

Earlier observations put 5m delivery roughly **36–156 seconds after close**, with about 30 seconds of processing. The spread suggests up to two minutes of scheduling delay worth investigating. Measure the actual improvement on both instances.

- Replace the process-relative [recurring timer](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/Main/PTMagic.cs#L884) for matching 5m settings with the next UTC candle boundary plus a measured allowance for publication. Stagger the two instances within that window. Recalculate from UTC after each cycle. Preserve immediate startup, configuration reloads, non-overlap and independent raid intervals when the source and schedule differ.
- Preserve the [single observation time](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/BinanceFuturesAnalyticsRuntime.cs#L228) for the whole batch. Keep the intended close separate from the observation time. Passing the prior candle’s final millisecond as the observation time can select the candle before it. Skip missed slots without catch-up bursts or new polling.
- Compare median and 95th percentile close-to-start, close-to-decision and close-to-PT acknowledgement for changed configurations. Record unchanged decisions separately. Require lower delay with no extra requests for the same closes, no quota regression, no extra missing closes and no forming candle inputs and no stale readings labeled current. Test a slow raid crossing a boundary, a restart and a 3m/5m switch.

## 5 · Make voting expressions easier to review

Proposed syntax for a two-of-three condition is `AtLeast(2, A, B, C)`. It replaces `(A && B) || (A && C) || (B && C)`. Support nesting, for example `AtLeast(2, A, B, AtMost(1, C, D, E))`, plus `Exactly`. An earlier expression audit reduced the text from 52,868 to 25,560 characters, a 51.7% reduction. The goal is to make rules easier to review and edit.

Extend the [three-valued evaluator](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/ThreeValuedTriggerLogic.cs#L50), [validator](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/Helper/TriggerConfigurationValidator.cs#L112) and [OffTrigger runtime](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/Main/PTMagic.cs#L2164) together. OffTriggers currently accept only AND/OR. Map unique tags for timed, volume and metric results. Preserve existing expressions, held-position logic and Monitor round-tripping. Reject malformed counts, missing tags and unsupported calls.

**Truth rule.** The possible true count runs from confirmed true through confirmed true plus unavailable. Return true if every possible count satisfies the operator, false if none does, otherwise unavailable. For two-of-three, true/true/unknown passes, true/false/unknown stays unavailable and false/false/unknown fails. Only a confirmed true result can activate a rule or deactivate an active SMS through an OffTrigger.

The proposed rule passed an independent offline enumeration of 6,012 cases with one to five inputs and thresholds from zero to the input count. All 27 two-of-three cases matched the expanded expression. Repeat these in PTM and add nested expressions, invalid syntax and active-SMS recovery cases.

## 6–8 · Use existing observations first

These are candidate definitions for review. Each should answer a distinct question before entering the registry. Confirm that enabling it leaves the outgoing request sequence unchanged for the same cache and retention.

| Candidate | Proposed first implementation | Critical check |
|---|---|---|
| Trade-count expansion | Divide the completed period’s total trades by the mean across the configured prior complete periods. Reuse the volume-expansion lookback. | Verified zero trades may produce zero expansion. Missing bars or a zero baseline are unavailable. |
| Average trade-size change | For each period divide total quote volume by total trades. Compare with the preceding comparable period as a percentage change. | Sum before dividing. Zero trades make size undefined. Avoid inferring trader identity. |
| Acceleration | For three comparable values use `(current − prior) − (prior − earlier)`. Follow the source metric’s time spacing. | A positive value may mean a decline is slowing. Keep direction separate. |
| Persistence | Count consecutive strictly positive or negative changes. A tie ends a run. | A missing observation breaks continuity. Repeated reads of one timestamp add nothing. |
| Extreme age and distance | Store strict high and low event times and levels. Report elapsed minutes and distance from each event level in source units. | A rolling breadth series can update each candle. Completed H4 volume concentration contributes once per four-hour period. |

The [kline mapper](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/BinanceKlineClient.cs#L173) and [disk cache](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/MarketDataWarmStartCache.cs#L199) already retain trade count and quote volume. Start with per-symbol SMS values and a Global median of eligible per-symbol values. Report valid and eligible counts. Compare incremental information against existing volume expansion and taker flow.

Build on [Delta](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/MarketTrendDeltaEngine.cs#L42) and [breadth history](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/Core/MarketAnalyzer/MarketData/BreadthExtremeHistory.cs#L1). Preserve population comparability and keep each interval and trend separate. Ties leave event clocks running. Resume compatible history on restart and invalidate interrupted comparisons. Keep `BreadthExtremeDirection`, `BreadthExtremeAgeMinutes`, `BreadthLowAgeMinutes` and `BreadthHighAgeMinutes` compatible. Update history requirements, metric scope, trigger validation, Monitor units, unavailable reasons and tests together. A longer history requirement warrants a new cold-start cost calculation.

## 9–10 · Decide what can wait

**Compare 3m only after measuring synchronized 5m.** Replay the same dates and eligible symbols from a common finer-resolution source. Match comparable trend durations and flag incompatible ones. Keep only the selected live cache active. Compare detection delay, missed transitions, false switches, data coverage and peak weight.

| Illustrative kline workload per symbol per instance | 5m | 3m |
|---|---:|---:|
| Warm refreshes per hour at one per close | 12 | 20 |
| Cold candles at an example 96 hours including two extra slots | 1,154 | 1,922 |
| Cold page sizes | 1,000 + 154 | 1,000 + 922 |
| [Cold request weight](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data) | 7 | 10 |

The same two cold requests can cost different amounts. Moving to 3m also adds about 67% more warm refresh opportunities. These figures exclude metadata, ticker, funding, retries, gaps and PT. Mixed 3m and 5m schedules coincide every 15 minutes.

**Defer new feeds.** Premium-index candles would add separate symbol requests. Keep open interest and trader positioning removed under D-053. Reconsider a new feed only after demonstrating information missing from existing metrics and budgeting combined cold, warm and recovery demand for the actual population. Preserve coverage requirements.

## Baseline for the next developer

- Work on [HojouFotytu/PTMagic · phase1/market-data-foundation](https://github.com/HojouFotytu/PTMagic/tree/phase1/market-data-foundation), reviewed at [`1df6173`](https://github.com/HojouFotytu/PTMagic/commit/1df6173165097e261dcd91adcfa8abb6a0a39aef). [Run 49](https://github.com/HojouFotytu/PTMagic/actions/runs/49743763819/job/153238359235) built the .NET 10 solution with zero errors or warnings and passed 381 offline groups. The registry has 94 names, including derived variants (71 Global-capable and 23 asset-only). Server binaries and live behavior remain unverified.
- Verify the deployed Core and Monitor identities before comparing timings. A December 16 Windows Monitor build failed while the running Monitor held `Core.dll`. The [December 16 changelog](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/CHANGELOG-2.10.md#L7) records a warning-only watchdog. Preserve the last acknowledged configuration during a stall and test actual incomplete analysis separately.
- Start with `Tests/Phase2AdaptiveAcquisition` and `Tests/Phase2Funding`. For later changes use the [existing workflow](https://github.com/HojouFotytu/PTMagic/blob/1df6173165097e261dcd91adcfa8abb6a0a39aef/.github/workflows/metric-warning-regression.yml#L1), including cache, OHLCV, trigger logic, configuration lifecycle and Monitor round-trip tests. Record the exact commit, test results, request counts, coverage and latency for each change. Update the PTM development notes with the verified results.
