# PTMagic 2.10 — Current Development Status

## 17 December 2026 · PTMagic 2.10 development handoff

The [17 December 2026 development handoff](handoffs/2026-12-17-ptm210-development.md) tracks the implementation, regression runs and outstanding checks by stage. Read the newest checkpoint before resuming work.

[PTMagic `1df6173`](https://github.com/HojouFotytu/PTMagic/commit/1df6173165097e261dcd91adcfa8abb6a0a39aef) on `phase1/market-data-foundation` is the reviewed baseline. [Run 49](https://github.com/HojouFotytu/PTMagic/actions/runs/49743763819/job/153238359235) built the solution with zero warnings or errors and passed 381 offline test groups. Those results cover the existing code. See the handoff for later offline results. Deployed binaries and live Binance and ProfitTrailer behavior remain unverified.

## December 9 — Selectable 3m/5m OHLCV source acceptance

Application branch `phase1/market-data-foundation`, tested source `f5eff7daafd70b1006d6d2d6de52e8164c821793`, documentation follow-up `b962fba743be2aee4bf7363fbd427f707122758d`. [application regression run #40](https://github.com/HojouFotytu/PTMagic/actions/runs/48231275493) confirms full solution build with zero warnings/errors and 364/364 offline regression groups. Source selection, cache isolation, exact trend calculations, invalid trend warnings, dependent trigger semantics, Monitor settings and funding-window regressions pass. The amendment to D-016 supersedes earlier fixed-five-minute source statements; historical acceptance remains source-specific. No trading strategy or installed settings changed. Real Binance/TestMode, browser and PT delivery acceptance have not been established by this run.



## Application checkpoint — November 26, 2026 (Dev 16)

**Application source:** `HojouFotytu/PTMagic` branch `phase1/market-data-foundation`, functional code checkpoint `24db0b56bd7c33e32fcccfc25f6aaf40a1883bd5`. [Dev 16 handoff](handoffs/2026-11-26-ptm210-dev16-current.md) supersedes older application continuation instructions without invalidating historical metric receipts. Source implemented: optional reserved FAILSAFE with native sell-only-only generic examples in two distribution templates; non-FAILSAFE best-available provisional classification, 5-second independent overdue watchdog, suppressed SMS, persisted acknowledged incomplete-data warning; dynamic retention and storage estimator; numeric log/PT Data ZIP history selector; global description/ticker/control-menu/UI updates; updated market metrics, held-market defense and log diagnostics. No separate LONG/SHORT distribution. The PTMagic engine code did not modify active trading-strategy files; however, the separate Settings repo has since advanced both Analyzers to **0.10.3** for Global Description metadata (DEFAULT remains 1.1.25).

**Validation:** User-observed earlier DecisionHistory 17/17 PASS, PTMagic.sln build PASS (13.3s), PTDataExport 28/28 PASS, each on a prior code checkpoint. Generic JSONC sample syntax parse PASS. **Current full PTMagic application head remains UNVERIFIED:** FAILSAFE lifecycle suite not run; subsequent full .NET build and MonitorSettingsRoundTrip not run; current metric-context/held-defense regressions, browser and actual ProfitTrailer behavior unverified. Do not report deployed native stop, armed-entry reset, or protection success. Highest priority: execute newest lifecycle harness, repair findings, build full solution, check complete acknowledgments and native no-entry/exit effects, then TestMode/live acceptance.


**CURRENT ANALYTICS STATUS — November 22, 2026:** **45 registered metrics (31 global-capable, 14 asset-only)**. PricePathEfficiency / MedianPricePathEfficiency source and focused tests are complete; LONG and SHORT isolated TestMode acceptance **PASSED**, including conclusive selection of the first-priority G09 (13 LONG / 16 SHORT), per-asset SMS13 evidence and valid global medians. [Exact acceptance record](audits/2026-11-22-price-path-efficiency-runtime-acceptance.md). One canonical test analyzer is Tests/Settings/settings.analyzer.json v2.5.1. Known fully flat paths yield correctly unavailable values; reporting classification is a separate issue. No live ProfitTrailer delivery validation is implied.

**ACTIVE NEXT METRIC WORK:** [Temporal information audit](audits/2026-11-22-temporal-metric-information-audit.md) establishes a distinct descriptive need for comparable **changes in existing measurement values**, not new speculative metric-score names. Next gate is a minimal provenance-aware history/comparison contract, with lookback/retention chosen by measurement requirements and explicit authorization before PTMagic code changes. PT trading outcomes and prediction are not metric-development objectives.

**Historical dated status follows; prior references to 43 metrics, untested price-path implementation or trading-performance-dependent metric gates are superseded by this note.**

**NOVEMBER 19 — NEWLY LISTED MARKET METRIC-WARNING REPORTING (SOURCE IMPLEMENTED; TEST/RUNTIME PENDING):** [Current handoff](handoffs/2026-11-19-new-market-history-reporting.md). The existing PTMagic application branch now preserves Binance Futures `exchangeInfo.onboardDate` and separates only verified pre-listing missing-history asset results into one **INFO** notice per new market (with nonrepeated detail and a concise per-raid count), instead of repeated `Metric Warnings`. Actual missing/stale/invalid observations, unknown metadata, global uncertainty and all unavailable decision consequences remain WARN/fail-closed; no metric values, source cohorts, PT delivery, or other trading code behavior changes. Two focused warning-harness groups were added; **21 groups are now registered, with no executed 21/21 PASS or newer LONG/SHORT runtime proof** in this update. No new metrics or API endpoints. Current analytical design authority remains [November 19 metric reassessment](handoffs/2026-11-19-ptm-210-metric-reassessment.md); older November 17 roadmaps and handoffs are historical for sequencing.

## Current analytics status — November 19, 2026 (D-062)

**Development authority:** [November 19 metric reassessment and handoff](handoffs/2026-11-19-ptm-210-metric-reassessment.md), [D-062](DECISIONS.md#d-062--trading-need-first-metric-design-and-43-metric-reassessment-november-19-2026), and [technical roadmap](roadmaps/CURRENT.md). This **supersedes November 17's proposed Phase 4/5 implementation order**, not its dated test/runtime observations. No metric development is approved solely because it fits a phase, uses existing inputs or fits the diagnostic 96h retention. The required hierarchy is trading need → analytical requirement → existing coverage → justified gap → metric-driven data requirements → Binance/acquisition feasibility → authorized implementation.

**Current catalogue and source:** 43 registered names (30 global-capable, 13 asset-only; `PriceTrend` also asset-capable) are not 43 independent sources. Functional `561bbc32` includes `4bbe299e`: four Phase 3 global flow/price volume shares require **≥90% observed fixed-cohort coverage**, with verified no-trade markets observed at zero turnover, missing/invalid assets excluded from numerator/denominator, and subset-turnover bias possible. This does not relax unrelated strict 100%-complete volume metrics. No retired OI/positioning metrics were restored.

**Evidence remains source-specific:** previously deployed `24d70402` LONG/SHORT TestMode logs each showed seven raids, six conclusive post-cold and H1 719/719 under the *former* 100% requirement, with first cold runs deferred under the 300s freshness guard. User-run prior checks: OHLCV 20/20, adaptive acquisition 9/9, lifecycle 84/84; current OHLCV program defines **22** checks without new 22/22 PASS evidence. An isolated G08-first fixture exists at `561bbc32`, not proof of decisive live G08 activation. No new code, tests, deployment, settings or strategy writes from this documentation reassessment.

**Next analytical work:** evaluate existing combinations and informational redundancy before new metrics; investigate longitudinal history of existing metrics for regime persistence/transitions, price-path efficiency as a *candidate*, and executable spread/depth/slippage as a missing information category; only conditionally evaluate shock, mark/funding and portfolio state. Define historical depth and acquisition *after* trading value is justified; the diagnostic 96h is not a design limit. Monitor 8, PT Data, and personal LONG/SHORT DEFAULT settings remain separate.

**CURRENT PTM 2.10 DEVELOPMENT STATUS — NOVEMBER 17, 2026:** [Dev 10 → Dev 11 handoff](handoffs/2026-11-17-ptm-210-dev10-to-dev11.md) is the authoritative *analytics/application* continuation; older 35/26-metric and “Phase 3 planned” current-status statements below are retained as dated snapshots only. PTMagic application functional head `303b2e7` (subsequent docs-only `71bfc01`) registers **43 metrics (30 globally capable, 13 asset-only)**, with eight Phase 3 confirmations/divergences. A single direction-neutral 10-trend / 9 GS / 12 SMS test analyzer serves both isolated LONG and SHORT. Two deployed `24d70402` TestMode logs show 7 completed raids/bot, 6 conclusive post-cold/bot, **719/719 H1 Phase 3 global coverage**, new SMS12 active on **682–692** symbols, no PT writes or PTMagic ERROR/CRITICAL; first uncached raid **5m21s** deferred by unchanged 300s pinned freshness, steady raids **19–25s**. G08 fresh decisive global selection **pending** because earlier GS groups matched first. User-executed tests: **20/20 OHLCV** (before new 21st diagnostic group), **9/9 adaptive** (43-metric catalogue), **84/84 ConfigurationLifecycle twice** after final SMS single-line/no-extra-dots correction. **21/21 new OHLCV** and post-change deployed M15/M30 reason/log-output checks remain pending. Phase 4 integration / Phase 5 liquidity next, optional separate cold-start optimization. No strategy settings changes.


## Current Monitor 8 checkpoint — November 17, 2026 (KST)

**Monitor-specific current authority:** [Monitor 8 handoff](handoffs/2026-11-17-monitor-8.md). Earlier November 13–15 pagination failures and November 17 pre-live-monitor statements remain dated history, **not the current acceptance status**. PT Data `pt-history-v3` schema 1.3 **live All-available pagination PASS on both configured bots**: GeorgeLong (33 buys / four pages; 22 sales / three pages, reproducible across two actual ZIPs) and GeorgeShort (41 buys / five pages; 54 sales / six pages). Each archive passes ZIP CRC, has available buy/sell datasets, `complete_for_selected_sources`, `end_of_available_history`, no detected history duplicates or pagination failures. **Live bounded 7d/1m/3m/6m cutoff remains pending** (26/26 simulated export tests and Monitor build PASS); lifetime completeness and atomic source snapshots are not implied. `/api/v2/data/misc` Account Information remains deferred.

**Logs:** A real downloaded `PTMagic-Logs-2026-11-17T04-07-52Z.zip` passed CRC and contained five complete archived files from both `PTMagic/_logs` and `Monitor/_logs`, including historical Monitor dates (Nov 14–17) and a 507,706,695-byte uncompressed PTMagic daily log. Archive/file-content integrity PASS; an inventory of every file present on the server at export time is unavailable, so exhaustive directory completeness is not proved. Download is independent of the bounded live SSE viewer, and its ZIP is not an atomic snapshot. [`24d70402`](https://github.com/HojouFotytu/PTMagic/commit/24d704026ac017082eab663daad6639d818c9021) changes the upper **Previous raid summary** panel to refresh upon the completed summary marker instead of the *next raid start*: four focused simulations PASS, user-built solution **PASS 16.5s**, live rollover browser verification pending. [`829dea92`](https://github.com/HojouFotytu/PTMagic/commit/829dea92d5817fc5d8a5b36bbdddb1ffe2cfeff8) adds the configured Analyzer instance to future filenames (`PTMagic-Logs-GeorgeLong-<UTC>.zip`), using PT Data's 64-character safe naming; six filename cases PASS, renamed live download/build pending.

**Log-noise reduction without sacrificing analytics DEBUG:** [`f1d892cd`](https://github.com/HojouFotytu/PTMagic/commit/f1d892cd12c00f17b66a5530a317e453cc88e6ca) first-seen metadata progress, [`165a2d13`](https://github.com/HojouFotytu/PTMagic/commit/165a2d13821218fc282528fb19148f42bf9a1e20)/[`b439c00e`](https://github.com/HojouFotytu/PTMagic/commit/b439c00ed974dbf0fbf9f603ff038cfd676b4bfd) Futures normalized-5m progress, and [`8706aa87`](https://github.com/HojouFotytu/PTMagic/commit/8706aa879d761cffa713f9c3c026569a46b74d49)/[`e6df08a7`](https://github.com/HojouFotytu/PTMagic/commit/e6df08a745050328477b5256a30a58d0f5c3a823) SMS compilation replace per-symbol/per-SMS chatter with a single summary and console-only dots. Separate later [`fd4aa2e`](https://github.com/HojouFotytu/PTMagic/commit/fd4aa2ecfae53141013ccc517e7371aae6b323a2) collapses SMS **trigger evaluation** into one console line (one dot per 25 markets) and one DEBUG record; removes per-market/SMS DEBUG and ten-market INFO output. Preserve normalized MarketTrends history-requirement and metric DEBUG, RAID TIMING, warnings and decisions. **File DEBUG threshold has NOT been raised.** User .NET solution build **PASS 16.1s** at `b439c00e` and **PASS 16.5s** at `24d70402`; builds/runtimes for later commits remain unverified. Any claimed ~99% reduction from raising log threshold is only an abandoned proposal, not an implemented or measured result.

**Current app source inspected:** `fd4aa2e` on existing `phase1/market-data-foundation`; **current separate analytics authority remains its own workstream** and is not revalidated by Monitor ZIP/GUI tests. No Analyzer/DEFAULT settings modifications. See the handoff for exact filenames, commit-by-commit evidence, validation boundaries and remaining acceptance.


**CURRENT ANALYTICS AUTHORITY — NOVEMBER 17, 2026:** [35-metric dual-instance configured TestMode acceptance](handoffs/2026-11-17-phase2b-testmode-runtime-handoff.md). **18 completed raids (9 LONG/9 SHORT), 16/16 post-cold raids conclusive TestMode evaluation, zero post-warmup metric warnings, no PTMagic ERROR/CRITICAL or PT writes.** Compiled source `ef1f738` first 8 raids/bot; later `82ccf4a` in final warm restarts. Initial *uncached* raids still deferred after ~5m24s, with 302.7s normalized 5m acquisition exceeding the **unchanged 300s** pin-age check. Later raids **19–27s**, no cyclic H48 ~182s refetch; ~829,007 warm-cache candles restored on restart. Legacy 1m rebuild explicitly skipped. **35 metrics = 26 global-capable + 9 asset-only**, 10 MarketTrends, 8 GlobalSettings ending in uppercase `DEFAULT`, 11 SMS. Phase 3 price/quote-volume/taker confirmation/divergence is next; optional first-ever cold-start improvement separate. Current-source focused `NormalizedWarmStartCache` and `ConfigurationLifecycle` test PASS, non-TestMode delivery and browser acceptance not established. **Separate current Monitor authority:** PT Data schema **1.3 one-based** implemented and CI tested, real PT multi-page acceptance pending; old schema-1.2 repeated-page blocker is HISTORICAL. Earlier “Phase 2B planned”, “26 metrics current”, or “taker runtime unverified” statements below are superseded for current work.

---

**CURRENT MONITOR CHECKPOINT — 2026-11-17 (supersedes earlier Monitor-specific “current” statements):** [Full effective behavior and validation](CHANGELOG-2.10.md#november-17-2026--monitor-current-behavior-and-acceptance-boundary). App anchor `aec54eb`: first-raid-dependent sections show a Logs-linked waiting message, other routes remain usable; Logs stream first-startup output when no prior raid and offer a complete on-disk PTMagic+Monitor ZIP; asset tables show **every published per-asset metric** regardless of trigger/metric scope; ticker build tooltip uses the stamped KST commit ID. PT Data is **schema 1.3, page 1-based**, not the historical 1.2 repeated-page blocker. **CI Monitor build, 26 PT Data simulations, and no-first-raid Linux listener smoke PASS** (run 43915093122); authenticated live Logs ZIP, post-fix hover and 1.3 real PT multi-page acceptance remain unverified. No source behavior is changed by this documentation update.


**HISTORICAL November 15 — schema-1.2 PT Data live blocker, superseded by schema-1.3 implementation:** [PT Data — 2026-11-15 live pagination evidence and next steps](handoffs/2026-11-15-pt-data-pagination-live-evidence-handoff.md). PTMagic export rewrite [`3c7eddd`](https://github.com/HojouFotytu/PTMagic/commit/3c7eddd9d4ce8694140c6210344253afef8eb41e) is **offline-tested** (20/20 HTTP→ZIP scenarios and Monitor .NET 10 Release build PASS), but the actual GeorgeLong schema-1.2 `paged-json-v2` ZIP has only **10 buys and 10 sales**: each `page=1` JSON response is byte-identical to `page=0`. Both histories are `partial / history_page_repeated`; position snapshots (29 PAIRS, 1 DCA) work. Page sizes 180,843 / 120,514 bytes and reductions 0 rule out oversized responses **in this export**. Next: verify real PT query spelling/indexing and direct read-only page-0/page-1 behavior, correct only proven defect, retest actual ZIP. Do not claim live pagination fixed. Earlier `618b628`/schema-1.1 `invalid_or_oversized_data` claims are historical.


**Current handoff — November 14, 2026:** [PTMagic 2.10 Dev 8 → Dev 9](handoffs/2026-11-14-ptm-210-dev9.md) is the authoritative next-session entry point. **D-053 complete:** build + 36 focused checks + four 519-market configured TestMode raids PASS at `e31635a1`. **Taker Flow implemented:** 26 metrics (17 global-capable; nine asset-only), source `f7d802f` build + **33/33 focused checks PASS**; **configured 26-metric Taker Flow runtime and v2 cache migration still unverified**. The supplied November 13 log/archive ran the **older 24-metric `e31635a1`** and cannot validate Taker Flow. **Commit-based KST build ID** at `146f5733`: build 13.1s, DecisionHistory **14/14 PASS**, `Build unknown` corrected and **deployed raid display verified by owner**. **PT Data date-window pagination `618b6285`** and **Linux startup path fix `bda2394e`** are separate Monitor/platform workstreams; live PT history/ZIP and Linux deployment acceptance not established by the cited source commits. Application branch `phase1/market-data-foundation` (latest pre-doc source `bda2394e`); docs `main`. Historical dated entries below may say pending; they do not supersede this checkpoint.

**HISTORICAL November 14, 2026 — PT Data date-based pagination (superseded by schema 1.2):** PTMagic export commit [`618b628`](https://github.com/HojouFotytu/PTMagic/commit/618b6285d18e3c655139ae675bce389b72034ee5) replaces the old 250/1,000/5,000 record-count selections with 7-day, 1-month, 3-month, 6-month and all-available ranges. Buys/sales now request `page=0` upward, `perPage=25`, `BOUGHTDATE`/`SOLDDATE` descending; nested `{hashcode,data}` responses are aggregated, preserving original trade records and `extraInfo -- CV:`. Schema-1.1 manifests record ranges, pages, counts and status. The earlier schema-1.0 ZIP (23 buys, 25 sales, 8 PAIRS, 2 DCA) validated the original export only; **new live multi-page/date-range export remains unverified**, and `range_coverage_complete` checks only for duplicate records, not completeness of PT lifetime history. The later PTMagic HEAD [`bda2394`](https://github.com/HojouFotytu/PTMagic/commit/bda2394eccd0e0439a8578bf7c7b1c4287e15382) does not alter PT Data files. [Current handoff](handoffs/2026-11-13-monitor-performance-export-design.md).

**November 13 — Monitor inline asset metrics handoff:** Initial expansion [`f70c0e1`](https://github.com/HojouFotytu/PTMagic/commit/f70c0e1b7bb0171066998acb84d39c5b1aeac57a) placed configured asset-scope values under each market's correct MarketTrend column in the existing Absolute/Relative tables, collapsed by default. Color fix [`68ee15c`](https://github.com/HojouFotytu/PTMagic/commit/68ee15c0d693d3a63003ed4e1de9d0333354e9c1) uses raw values and neutral thresholds (0 signed, 1.0x VolumeExpansion, 0.5 TakerBuyRatio). **Initial local build PASS 11.1s** (no printed SHA); the user accepted browser layout except colors. **The corrected colors are not yet browser-confirmed.** Later `f7d802f` solution build PASS 16.1s and 33/33 focused checks PASS are offline, not browser evidence. Current source inspection `5f09cd3` shows 26 metrics (17 global-capable, nine asset-only), with removed OI/long-short positioning metrics still absent (D-053). [Handoff](handoffs/2026-11-13-monitor-inline-asset-metrics.md) · [D-055](DECISIONS.md#d-055--inline-expandable-asset-metrics-in-market-analyzer).

**November 13, 2026 — Phase 2 Taker Flow focused verification PASS:** User-supplied execution at exact PTMagic source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) confirmed `dotnet build .\PTMagic.sln` **PASS (16.1s; Core, PTMagic, Monitor net10.0)** and all **33/33 focused offline groups PASS**: Phase1COhlcv **15/15**, NormalizedWarmStartCache **10/10**, Phase2AdaptiveAcquisition **8/8**, including the 26-metric registry (17 global-capable, nine asset-only). **Next:** configured Binance Futures TestMode raid using the updated 26-metric analyzer, verifying source taker-buy quote volume, both computed metrics, cache upgrade, and repeat-raid behavior. **Not yet established:** configured taker-flow runtime acceptance, actual PT delivery, or browser acceptance. Prior statements that the taker revision's build or focused tests are pending are superseded; earlier historical test reports remain source-specific. [Implementation record](updates/2026-11-12-phase2-taker-flow-implementation.md).

**Phase 2 Taker Flow implementation — November 12:** application source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) now contains **26 registered metrics** (17 globally evaluable, nine asset-only), including `TakerBuyRatio` and `TakerImbalance`. The existing kline reader retains index-10 taker-buy **quote** volume, an opt-in exact-period feature engine calculates both metrics, legacy OHLCV cache **v1** remains readable, and cache **v2** persists source-verified taker fields with targeted repair of old cache windows. The existing diagnostic TestMode analyzer was extended in place; Monitor labels/colors and focused tests were updated. **Published and source-inspected; .NET build, new focused test execution and configured taker-flow raid are PENDING.** The earlier D-053 PASS cannot be reattributed to this feature. [Implementation and verification handoff](updates/2026-11-12-phase2-taker-flow-implementation.md).

**Phase 2 Taker Flow — source assessment started November 12:** [Source/persistence review](updates/2026-11-12-phase2-taker-flow-source-review.md) confirms Binance kline index 10 is currently discarded by `BinanceKlineClient`; `MarketCandle` and version-1 normalized warm-start cache contain no taker-buy quote volume. Proposed new asset-only metrics `TakerBuyRatio=B/Q` and `TakerImbalance=2B/Q−1` will reuse the existing pinned 5m kline pipeline, sum exact complete TrendMinutes periods and keep missing data UNAVAILABLE. **Implementation is not yet published**; preserving existing OHLCV cache warm-start behavior while safely refreshing missing taker fields is the principal design requirement. D-053 is closed at configured TestMode level; Phase 2 Taker Flow is the active development track.

**2026-11-12 D-053 configured verification — PASS:** user-run `.NET 10` solution build **PASS (12.9s)** at application source `e31635a1e67347918ca1bbf94d0fb64809b1cea0`; **Phase2Funding 28/28** and **Phase2AdaptiveAcquisition 8/8** (**36/36 focused offline checks**). The user-supplied log and `_data` archive show **four completed TestMode raids**, 519 COIN markets, **519/519 funding history coverage**, **4,169/4,169 available trigger inputs** per decision, **zero completed-raid metric warnings**, successful bulk-only funding acquisition (6/1/1/1 pages; no failures) and fresh determinate decisions. Obsolete OI/ratio warnings preceded the corrected analyzer reload. **D-053 source, focused checks and configured TestMode acceptance are complete**; non-TestMode PT delivery, startup SOM enforcement and Monitor browser acceptance remain unverified. **Next development: Phase 2 taker-flow assessment and implementation; do not repeat retired OI/ratio validation.** [Full D-053 configured evidence](updates/2026-11-12-d053-configured-testmode-validation.md).

**D-053 implementation and removal-audit checkpoint — November 12, 2026:** PTMagic source [`892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d`](https://github.com/HojouFotytu/PTMagic/commit/892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d) contains the completed removal of `OpenInterestChange`, `OpenInterestValueChange` and `GlobalLongShortAccountRatio`, including their acquisition/services/active caches/registry/Monitor integrations. The source audit compared the **22-metric pre-introduction baseline** [`66629347`](https://github.com/HojouFotytu/PTMagic/commit/66629347f0dc9c7b68ea9f1c3f5bf536f3d7c427), **27-metric pre-removal** `d101b5a0` and current **24-metric** code: all 22 original metric identities and scopes survive; `FundingRate` and `FundingSum` also survive. A real shared Unicode symbol-validator dependency was temporarily broken by deleting OI, then repaired by [`02820822`](https://github.com/HojouFotytu/PTMagic/commit/02820822b9bb) and [`d7847c46`](https://github.com/HojouFotytu/PTMagic/commit/d7847c46190b). No further major/critical removal-related defect was established by source inspection; **current-revision local build, 15-harness test execution and configured runtime acceptance remain unverified**. The earlier 18-harness PASS at `d101b5a0` is strictly **pre-removal evidence**. [Full read-only audit](updates/2026-11-12-d053-removal-code-audit.md) (links relative to repository root). **This checkpoint supersedes all contradictory claims below that removal is pending, that retired OI/positioning is active, or that its tests/feature work remain required. Dated implementation evidence is retained as history.** No rollback and no strategy-settings work.


**Updated:** November 12, 2026

## Current scope and immediate implementation — D-053

The approved future registry is **24 metrics**, replacing the current 27 by removing `OpenInterestChange`, `OpenInterestValueChange` and `GlobalLongShortAccountRatio`. **Source cleanup is complete and read-only audited at `892a5f1f`; local post-removal build/tests and runtime checks remain pending.** The previous live runs achieved 519/519 funding coverage with one bulk request; OI and ratio were limited by a shared 800-requests/5-minute conservative acquisition allowance. The owner elected full removal, including associated OI/ratio Phase 2B aggregates and OI/leverage/positioning-based higher-order concepts, instead of redesigning acquisition.

**Next:** verify the already implemented three-metric and source-family cleanup at its exact source SHA and retained funding, 17 global-capable metrics, seven asset-only metrics, and SOM/underlying-type safety. Then implement taker-flow from validated kline fields if possible, followed by funding/taker aggregates, flow conditions and liquidity/depth. Previously pending OI/ratio restart, coverage and endpoint validation are **canceled as release gates**. Preserve older evidence below strictly as historical. [D-053](DECISIONS.md#d-053--remove-binance-futures-open-interest-and-longshort-positioning-metrics-from-ptmagic-210) governs contradictory earlier sections.

**Workstream boundary:** This repository documents PTMagic application development only. It does not govern or modify the separate ProfitTrailer LONG/SHORT strategy-settings workstream. No strategy settings, PAIRS/DCA/INDICATORS files, or settings-development artifacts are in scope.

**Application branch:** `phase1/market-data-foundation`

**Current inspected application branch head:** `892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d` (D-053 removal complete, source-audited, locally unverified).

**Latest pre-removal full-suite application source:** `d101b5a03e01f8f76acf8cc9a6bde7214ff34aa2` (.NET 10.0.403 solution build PASS in 14.8s; 18/18 offline harnesses PASS; ConfigurationLifecycle 80/80 PASS). This code predates D-053 removal.

**Latest verified offline suite:** .NET 10.0.403 solution build PASS in 13.9s; **18/18 harnesses and 386 checks PASS** at `5a21a48`. The 9 new adaptive checks PASS, with eight nonfatal nullable warnings in two existing test projects. [Adaptive implementation and validation evidence](updates/2026-11-11-derivative-adaptive-acquisition-implementation.md). Live integration remains unverified.

**November 12 — Global Account Ratio provider-boundary correction:** A live PowerShell request for BTCUSDT 5m data returned 13 rows for an exclusive 60-minute window, including an aligned sample at exactly `startTime - 1 ms`. The ratio service rejected this as outside the request and logged only `InvalidOperationException`, explaining the observed 0 valid histories in two configured raids. PTMagic source [`6f6da51`](https://github.com/HojouFotytu/PTMagic/commit/6f6da519b783ee51b20df3c7dfd5cf91b004e630) now ignores only that exact aligned overlap, preserves the provider's original page count for pagination, and rejects all other out-of-window rows. Focused tests cover the 13-row provider response, cache exclusion, strict invalid-row handling and full-page restart pagination. **Published, not yet build/test validated.** The previously passed 18-harness, 386-check source is still `5a21a482711c8026b50fce10c55b3fb76f4075c3`. [Dated implementation record](updates/2026-11-12-global-account-ratio-boundary-fix.md).

**Current project handoff:** [SOM safety, Phase 2 derivatives and persistence](handoffs/2026-11-10-som-enable-only.md)  
**Current Monitor handoff:** [DashboardTop refresh resolved and Monitor interface state](handoffs/2026-11-11-monitor-dashboard-refresh-resolved.md)

This file describes the present state. Dated evidence stays in [updates](updates/README.md). The earlier append-heavy status is preserved in [history](history/2026-11-07-pre-reconciliation/STATUS.md). Accepted behavior is in [DECISIONS](DECISIONS.md); the complete plan is [roadmaps/CURRENT.md](roadmaps/CURRENT.md).

**November 10 — Market Trends positive color:** The existing Market Trends column displays its activation-time PriceTrend percentage when available. Positive values (>0%) are **green**, regardless of setting-trigger membership; nonpositive/unknown trends remain **white** if referenced by the selected setting, **gray** if unused. The Market Metrics gray/white/green trigger-color policy is unchanged. Monitor-only UI change published; the last reported 71/71 ConfigurationLifecycle PASS and solution build predate this color adjustment. Local build/browser verification of the new source is pending.

## November 11 — DashboardTop refresh restored

**Application:** [HojouFotytu/PTMagic](https://github.com/HojouFotytu/PTMagic), branch `phase1/market-data-foundation`.  
**Current inspected branch HEAD:** `f108cd1ab39c44103bed91d1899f90f86a830eb4`.  
**Dashboard fix:** [`de5ecc8`](https://github.com/HojouFotytu/PTMagic/commit/de5ecc8c3b8ef81d1a6305beebd075185342e395).  
**Current `Monitor/Pages/Index.cshtml` blob:** `6b953a2abdd8478b01644f1ea735361ce41343bf`; it still contains the fix. Later commits through `f108cd1` did not modify this file.

### Corrective change

The DashboardTop completion callback now checks that `cleanupOrphanedTooltips` exists before calling it:

```javascript
if (typeof cleanupOrphanedTooltips === 'function') {
  cleanupOrphanedTooltips();
}
```

This prevents the callback from aborting when a browser has a cached `custom.js` that does not expose that helper. The change was limited to `Monitor/Pages/Index.cshtml`.

The original DashboardTop jQuery `.load()` request, five-second refresh interval, request-running guard, tooltip initialization, and `.text-autocolor(false)` call remain. No PBL/Positions retrieval, calculations, rendering, DashboardBottom, ticker refresh, or ticker tooltip code changed.

### Verification

- **Local solution build:** The user pulled the fix and reported Core, PTMagic and Monitor all built successfully; total **15.6 seconds** (Core 4.0s, PTMagic 0.6s, Monitor 9.6s). The pasted build output did not include a `git log` SHA; the implementation commit at that point was `de5ecc8`.
- **Runtime:** The user subsequently confirmed that the **top dashboard is now refreshing properly**.
- The exact browser console error from the original incident was not captured. The missing-helper path was identified by source inspection; the runtime confirmation establishes that the refresh problem is resolved after the guard.

### Retained PBL rollback

The separate Possible Buys count endpoint, async count cache, and replacement AJAX experiment remain withdrawn. The original dashboard behavior remains: `MaxDashboardBuyEntries=0` hides the Possible Buys card. This refresh fix did not alter that behavior or validate live PBL count parity against PT.

**Disposition:** DashboardTop refresh is resolved. No dashboard refresh follow-up is currently open. See the [resolution evidence](updates/2026-11-11-dashboard-refresh-resolution.md) and [Monitor handoff](handoffs/2026-11-11-monitor-dashboard-refresh-resolved.md).

## Phase 2 — Binance Futures derivatives (D-051 adaptive acquisition offline validated)

The current approved ratio scope is **one public, opt-in, asset-scoped metric: `GlobalLongShortAccountRatio`**. It uses exact five-minute observations over each enabled MarketTrend's `TrendMinutes`; all expected timestamps are required, and missing data remains UNAVAILABLE. The window calculation averages implied long-side shares `r/(1+r)` and converts the mean back to a ratio; neutral is 1.0. The two top-trader metrics and their API-key-only endpoints are removed from current scope by D-051. No additional Binance Futures API key is required for the retained public global-account ratio.

Funding and the retained global-account ratio use persistent versioned compressed caches. Raw observations and verified coverage intervals are saved atomically; corrupt cache files are discarded fail-open. OI's existing disk cache remains unchanged. Cache paths and restart evidence are documented above.

**Validated D-051 baseline:** The top-trader/API-key path was removed and validated at `1a1f180`. The three user-configurable request budgets were removed and the compile correction was validated at `66067123635cbe68063713cbbc389793e5690fed`: Core/PTMagic/Monitor build PASS in 16.2s; 17/17 harnesses, 377 checks PASS. Earlier `f108cd1` evidence (384 checks) pertains to an obsolete three-source ratio implementation and remains historical.

**Adaptive source validated:** `5a21a482711c8026b50fce10c55b3fb76f4075c3` removes temporary 60-request defaults and uses a shared Binance rate-limit tracker, provider-specific five-minute quotas, response-weight feedback, 429/418 cooldowns, a fair per-page family scheduler and the existing MaxAnalysisAgeSeconds deadline. Native pagination, per-symbol safeguards, persistent caches and UNAVAILABLE semantics remain. The checked-in runner now has **18 harnesses**. **User-run validation (November 11, 2026):** Exact source `5a21a482711c8026b50fce10c55b3fb76f4075c3`, .NET SDK 10.0.403, Core/PTMagic/Monitor solution build **PASS in 13.9 seconds**, all **18/18 offline harnesses PASS (386 checks)**. New `Phase2AdaptiveAcquisition`: **9/9** focused groups PASS, including OI/global-ratio shared allowance, separate funding allowance, request-weight headers, 429/418 cooldowns, family admission, freshness/cancellation, and more than 60 pages in each family. Eight nonfatal nullable warnings remain in `Phase1SmsSummaryIsolation` (2) and `NormalizedPriceTrendMigration` (6). No live Binance, configured raids, ProfitTrailer API actions or Monitor browser acceptance occurred.

**Next:** Perform configured Unicode-market raid and two-startup persistence/request-reduction acceptance, recording the running binary SHA, request counts, restored coverage, metric values/availability and Monitor output. Live Binance/PT/Monitor acceptance remains pending. Taker-flow remains deferred until configured derivative persistence acceptance.

## November 11 — Latest Monitor formatting focused validation PASS

User-executed `.NET 10` solution build **PASS (15.7 seconds)** for Core, PTMagic and Monitor, with **75/75 ConfigurationLifecycle checks PASS** and no warnings/errors reported. Includes the latest Market-Wide Metrics page-local uppercase/gray/centering source check, plus the then-current PBL experiment, compact ticker and SOM checks. The PBL experiment was subsequently fully rolled back; this run does not validate current DashboardTop behavior. `git pull` reported "Already up to date" but **the local run did not print a source SHA**. At documentation review the existing PTMagic branch head was `44dd757e29808eaa8662fbdf8a63835efb02378a`; do not treat this as a locally stamped test SHA. Previous unverified-build statements for this change are superseded by this evidence.

**Offline build and focused validation are complete.** Live Monitor browser appearance, actual ProfitTrailer PBL count agreement and external PT/Binance integration remain unverified. No need to repeat these focused tests absent relevant source changes. [Evidence](updates/2026-11-11-monitor-market-wide-formatting-validation.md).

## November 10 — Market-Wide Metrics display correction (validation pending)

Corrected the reported left-aligned, white metric labels by adding **page-local, scoped rendering rules** in `Monitor/Pages/MarketMetrics.cshtml`. Seven group titles are now emitted **uppercase white**, metric subheadings are **muted gray**, and **all columns and stacked content are centered**. This avoids stale cached external `custom.css` overriding the new presentation. No analytics, Per-Market Metrics, or PT behavior changed. Extended one focused source regression check. Published on existing `phase1/market-data-foundation` branch; local solution build and browser verification are **pending** for this change. Prior **75/75 PASS** applies to earlier source.

## November 10 — Market Metrics and PT PBL focused validation PASS

The user's local `.NET` solution build passed for Core, PTMagic and Monitor (15.3 seconds); **ConfigurationLifecycle 75/75 PASS**, including the two new checks for centered/two-row Market-Wide Metrics headings and for retrieving PT's complete PBL even when `MaxDashboardBuyEntries=0`. No errors or warnings were reported. The `git pull` output showed "Already up to date" without a printed source SHA. At review the application branch head was `33c7a1ef80811677e5cc3559f561cfe773f31961`; do not claim this is an independently local-reported SHA.

The previous "build pending" statements for this batch are superseded by these passing results. **Browser layout verification and actual PT PBL count agreement remain unverified**; this was an offline source-level regression harness, not PT live API acceptance. Do not repeat these passed focused checks without another relevant code change. [Validation evidence](updates/2026-11-10-monitor-pbl-metrics-75-validation.md).

## November 10 — Market Metrics header alignment and accurate PBL count (build pending)

**Market-Wide Metrics:** seven grouped columns now use a separate **upper heading row** for uppercase white group names and **lower heading row** for muted-gray individual metric names. Trend/Timeframe/Markets headings span both rows. Every header and value column is centered, including group stacks; the Per-Market Metrics table and analytics computations are unchanged. Source check added for header structure and styling.

**Dashboard Possible Buys:** identified and removed an early return in `ProfitTrailerData.BuyLog` that prevented the native PT `/api/v2/data/pbl` refresh whenever `MaxDashboardBuyEntries=0`. Now the heading always uses the full cached PT PBL count independent of `Take(MaxDashboardBuyEntries)`, while the list stays hidden at zero and Positions occupies the full width below. The existing cache interval still bounds PT requests. Source regression added; allowing PBL fetches with a zero display limit changes PT API traffic compared with the former early return.

**Validation:** changes committed to existing PTMagic `phase1/market-data-foundation`. No local build, focused tests, or browser verification has yet been supplied for the newest changes. Previous 73/73 focused PASS predates these changes. Run `git pull --ff-only`, `dotnet build .\\PTMagic.sln` and `dotnet run --project .\\Tests\\ConfigurationLifecycle\\ConfigurationLifecycle.csproj`.

## November 10 — Monitor focused build/validation evidence (PASS)

**User-local evidence:** three `.NET` solution builds passed (14.5s at explicit `438acbe`; 12.1s at explicit `3bd6eb5`; 11.0s on a later invocation without a printed SHA). The last two focused `ConfigurationLifecycle` runs passed **72/72** and **73/73**, respectively. The final pass includes the new zero-limit dashboard count/full-width Positions assertion, the compact global ticker tooltip, and SOM lifecycle checks. No compiler warnings appeared in these outputs.

**Source identity:** latest inspected PTMagic development branch head `16cfebced666bff3203ce3bea44f1bacd15a1ce2`; however, the final local invocation did not print its SHA, so do not claim it was independently SHA-stamped. Previous 337/337 all-harness acceptance at `fb94373` remains separate.

**Acceptance:** current Monitor changes **built successfully and passed focused regression checks**; live Monitor/browser layout (zero and positive buy limits, tooltip and metric table rendering) remains unverified. The earlier “build pending” language for these Monitor changes is superseded by this note. No need to repeat already passed checks without an additional source change. [Detailed evidence](updates/2026-11-10-monitor-focused-validation-73.md).

## November 10 — Dashboard zero-limit Possible Buys layout (pending build)

The Monitor dashboard now preserves the **Possible Buys (N)** heading (and its Buy Analyzer link) when `MaxDashboardBuyEntries=0`, displaying it as a compact full-width row **above** Positions. The buy table remains hidden and Positions receives the whole row. Any positive limit continues to render the original two side-by-side cards. Count is the actual `PTData.BuyLog.Count`, not the number of entries displayed. Only `Monitor/Pages/_get/DashboardTop.cshtml` and a focused `ConfigurationLifecycle` source regression assertion changed. No analyzer, PT, or SOM behavior changed.

**Acceptance:** GitHub source published on existing PTMagic `phase1/market-data-foundation`; local .NET build, the focused ConfigurationLifecycle test and browser checks for zero/nonzero limits are **not yet recorded**. Run `git pull --ff-only`, `dotnet build .\\PTMagic.sln` and `dotnet run --project .\\Tests\\ConfigurationLifecycle\\ConfigurationLifecycle.csproj` from the existing clone.

## November 10 — Compact Global Setting header tooltip (build pending)

The Monitor header's Global Setting `(i)` tooltip now shows only the instance name, full selected GlobalSetting name, `Delivered to PT` or `Not Delivered to PT`, and a conditional `Startup SOM` line. Delivery is positive only when the selected name matches the confirmed applied setting and the delivery status is Applied/Unchanged; otherwise the tooltip does not imply that the selected configuration reached PT. The SOM line depends on PTMagic's acknowledged startup-enable flag, **not a live read of ProfitTrailer's global SOM state**. Full diagnostic detail remains on Status Summary. A dedicated CSS class prevents name wrapping. No PT API or trading behavior changed.

**Source:** existing application `phase1/market-data-foundation` branch. One focused ConfigurationLifecycle source assertion was added. **New source has not yet been compiled or browser-validated locally.** Run `git pull --ff-only`, `dotnet build .\\PTMagic.sln`, and `dotnet run --project .\\Tests\\ConfigurationLifecycle\\ConfigurationLifecycle.csproj`; verify the compact tooltip visually.

## November 10 — Seven-column grouped Market-Wide Metrics display (build pending)

The Monitor **Market Metrics** page now groups the same **17 market-wide metrics** into **seven columns**, with bold group headings, vertically stacked individual metric labels, and values in matching order for each trend. Groups: Price Direction (3); Market Structure (3); Volatility (2); Volume Expansion (3); Volume Concentration (2); BTC / ETH Volume Share (2); BTC Correlation (2). Existing Trend, Timeframe, Markets, numeric formatting/colors, metric/availability tooltips and the Per-Market Metrics table are unchanged. A scoped CSS rule aligns headings/values and permits the existing horizontal table scroll when needed.

**Source review:** all 17 original metrics appear exactly once in the seven group definitions; both markup loops consume the same ordered definitions. This is Monitor presentation only; no metric calculations, trigger conditions, retention requirements, or PT/SOM behavior changed.

**Current acceptance:** published on the existing application `phase1/market-data-foundation` branch; no new .NET solution build or browser verification has yet been provided for the grouped-table change. Previous offline 337/337 and focused 71/71 results are earlier-source evidence and not automatic acceptance of this UI. Run `git pull --ff-only` then `dotnet build .\\PTMagic.sln`; visually inspect stacked labels/values across multiple MarketTrend rows and preserve metric tooltips.

## November 10 — Corrected Global Settings Log layout (pending local build)

**Owner-directed UI:** exactly two market-data columns, **Market Trends** and **Market Metrics**, following Activation Time / Setting / Active Time. The separate Activation Triggers column, expression, and TRUE/FALSE labels have been removed from the page. All configured MarketTrends are listed gray unless referenced by the selected setting (white). All configured metrics are listed gray unless referenced (white); a condition whose recorded trigger result is TRUE is **green**. Asset-only metric names are included without a fabricated global value. A selected setting's own recorded trigger set determines colors, not later analytics. No changes to trading logic, metric calculations, SOM, or provider acquisition. Historical entries lacking full metric snapshots cannot be reconstructed reliably.

**Implementation:** committed to the existing PTMagic `phase1/market-data-foundation` branch. **Validation:** newest change not yet locally compiled or browser-tested; the earlier full 337/337 PASS belongs to source `fb94373` before the UI correction. Focused command after `git pull --ff-only`: `dotnet build .\\PTMagic.sln` and `dotnet run --project .\\Tests\\ConfigurationLifecycle\\ConfigurationLifecycle.csproj`. Visually check two columns and white/gray/green logic.

## November 10 — SOM and Monitor validation accepted (latest evidence)

**Exact verified application source:** `fb94373d8928b681e3ebe1f7209bd1439db42e72`. The user ran the existing full validation script twice: .NET SDK 10.0.403 solution builds **PASS** in 15.6s and 10.3s; **all 16 offline harnesses and 337/337 test groups PASS in both runs**. This includes 71 ConfigurationLifecycle checks (SOM enable-only, startup manual-release notice, new metric snapshots), 28 Monitor settings roundtrip checks and 13 DecisionHistory checks. The first build reported eight nonfatal pre-existing nullable test-source warnings; the second reported no warnings, consistent with incremental compilation. No live exchange, PT API or browser acceptance is claimed.

The Market Metrics History Requirements **UI panel** is removed; its diagnostic calculations remain active. Global Settings Log captures all available **market-wide** metrics across configured trends at entry creation and highlights a metric in white when referenced by any selected-setting trigger (even if FALSE/UNAVAILABLE); other metrics are gray. Existing history must not be fabricated from later snapshots. The red startup `PT: SOM` notice lasts only the first two raids; PTMagic never automatically requests global SOM OFF and the user releases it manually. **Do not rerun this completed offline suite as a prerequisite for new Phase 2 work.** Next development: distinct Futures global account, top-trader account and top-trader position long/short ratios. Configured runtime and Monitor browser verification remain separately open.

**Evidence:** [November 10 — 337-group offline validation](updates/2026-11-10-som-monitor-offline-validation.md).

## November 10 — Monitor metric audit and removed History Requirements UI (UNTESTED)

**Application source:** `f95ace1a0d8300cb63becf04e6a774439b505f71` on the existing `phase1/market-data-foundation` branch. The Market Metrics page **no longer displays** the History Requirements panel. Metrics calculation/readiness, OHLCV/OI/funding retention, warnings and diagnostic generation remain unchanged.

**Global Settings Log:** each new setting log entry now captures all configured market-wide metrics across all configured trends **at selection time**. Entries are gray by default; entries whose metric/trend participates in the selected setting's activation-trigger set are white, irrespective of whether the condition was TRUE, FALSE or UNAVAILABLE. Activation Triggers remains an independent condition/result audit. Asset-only metrics have no global aggregate to display; older historical records are never reconstructed from new data. Retained DEFAULT has no highlighted values if no evaluated trigger set selected it.

**Validation:** authored two new ConfigurationLifecycle assertions, but **no updated local .NET build, complete regression run, or browser validation has occurred**. The prior SOM safety regression testing is also pending. Run the existing full fail-fast validation script, inspect the Status Summary display for both matching and retained settings and check the Market Metrics page no longer contains the panel. Full-suite count must be taken from actual execution; do not treat the old 332/332 evidence as validation of this source.

## NEXT CHAT — verify SOM safety changes

Application source `891f709010c867259a6cde3df8e9c82781091b7f` (existing `phase1/market-data-foundation` branch) contains enable-only startup SOM, manual ProfitTrailer release, legacy release-checkpoint migration, and the red `PT: SOM` ticker plus raid-summary warnings on startup raids 1–2. **The source has NOT yet passed its new local .NET build or regression suite.** Last verified source `49f2aab66592b6e2922097ca5242b5a614090602` passed **332/332** before these changes.

**First action:** run/review `Tests/Phase2OpenInterestIncremental/Run-Phase2Validation.ps1`, fix any errors on the existing branch, and record actual test results with exact SHA. Never automatically issue global SOM `enabled=false`. Disappearing ticker after raid 2 is not proof of PT state and does not switch SOM off. After SOM validation, resume Phase 2 separate global account, top-trader account, and top-trader position long/short ratio metrics.

[Complete active new-chat handoff](handoffs/2026-11-10-som-enable-only.md). Only specified unfinished Phase 1 *configured integration* tests were deferred; normal source builds and regressions remain mandatory.

## November 10 — Startup global SOM made enable-only; two-raid manual-release warning

**Safety correction source:** `891f709010c867259a6cde3df8e9c82781091b7f`, existing PTMagic branch `phase1/market-data-foundation`. **Published, not yet build/regression verified.** The previous verified 332/332 offline tests were for source `49f2aab66592b6e2922097ca5242b5a614090602` before this change.

The startup SOM API in PTMagic is now **enable-only**. The application no longer issues global `enabled=false` after normal analysis or configuration delivery, nor from restart/legacy release checkpoints. When `StartupSellOnlyMode=true`, an initial startup may send `enabled=true` to ProfitTrailer before long data loading; the user must manually disable global SOM in ProfitTrailer when ready. Without an ownership-aware live state API PTMagic cannot establish whether SOM is presently on, so it must not claim live-state monitoring or automatic restoration.

The checkpoint is versioned to schema 2 with enable intent, acknowledgement, and manual-review metadata. Old pending-release checkpoints migrate into manual review, never an automatic `false` request. An unacknowledged enable blocks unsafe bootstrap rather than repeatedly overriding manual choices. Normal user-selected settings continue to be delivered after conclusive analysis independently of the global SOM flag. TestMode never sends a remote SOM command.

**User-visible notice:** on the **first two raids of each startup**, when PTMagic requested the SOM guard, the RAID SUMMARY logs a warning to manually release SOM in PT. The shared Monitor ticker row displays a **red `PT: SOM`** badge alongside Selected Global Setting, SMS and PT health, with an information tooltip explaining startup activation, continued block on new/DCA buys, and manual release. The ticker disappears after raid 2; it does not verify the live PT flag or secretly switch it off. The underlying manual-review status remains inspectable in Status Summary.

The new source-level Monitor ticker regression assertion is included in `ConfigurationLifecycle`. The exact code and all normal regression projects **still require a fresh .NET build and execution**; the 332 previous passing groups belong to the pre-SOM implementation. The user-visible warnings are scoped to the first two startup raids, not a real-time read of ProfitTrailer's SOM state.

**Mandatory verification:** updated `ConfigurationLifecycle` offline regressions cover no-auto-disable behavior, interrupted startup, restart, legacy checkpoint migration and first-two-raid notice. Execute the complete `Tests/Phase2OpenInterestIncremental/Run-Phase2Validation.ps1` .NET build and all offline harnesses. UI/browser rendering remains a separate acceptance step.

## November 10 — Funding and open-interest deterministic regression PASS

**Verified exact application source:** `49f2aab66592b6e2922097ca5242b5a614090602` · **.NET SDK 10.0.403** · solution build **11.0 seconds** · **16/16** offline harnesses, **332/332** test groups. All **17 funding tests**, **35 open-interest tests**, and **280 pre-existing regression groups** passed. Eight nonfatal nullable warnings remain in two older test harnesses. [Full source-attributed evidence](updates/2026-11-10-phase2-funding-offline-validation.md).

The current source includes an additional **Monitor Global Settings activation-trigger audit** change beyond the previous funding checkpoint. Core/PTMagic/Monitor compilation and 28/28 existing Monitor settings roundtrip checks passed, but the new Monitor screen has **not** been independently browser-tested.

**Acceptance:** Funding and OI **deterministic development tests PASS at this source**. Live Binance history, ordinary configured raids, remote PT API acceptance and user-interface/browser checks are not established by these offline results. The separate specific deferred Phase 1 integration cases remain open. Next Phase 2 code work: distinct account/position long-short ratios with mandatory new unit/regression tests.

## November 10 — Phase 2 funding-rate acquisition and normalization published

**Application implementation source:** `6430bab1afa262fadd4ae31199c11084508b28c7` (`phase1/market-data-foundation`).

Funding history is now an opt-in, Binance USD-M Futures-only data family using the documented `GET /fapi/v1/fundingRate` API, bounded ascending pages and the existing HTTP rate limiter. Each observation retains its native signed decimal `fundingRate`, `fundingTime`, `rateType` (Regular/Special/Unknown), and available `markPrice`; future `premiumIndex` funding estimates are not substituted for settled history.

The two new per-asset metrics are `FundingRate` (latest **Regular** settled rate in the selected MarketTrend) and `FundingSum` (sum of **Regular** settled rates across that MarketTrend). Their output is in **percentage points** (native decimal rate ×100), not annualized. Special funding from stock dividends is separate and not included; an unclassified type makes affected metrics unavailable rather than inventing zero or guessing Regular. Complete funding history must be retrieved before either metric is valid. An exhausted empty period yields a valid zero for the `FundingSum` only; absent regular settlements make `FundingRate` unavailable.

**Dynamic retention contract:** History begins at the longest funding-enabled Exchange MarketTrend's `TrendMinutes`, with no fixed 8-hour rate schedule or independent retention-hours setting. The `FundingMaxRequestsPerRaid` property controls acquisition only (default 60, allowed 0–400; 0 disables). Provider pages are limited to 1000 observations and two pages per selected symbol per raid; incomplete pages remain unavailable until pagination completes. Source is kept in a separate in-memory store and the existing metric/trigger/export/Monitor path is reused. No funding requests are made for configurations without funding metrics, or on Binance Spot/US.

**Verification:** 17 new offline funding case groups have been authored and added to the now **16-project** fail-fast development runner. **No .NET build or execution of these new funding tests has been performed.** The earlier **315/315** deterministic PASS at source `5f51faaa` belongs to the preceding OI-only code, not this new funding source. Separate Phase 1 configured integration testing remains deferred; normal Phase 2 builds and regressions remain mandatory under D-045. The next Phase 2 family is account/position long-short ratios; provider-specific fundingIntervalHours metadata, live funding API acceptance and configured live integration remain pending.

## November 10 — Phase 2 offline build and full regression suite PASS

**User-run acceptance evidence:** exact source `5f51faaa0db928cf33c52f6f93ca6f1b301735fb`, .NET SDK **10.0.403**, solution build **11.3 seconds** (Core, PTMagic, Monitor), followed by **15/15 offline harnesses and 315/315 test groups passing**. Phase 2 OI raw mapping passed **18/18** and incremental cache/metric integration passed **17/17**. The preceding `CS4008` test fixture error was corrected at this source. Older nullable-reference warnings remain nonfatal (two in Phase1SmsSummaryIsolation; six in NormalizedPriceTrendMigration).

**Status:** Phase 2 open-interest **deterministic development acceptance complete** at the exact tested source; configured live Binance data acquisition, native PT integration and Monitor/browser acceptance remain unverified. The specific outstanding Phase 1 integration scenarios remain deferred under D-042/D-045, **not** the Phase 2 offline tests. [Full 315-group evidence](updates/2026-11-10-phase2-oi-offline-validation.md).

## November 10 — Testing scope clarified (D-045)

The owner deferred only the specific remaining Phase 1 configured-runtime / PT API / Monitor-browser integration acceptance checks discussed before moving to Phase 2. Phase 2 compilation, deterministic feature tests and affected regressions were **never deferred**. New source must be built and relevant harnesses executed before marking a development batch validated.

**Result (November 10):** The required .NET build and all 15 offline harnesses subsequently passed at exact source `5f51faa` (315/315 groups). This section preserves the original testing-policy clarification; see the new result above. The fail-fast PowerShell runner is available at `Tests/Phase2OpenInterestIncremental/Run-Phase2Validation.ps1` in the application repository. The Phase 1 configured integration checks remain separately pending, not waived.

## November 10 — OI retention corrected to MarketTrend-derived history

**Correction source:** `0ae76f4c7886397a06ad346b42a375f6aa06be00` on `phase1/market-data-foundation`.

The previously introduced independent `OpenInterestRetentionHours=72` setting and hard 672-hour software horizon were incorrect and have been removed from the application, supplied analyzer templates, and calculations. For each configured `MarketTrend` that explicitly enables `OpenInterestChange` and/or `OpenInterestValueChange`, the requirement is its exact `TrendMinutes` plus the reference/overlap observation. The OI collector retains enough history for the **longest eligible OI-enabled MarketTrend**, and recalculates that requirement when the configuration changes; no fixed history duration or 72-hour default controls OI.

`OpenInterestMaxRequestsPerRaid` remains an independent **request budget**, not a history duration (default 60, 0 disables acquisition). The provider's roughly one-month historical data availability remains an external source limitation: if the requested horizon or exact observation is not obtainable, the metric remains **UNAVAILABLE** rather than being silently shortened. Requests, memory and disk cache storage remain bounded for safety, but their caps are not a substitute for user-specified analytical history requirements. OHLCV `StoreDataMaxHours` continues to govern the existing OHLCV store separately.

The Monitor History Requirements view now distinguishes OI-derived duration and provider availability from OHLCV retention; OI no longer displays misleading `0 h` retention/capacity sufficient labels. Offline regression cases were extended for dynamically selected horizons, greater-than-72-hour history, and per-source independence. **Superseded result:** the later November 10 full offline build and 315/315 checks passed at `5f51faa`. Other runtime/browser/actual PT acceptance remains deferred under D-042.

## November 10 — Phase 2 incremental open-interest integration

**Application checkpoint:** `b723f76664aa0de6b76de3f5ddf281c036c32275` (`phase1/market-data-foundation`). The second Phase 2 implementation batch now connects the optional Binance USD-M open-interest client to a per-symbol, independently bounded cache and the normal normalized MarketTrend metric pipeline.

**Selectable asset-scoped metrics:** `OpenInterestChange` measures the percentage change in the Binance-native historical `sumOpenInterest` field. `OpenInterestValueChange` measures the percentage change in the separately reported `sumOpenInterestValue` field. Both use exact five-minute historical endpoints over the configured `TrendMinutes`; missing, mismatched or unaligned samples remain unavailable. Do not interpret reported value as a reconstructed quote notional.

**Opt-in config:** `MarketTrend.Metrics` must explicitly list either metric. OI history is **automatically derived from the longest OI-enabled MarketTrend** and is independent of OHLCV `StoreDataMaxHours`. The former `OpenInterestRetentionHours` property has been removed. `MarketAnalyzer.OpenInterestMaxRequestsPerRaid` defaults to **60** (range **0–400**, zero disables OI acquisition). Every request is a bounded single page (maximum 500 rows); pages are retrieved serially with fairness across markets and up to two pages per symbol per raid. The existing shared Binance HTTP transport applies retry/rate limits. The OI disk cache is per-symbol, compressed/versioned, validates integrity and timestamps, and is not authoritative for unavailable metrics.

**Integration:** after frozen-universe selection but before normalized metric evaluation, the runtime refreshes only the OI-enabled Futures asset population, using the existing pinned raid timestamp. The metric registry, existing asset trigger resolver, exported `MarketTrendAnalytics.json`/Monitor snapshot and independent history requirements now recognize OI. Spot and Binance US never fetch Futures OI. Existing PriceTrend-only configurations make **zero new OI requests**.

**Validation status:** 15 additional incremental offline case groups were authored alongside the original 18 raw OI groups. Source review was performed, but **no .NET build or C# harness execution occurred** in this turn. Therefore compile and runtime acceptance remain **UNVERIFIED**. The owner's deferral of further runtime testing remains in force; it is not a claim that the new code has passed.

**Remaining Phase 2:** offline OI regression testing has passed; next implement and test funding, distinct account/position ratios, and taker-flow adapters, then Phase 2B aggregates. Live OI provider/runtime verification remains a separate pending gate. The full Phase 1 PT API/browser checks remain deferred.

## November 10 — Phase 2 started; further Phase 1 testing deferred

**Owner decision:** Resume market-analysis feature development now. Defer the remaining configured runtime, PT API, browser, Spot/US, non-USDT, and two-startup acceptance checks. Preserve existing evidence and open issues; do not convert untested items into PASS or require another Phase 1 validation run before continuing Phase 2.

**Source:** `314214b1a20bcddd1643b8fa8df032db5463b04d` on `phase1/market-data-foundation` publishes an optional Binance USD-M futures open-interest source foundation: raw current/history endpoint models, native quantity/value preservation, exact-time horizon change calculation, provider page bounds, and **18 authored offline test groups**. It is not yet integrated into normal analyzer raids or selectable MarketTrend metrics, and **no .NET build or tests of this new commit have been executed** in this turn. Next: implement bounded opt-in OI collection and application metric registration. [Phase 2 handoff](handoffs/2026-11-10-phase2-open-interest.md).

## November 9 — Reused configured TestMode acceptance evidence

The prior LONG and SHORT performance reports and their stored decision-audit CSVs were reviewed again, without a fresh configured run. The SHORT audit contains **358 TestMode decisions** (238 at `a0b375c`, 120 at `86c7d2b`), with **352 fresh**, **six deferred**, **zero recorded confirmed PT deliveries**, and **two consecutive fresh decisions** near the end of the November 9 capture. The latest SHORT snapshot previously reviewed has nine trends, 250/250 valid global markets, 717/717 asset markets, and sufficient 100-hour history. The present source `87b9eaa` differs from `86c7d2b` only in the changelog and three NLog console configurations; the analyzer/delivery engine is unchanged. These observations are **accepted for the tested engine's configured SHORT TestMode decision/no-delivery behavior**; they do not establish actual PT API action, paired raw RAID SUMMARY log lines, or browser acceptance.

The LONG review has 380 PTM TestMode decisions and 117 PTM non-TestMode decisions; 36 of the latter were applied. These must not be conflated with TestMode. Historical SHORT preset-file errors and transient locks remain separate reliability concerns. Do **not** request repetition of the recorded 358 SHORT TestMode decision cycles or 117 LONG delivery decisions as a prerequisite to accepting the evidence already available. Exact file/log identity, live PT API acknowledgements, Monitor editing, and configured restart comparison remain distinct pending gates. See [reused configured evidence](updates/2026-11-09-reused-configured-testmode-evidence.md).

## November 9 — Uniform TestMode console styling

Application source `87b9eaa1c865e39d8fff6a657e1b332012be8c16` adds the same `Magenta` NLog `ColoredConsole` highlighting condition for every case-insensitive `TestMode` message in `PTMagic/nlog.config`, `Monitor/nlog.config` and the packaged default PTMagic `nlog.config`. INFO/WARN levels and file output are unchanged. **User-local validation PASS (November 9):** `dotnet build` succeeded for Core (4.0s), PTMagic (0.7s) and Monitor (9.1s) in **15.1s** overall; all three logging config XML and `highlight-row` checks printed **PASS**. `git pull --ff-only` reported *Already up to date*. The command did not print the checked-out commit SHA. **Console color rendering and deployment to the live runtime remain unverified.** Existing installed `nlog.config` requires deployment or copying the new config into the correct runtime folder.

## November 9 addition — warm-start normalized OHLCV

**Published and focused-build verified:** `925db7c153ee4d53cfe3b7bf736318e7a30bccf1` adds compressed, versioned, atomic per-exchange/symbol normalized candle checkpoints under `_data/NormalizedOhlcvCache`. The regular anchored refresh is still required to verify gaps, history capacity and freshness; invalid files are ignored and recovered through the exchange. Cache writes are throttled.

Eight test groups in `Tests/NormalizedWarmStartCache` passed **8/8** at `925db7c` on November 9. The same execution passed Phase1AnalyticsReliability **16/16** and Phase1COhlcv **13/13**, **37/37 focused checks**. Core/PTMagic/Monitor solution build passed in **18.3 seconds** using .NET SDK **10.0.403**. The authored inventory is **280** groups. The earlier **272 passing groups** remain evidence across `86c2ea3` and `d331fbd`; the new executable code at `925db7c` **passed its focused .NET build and 37/37 checks**. Configured two-startup runtime cache reuse remains unverified. The cache does not replace the separate legacy minute-tick data reconstruction. [Decision D-040](DECISIONS.md#d-040--targeted-persistent-ohlcv-warm-start-now).

## Publication status

The earlier settings/Monitor-help source was published at `a0b375c`. The current source checkpoint is `925db7c`. It adds [the cumulative effective-change record](CHANGELOG-2.10.md) with PR/merge guidance, completes the explicit startup SOM default in the development general-settings template, and clarifies the existing Monitor APPLICATION toggle with visible TestMode help. The packaged default already contained StartupSellOnlyMode=true. Engine code and test cases are unchanged. The two Telegram fixture corrections were executed successfully at `d331fbd`; build and harness evidence retain their actual execution revisions. No new .NET build or browser result is claimed for the documentation/template/static-view update.

The user's standing authorization covers publication of PTM 2.10 development changes to the application and documentation branches in [D-038](DECISIONS.md#d-038--standing-authorization-to-publish-ptm-210-development), without renewed conversational approval. Actual tool restrictions remain binding. The current handoff pins the published source for user-local verification; earlier passes remain attributed to the source actually tested.

## Present conclusion

The November 7 implementation addresses the assessed configuration lifecycle defects, adds startup global sell-only protection through ProfitTrailer's control API, repairs Monitor row preservation and missing-reference handling, strengthens normalized acquisition/decision freshness, reports history requirements, aligns Concentration ranking with its trend duration, implements Phase 1D BTC correlation, and adds bounded decision history.

The startup API design supersedes the earlier unpublished full-preset overlay. The guard request carries `enabled=true` and the configured API token; it does not carry a properties payload. Normal configuration delivery and API guard release are separate acknowledged actions. The current contract is [D-037](DECISIONS.md#d-037--direct-global-som-api-supersedes-the-startup-preset-overlay).

**Current evidence level: all 272 checks in twelve harnesses have passed across two recorded runs. Ten harnesses passed 193 checks at `86c2ea3`; ConfigurationLifecycle passed 66 and DecisionHistory passed 13 at `d331fbd`, where Core/PTMagic/Monitor also built successfully. Deterministic acceptance is complete; configured runtime, actual PT API, and browser acceptance remain open.** [Exact-source evidence](updates/2026-11-07-completed-harness-validation.md).

The source checkpoint identifies the implementation snapshot. Do not infer a new deployment from documentation or from a 2.10.0 version string.

### Latest reported build and completed continuation

The latest user-run build identifies source `d331fbd059041241069646c3bb82ac6549423a70` and .NET SDK 10.0.403. Core, PTMagic, and Monitor built successfully in 10.9 seconds. ConfigurationLifecycle passed all 66 checks, and DecisionHistory passed all 13. The continuation completed successfully.

The earlier run at `86c2ea3ff430b62e654f929a222935ec53ea8fa6` built the same application projects in 15.8 seconds and passed 193 checks across the first ten harnesses, including 40 TriggerConfigurationValidation and 28 MonitorSettingsRoundTrip checks. It stopped on the lifecycle fixture's CS0118 type/namespace collision. Explicitly qualifying the two Telegram constructors was the only executable change before the successful continuation; production source and test expectations were unchanged. The 272 total therefore combines evidence from these two revisions, rather than claiming a new full-suite run at `d331fbd`.

The earlier validation fixture failure at `78967a7` is now resolved by the 40/40 result, including both added sentinel boundary cases. That [earlier evidence](updates/2026-11-07-build-and-partial-harness-validation.md) remains historical. Nullable warnings in Phase1SmsSummaryIsolation and NormalizedPriceTrendMigration did not prevent their passes.

The user subsequently supplied another log using a configured runtime directory separate from the Git checkout. Its first raid loaded the default properties, completed, and reported a switch to a non-default setting; the next raid loaded only 13 PAIRS, 12 DCA, and 11 INDICATORS lines, then requested bare `symbol=USDT` with an empty MainMarket and failed. Neither raid contains the current code's unconditional `Source revision` or `Analysis main market` lines. Its stack locations also correspond to the older code layout. The process therefore executes pre-fix Core behavior; its exact source SHA and loaded DLL path are unknown. The runtime working directory and version 2.10.0 label do not identify the assembly used.

The log lacks the TestMode banner and reports `PT Config updated: Yes` after the first raid. It is not TestMode acceptance of the current implementation, and that reported update does not validate the new guard/acknowledgement logic. The next validation selects the freshly built DLL by absolute path while retaining the existing runtime working directory and TestMode configuration. This makes binary selection explicit without copying or overwriting private files. A permanent installed-launcher update must deploy a coherent application bundle, not Core.dll alone, and preserve settings, presets, data, and logs.

The main-market corrections preserve inherited preset assignments for null property groups, resolve and validate the exact `market` value before exchange I/O, and use the USDT price identity without a ticker request. Their lifecycle regressions now pass, including invalid-input rejection before exchange collection. Current normalization rejects an empty quote before the bare-USDT request seen in the log. The later explicit compiled-DLL launch reached preset validation, then stopped because the Default setting referenced a missing preset file. This occurs before guard enable or exchange loading. The user subsequently reported a long initial run underway and asked about SOM while TestMode was enabled. No completed result or exact running source was supplied for that run. Collect its `Source revision`, `Analysis main market` and completed-raid output; TestMode cannot establish native PT SOM activation. The current template/help changes do not require interrupting that run.

## Accepted pre-change evidence

| Evidence | Result and limit |
|---|---|
| User-local .NET 10 build | Passed at the November 5 baseline associated with `d0b0b87` |
| Six deterministic harnesses | 88 checks passed: readiness 5, Phase 1C 13, SMS summary isolation 5, trigger logic 29, normalized migration 18, metric warnings 18 |
| Binance Futures USDT TestMode | Nine raids reviewed; no PT writes in TestMode |
| Return availability | 250/250 global and 519/519 asset returns on the requested uncapped diagnostic trends; configured capped variants retained their distinct populations |
| Export/runtime consistency | 5,192 matching normalized per-asset PriceTrend values, zero differences; this compares two normalized outputs, not the old legacy calculation |
| OffTrigger | A positive BTC off branch ran, followed by same-raid reactivation while its activation condition remained true; lasting deactivation was not established |
| Fiat conversion | USDT identity case only; non-USDT historical quote conversion remains unverified |
| Source provenance | The source SHA was inferred from the preceding workflow; deployed logs printed 2.10.0, not the exact commit |

[Detailed nine-raid evidence](updates/2026-11-05-price-compatibility-nine-raid-testmode.md). The earlier pinned-time cold-start correction was separately [verified in Futures TestMode](updates/2026-11-05-pinned-boundary-fix-futures-verified.md). Its accepted result does not cover the new tight-retention request-window case.

## November 7 implementation and acceptance

The twelve harnesses now have passing execution evidence split between `86c2ea3` and `d331fbd`. The 66 lifecycle checks exercise production components with fake transports; the 13 history checks exercise production storage and capture paths with temporary fixtures. The table below separates that deterministic evidence from the remaining configured-environment acceptance.

| Area | Current source behavior | Acceptance still required |
|---|---|---|
| Final SMS removal | A nonempty-to-empty SMS transition is a configuration change; the clean-rebuilt-properties regression passes | Configured repeated-raid removal, actual acknowledgement, persistence, and failed-delivery retry |
| Desired / pending / confirmed delivery | Failed/partial delivery preserves acknowledgement and retries the same desired payload; deterministic cases pass | Actual PT transport acknowledgement/failure and configured restart recovery |
| Same-name reload / partial delivery | Current-definition reload and A→failed B→A replay cases pass with fake senders | Configured reload and multi-target recovery |
| Startup state | API enable precedes bootstrap; fresh conclusive normal acknowledgement precedes release; ordering/failure/retry cases pass with fake transports | Native per-target enable/release acknowledgement and configured startup recovery |
| Global SOM behavior and ownership | User clarified: global SOM blocks new buys and DCA buys while allowing sells; no prior-state readback/restoration is implemented | Confirm native behavior and explicit flag ownership in the configured PT environment; distinguish intended contract from observed execution |
| Guard checkpoint and tokens | Separate checkpoint, token alignment, base paths, redaction, restart state, and TestMode isolation pass in the lifecycle harness | Configured filesystem recovery and the actual PT targets/context paths |
| Startup opt-out | No new guard without an owned operation; pending PTM-owned recovery still resumes; both deterministic cases pass | Configured opt-out/restart behavior with known and unknown prior state |
| Monitor trigger editing | Rows preserve their MarketTrend/Metric/Tag identity and persisted precision; 28/28 round-trip checks passed at `86c2ea3` | Browser save/reload for multiple metrics on one trend |
| Reference validation | Broken MarketTrend references are rejected during configuration validation; defensive evaluation treats absent inputs as unavailable; all 40 validator checks, including sentinel boundaries, passed at `86c2ea3` | Verify actual startup/reload rejection |
| Main-market bootstrap | Exact parsing, null-group inheritance, fresh-summary bootstrap, invalid inputs, and exchange identity boundaries pass | Updated configured process identity, intended PAIRS market, and a successful USDT raid |
| SMS unavailable observations | Unknown activation, invalid age/time/volume, and AND/OR/negation cases pass in the deterministic harnesses | Configured repeated-raid selection, persistence, and output inspection |
| Pinned normalized acquisition | Network request windows and retained samples honor the raid's pinned analysis boundary | Tight retention while requests cross a five-minute close; next-raid advancement |
| Decision freshness | Stale raids, post-acknowledgement expiration, and volume-only configurations retain/defer protection in passing lifecycle cases | Configured slow bootstrap and decision-age behavior on real observations |
| History requirements | Per-metric reports distinguish complete history, current-raid slots, all-alignments retention, and configured capacity | Period/alignment calculations, dependencies, insufficient-store warnings, Monitor export |
| Return Concentration | Ranking volume uses TrendMinutes at the same normalized endpoint as the return; Top10-minus-remainder meaning and 100% coverage remain | Short/long trend windows, complete ranking population, min eleven markets, deterministic ranking |
| Phase 1D correlation | Exact synchronized simple-return Pearson vectors; N=30 default; asset plus global mean/median metrics; 21/21 harness checks passed at `86c2ea3` | Configured history, coverage, export/trigger/Monitor integration, and runtime acceptance |
| Decision history | All 13 checks pass: append/rotation/retention/quota, interrupted and oversized records, acknowledgement isolation, actual capture paths, and sensitive-data exclusion | Configured raid provenance, filesystem behavior, and integration with runtime summaries |

Detailed issue tracking: [configuration lifecycle and analytics reliability](issues/003-configuration-lifecycle-and-data-reliability.md). Implementation checkpoint: [November 7 update](updates/2026-11-07-stabilization-correlation-implementation.md).

## Execution queue

The latest user-executed offline validation is the .NET 10 solution build plus **17/17 harnesses PASS** at exact source `875b4feb71104fbc609bd07dc3120405218d325f`. This supersedes the earlier 16-harness/337-group result at `fb94373` for current source acceptance. The two later branch commits changed only `RANDOM_THOUGHTS_AND_REMINDERS.md`. New source changes still require their own build and focused regression evidence under D-045.

Runtime acceptance remains open for:

- Restart of the updated configured instance, recorded Source revision, valid compiled PAIRS market, and a successful raid after the bootstrap corrections.
- Direct global SOM startup API behavior, explicit PTM flag ownership, and conclusive/fresh configuration delivery before release acknowledgement.
- Last-SMS removal that stays removed, including delivery failure followed by retry.
- Real PT acknowledgement and failed delivery; TestMode cannot establish either.
- Long-running raids exceeding the decision-age limit.
- Configured correlation and history requirements on retained real data.
- Binance Spot and Binance US migration/runtime behavior.
- Non-USDT Fiat conversion with synchronized quote/USDT history.
- Invalid TrendMinutes and missing MarketTrend reference rejection at actual startup/reload.
- Monitor trigger save/reload and old Market Analyzer rendering/history continuity.
- Existing non-default confirmed settings retained during an indeterminate raid.
- Decision-history provenance, bounded storage, and safe error records.

Some runtime scenarios require the user's configured exchange/PT installation. Source review and neutral deterministic fixtures do not replace those environments.

## Phase progress

| Phase | Current status |
|---|---|
| Phase 0 — architecture and eligibility | Established; later lifecycle contracts are now explicit |
| Phase 1A — normalized market-data foundation | Earlier baseline validated; new request-window/freshness extension pending |
| Phase 1B — return and relative-strength metrics | Earlier USDT Futures baseline validated; new Concentration window pending |
| Phase 1C — trend-duration OHLCV metrics | Implemented and earlier harness/runtime evidence recorded; extended history diagnostics pending |
| Unified PriceTrend migration | Implemented; Futures USDT evidence accepted with the stated non-USDT/Spot/US/browser gaps |
| Phase 1D — BTC correlation | 21/21 deterministic checks passed at `86c2ea3`; configured runtime acceptance pending |
| Minimal decision history | 13/13 deterministic checks passed at `d331fbd`; configured runtime integration remains; full Phase 6 stays planned |
| Phase 2 / 2B — derivatives ingestion and aggregates | OI, funding and three long/short ratio metrics implemented. Latest build and 17/17 harnesses PASS at `875b4feb`; funding/ratio disk caches added. Next: service-level restart tests, configured two-startup acceptance, then taker flow and Phase 2B aggregates. |
| Phase 3 — higher-order market state measurements | Planned |
| Phase 4 — selection, Monitor, and engine integration | Continues for every metric family |
| Phase 5 — liquidity, depth, and execution measurements | Planned |
| Phase 6 — complete native historical analysis | Planned beyond the initial decision audit |
| Dedicated performance work | Deferred until **all approved new metrics** are complete, including derivatives and liquidity |

## Scope and ordering decisions

Personal strategy development, preset tuning, long/short strategy tracks, and trading profitability are independent of PTMagic 2.10. They are excluded from this implementation backlog and its acceptance criteria.

The performance deferral is explicit. Startup reconstruction, broader snapshot caching, incremental indicator/vector work, debug-log optimization, and performance benchmarking must not be promoted ahead of remaining metrics. Correctness and bounded storage remain part of normal implementation.

The old 2.9 performance results and November 5 cold-start timings are historical evidence, not a current steady-state CPU measurement of 2.10. The old first raid took 14m28s, including about 11m59s of legacy reconstruction; that observation explains future work without changing its agreed ordering.

## Immediate handoff and next development order

1. Implement D-051 in the PTMagic application: retain only public `GlobalLongShortAccountRatio`; remove both top-trader metric feeds and their API-key-only request path; remove the three user-configurable per-raid request-budget properties.
2. Replace the static per-raid ceilings with application-managed adaptive derivative acquisition using the shared Binance rate-limit state, endpoint weights, response headers and 429/418 cooldowns. Preserve internal pagination, per-symbol progress safeguards, fair scheduling, incremental coverage, persistence and UNAVAILABLE semantics. Do not introduce replacement user-configurable static limits.
3. Build and run the existing offline validation suite; add/adjust tests for single-source global ratio, adaptive scheduler behavior, shared rate-limit coordination, fairness, cooldowns, cache restoration and absence of top-trader/API-key paths.
4. Perform configured Unicode-market raid acceptance and configured two-startup derivative persistence acceptance. Record exact source/binary, actual requests, cache restores, metric availability/values and Monitor output.
5. Only after configured derivative persistence acceptance, continue with taker-flow metrics and then Phase 2B aggregates. Dedicated performance optimization remains after all approved metric families.

PTMagic application work is strictly separate from ProfitTrailer strategy-settings development. Do not modify strategy settings or their development artifacts as part of this roadmap.

Maintain D-047: PTMagic never sends global SOM OFF; the user manually releases PT global SOM. Dashboard PBL/Positions refresh remains a separate open task. Preserve the original jQuery `.load()` path and restrict any approved correction to scheduling in `Monitor/Pages/Index.cshtml`, after explaining the exact change and waiting for owner review.

Work directly on existing branches. **Ask before creating a new branch or duplicate candidate path.**

Earlier files that instructed a restart of Phase 1C, preservation of a separate legacy PriceTrend path, use of the removed selective-legacy harness, or optimization before correlation are historical and superseded.


## November 11 — Top-trader ratio/API-key removal validated

At exact PTMagic application source `1a1f1804237288433ed046b30fb7d9b780a32066`, both top-trader metrics and their entire API-key path were removed. The only supported ratio is the public `GlobalLongShortAccountRatio`. The user ran the .NET 10.0.403 solution build successfully in 18.2 seconds; all 17 offline harnesses and 377 checks passed, including 32 global-account ratio checks. Eight nonfatal nullable warnings remain in two existing test projects. See [dated removal validation](updates/2026-11-11-top-trader-ratio-removal-validation.md).

**Superseded by current D-051 status above:** budget removal was validated at `6606712`; adaptive acquisition was subsequently validated at `5a21a48` (18/18 harnesses, 386 checks). Configured runtime acceptance remains pending.
