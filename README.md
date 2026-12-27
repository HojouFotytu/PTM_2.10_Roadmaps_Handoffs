# PTMagic 3.0 — Market Analysis Expansion

[PTMagic 3.0.0](https://github.com/HojouFotytu/PTMagic/commit/b03c8e05bad06b23a72fb47c47da5b0e728cffbe) continues the work previously called 2.10. See the [3.0 changelog](CHANGELOG-3.0.md) for the current release notes. The repository name and dated handoffs retain the earlier version for existing links.

## PTMagic 2.10 handoff · 17 December 2026

Start with the [17 December 2026 development handoff](handoffs/2026-12-17-ptm210-development.md) for the latest implementation checkpoints, test evidence and next step. See [development status](STATUS.md) for the verified baseline. Earlier checkpoints below describe their respective dates.

## Previous application checkpoint — November 26, 2026 (PTMagic 2.10 Dev 16)

[Dev 16 handoff](handoffs/2026-11-26-ptm210-dev16-current.md). PTMagic source `phase1/market-data-foundation` at functional checkpoint `24db0b56bd7c33e32fcccfc25f6aaf40a1883bd5`; recent application and Monitor code is **committed, not yet build/lifecycle/runtime accepted at this head**. This is separate from older metric-development scope and the separate LONG/SHORT strategy settings maintained in the Settings workflow (now 0.10.3 Global Description metadata, DEFAULT 1.1.25; underlying operative strategy unchanged from 0.10.1).

**Recent changes absent from historical 2026-11-19/22 material:** optional reserved operational `FAILSAFE` Global, incomplete-data best-available classification without FAILSAFE, independent stalled-raid watchdog, provisional WARN + persisted acknowledgement state, SMS suppression, generic sample definition in BOTH distribution Analyzer copies only; historical MarketData/DecisionHistory 30-day unified retention, no 256 MiB quota, storage estimator; numeric day/week/month ZIP periods for PT Data and PTMagic Logs, full _data export unchanged; Control menu/labels, Global descriptions/info icon and text tooltip cleanup; log/progress diagnostics; newer contextual metric/held-defense source. **Validated earlier**: DecisionHistory 17/17, one full solution build, PTDataExport 28/28. **Not validated**: current FAILSAFE ConfigurationLifecycle, new full build, browser behavior, live PT stop/buy/exit protection. Consult handoff for exact limitations and follow-up.


## Current metric-development authority — November 19, 2026

The [November 19 reassessment handoff](handoffs/2026-11-19-ptm-210-metric-reassessment.md), [current technical roadmap](roadmaps/CURRENT.md) and [D-062](DECISIONS.md#d-062--trading-need-first-metric-design-and-43-metric-reassessment-november-19-2026) **supersede the earlier Phase 4/5 development sequence**, not prior source-specific results. New metrics follow seven ordered decisions: **trading need; analytical requirement; existing coverage; genuine missing measurement; measurement-driven data contract; Binance + operating feasibility; authorized implementation**. Neither a preselected metric count nor the diagnostic 96h historical retention decides what is worth developing.

The current application retains **43 registered metric names, 30 global-capable / 13 asset-only**, but several are exact transformations, threshold variants or outputs of the same price/taker-flow classification. No deletions or additions are approved. Source `4bbe299e` changed four Phase 3 global price/flow volume shares to **≥90% frozen-cohort observed coverage**; verified inactive markets contribute observed zero turnover, unavailable markets do not enter volume sums, and turnover bias remains possible. Other metrics with strict population-completeness requirements are unchanged. The later `561bbc32` G08-first TestMode fixture has not by itself established decisive live selection.

**Next step is analysis**, not building a family because of roadmap order: test existing combinations, historical regime persistence and possible path-quality information; investigate actionable spread/depth/slippage only after its decision relevance and Binance costs are established. Historical `24d70402` dual-instance TestMode evidence and older OHLCV **20/20 PASS** remain valid only at their recorded source; current OHLCV source contains **22** groups without a new confirmed 22/22 execution. Retain pinned-age and unavailable-data safeguards and independent Monitor/strategy workflows.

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



**November 14, 2026 — PT Data Export handoff:** PTMagic [`618b628`](https://github.com/HojouFotytu/PTMagic/commit/618b6285d18e3c655139ae675bce389b72034ee5) replaces historical record limits with **7 days / 1 month / 3 months / 6 months / all available**, requests sorted descending buys/sales across page-zero-based `perPage=25` batches, and writes schema-1.1 manifests while preserving historical `extraInfo -- CV:` values. Application HEAD [`bda2394`](https://github.com/HojouFotytu/PTMagic/commit/bda2394eccd0e0439a8578bf7c7b1c4287e15382) does not further change the PT Data source. The November 13 **schema-1.0** ZIP showed 23 buys, 25 sales, eight PAIRS and two DCA; it does **not** validate the new multi-page exporter. Current live date-cutoff, multi-page and security acceptance remain open. The manifest's `range_coverage_complete` means only no duplicates were detected; it does **not** prove lifetime completeness. See [current PT Data handoff](handoffs/2026-11-13-monitor-performance-export-design.md).

**Current handoff — November 14, 2026:** [PTMagic 2.10 Dev 8 → Dev 9](handoffs/2026-11-14-ptm-210-dev9.md) is the authoritative next-session entry point. **D-053 complete:** build + 36 focused checks + four 519-market configured TestMode raids PASS at `e31635a1`. **Taker Flow implemented:** 26 metrics (17 global-capable; nine asset-only), source `f7d802f` build + **33/33 focused checks PASS**; **configured 26-metric Taker Flow runtime and v2 cache migration still unverified**. The supplied November 13 log/archive ran the **older 24-metric `e31635a1`** and cannot validate Taker Flow. **Commit-based KST build ID** at `146f5733`: build 13.1s, DecisionHistory **14/14 PASS**, `Build unknown` corrected and **deployed raid display verified by owner**. **PT Data date-window pagination `618b6285`** and **Linux startup path fix `bda2394e`** are separate Monitor/platform workstreams; live PT history/ZIP and Linux deployment acceptance not established by the cited source commits. Application branch `phase1/market-data-foundation` (latest pre-doc source `bda2394e`); docs `main`. Historical dated entries below may say pending; they do not supersede this checkpoint.

**November 13, 2026 — Phase 2 Taker Flow focused verification PASS:** User-supplied execution at exact PTMagic source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) confirmed `dotnet build .\PTMagic.sln` **PASS (16.1s; Core, PTMagic, Monitor net10.0)** and all **33/33 focused offline groups PASS**: Phase1COhlcv **15/15**, NormalizedWarmStartCache **10/10**, Phase2AdaptiveAcquisition **8/8**, including the 26-metric registry (17 global-capable, nine asset-only). **Next:** configured Binance Futures TestMode raid using the updated 26-metric analyzer, verifying source taker-buy quote volume, both computed metrics, cache upgrade, and repeat-raid behavior. **Not yet established:** configured taker-flow runtime acceptance, actual PT delivery, or browser acceptance. Prior statements that the taker revision's build or focused tests are pending are superseded; earlier historical test reports remain source-specific. [Implementation record](updates/2026-11-12-phase2-taker-flow-implementation.md).

**Phase 2 Taker Flow implementation — November 12:** application source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) now contains **26 registered metrics** (17 globally evaluable, nine asset-only), including `TakerBuyRatio` and `TakerImbalance`. The existing kline reader retains index-10 taker-buy **quote** volume, an opt-in exact-period feature engine calculates both metrics, legacy OHLCV cache **v1** remains readable, and cache **v2** persists source-verified taker fields with targeted repair of old cache windows. The existing diagnostic TestMode analyzer was extended in place; Monitor labels/colors and focused tests were updated. **Published and source-inspected; .NET build, new focused test execution and configured taker-flow raid are PENDING.** The earlier D-053 PASS cannot be reattributed to this feature. [Implementation and verification handoff](updates/2026-11-12-phase2-taker-flow-implementation.md).

**Phase 2 Taker Flow — source assessment started November 12:** [Source/persistence review](updates/2026-11-12-phase2-taker-flow-source-review.md) confirms Binance kline index 10 is currently discarded by `BinanceKlineClient`; `MarketCandle` and version-1 normalized warm-start cache contain no taker-buy quote volume. Proposed new asset-only metrics `TakerBuyRatio=B/Q` and `TakerImbalance=2B/Q−1` will reuse the existing pinned 5m kline pipeline, sum exact complete TrendMinutes periods and keep missing data UNAVAILABLE. **Implementation is not yet published**; preserving existing OHLCV cache warm-start behavior while safely refreshing missing taker fields is the principal design requirement. D-053 is closed at configured TestMode level; Phase 2 Taker Flow is the active development track.

**2026-11-12 D-053 configured verification — PASS:** user-run `.NET 10` solution build **PASS (12.9s)** at application source `e31635a1e67347918ca1bbf94d0fb64809b1cea0`; **Phase2Funding 28/28** and **Phase2AdaptiveAcquisition 8/8** (**36/36 focused offline checks**). The user-supplied log and `_data` archive show **four completed TestMode raids**, 519 COIN markets, **519/519 funding history coverage**, **4,169/4,169 available trigger inputs** per decision, **zero completed-raid metric warnings**, successful bulk-only funding acquisition (6/1/1/1 pages; no failures) and fresh determinate decisions. Obsolete OI/ratio warnings preceded the corrected analyzer reload. **D-053 source, focused checks and configured TestMode acceptance are complete**; non-TestMode PT delivery, startup SOM enforcement and Monitor browser acceptance remain unverified. **Next development: Phase 2 taker-flow assessment and implementation; do not repeat retired OI/ratio validation.** [Full D-053 configured evidence](updates/2026-11-12-d053-configured-testmode-validation.md).

**D-053 implementation and removal-audit checkpoint — November 12, 2026:** PTMagic source [`892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d`](https://github.com/HojouFotytu/PTMagic/commit/892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d) contains the completed removal of `OpenInterestChange`, `OpenInterestValueChange` and `GlobalLongShortAccountRatio`, including their acquisition/services/active caches/registry/Monitor integrations. The source audit compared the **22-metric pre-introduction baseline** [`66629347`](https://github.com/HojouFotytu/PTMagic/commit/66629347f0dc9c7b68ea9f1c3f5bf536f3d7c427), **27-metric pre-removal** `d101b5a0` and current **24-metric** code: all 22 original metric identities and scopes survive; `FundingRate` and `FundingSum` also survive. A real shared Unicode symbol-validator dependency was temporarily broken by deleting OI, then repaired by [`02820822`](https://github.com/HojouFotytu/PTMagic/commit/02820822b9bb) and [`d7847c46`](https://github.com/HojouFotytu/PTMagic/commit/d7847c46190b). No further major/critical removal-related defect was established by source inspection; **current-revision local build, 15-harness test execution and configured runtime acceptance remain unverified**. The earlier 18-harness PASS at `d101b5a0` is strictly **pre-removal evidence**. [Full read-only audit](updates/2026-11-12-d053-removal-code-audit.md) (links relative to repository root). **This checkpoint supersedes all contradictory claims below that removal is pending, that retired OI/positioning is active, or that its tests/feature work remain required. Dated implementation evidence is retained as history.** No rollback and no strategy-settings work.


**Current documentation checkpoint: November 12, 2026. D-053 is the active metric scope; older dated text below is historical.**

PTMagic 3.0 expands deterministic market analysis and the configuration-management layer around ProfitTrailer. Its scope includes normalized market data, price and volume measurements, correlation, future derivatives and liquidity measurements, GlobalSetting/SMS integration, and native inspection and validation. It has no external AI layer.

| Item | Current authority |
|---|---|
| Application | [HojouFotytu/PTMagic](https://github.com/HojouFotytu/PTMagic) |
| Application branch | `phase1/market-data-foundation` |
| Last inspected application code HEAD before handoff documentation | `bda2394eccd0e0439a8578bf7c7b1c4287e15382` (branch moves with docs updates; recheck live HEAD before edits) |
| Last Taker Flow offline-verified source | `f7d802facfabb4611098d695d88a269d60daa278` (16.1s build; 33/33 focused PASS; configured taker runtime pending) |
| Framework / application version | .NET 10 / 3.0.0 |
| Current technical plan | [roadmaps/CURRENT.md](roadmaps/CURRENT.md) |
| Current implementation and acceptance status | [STATUS.md](STATUS.md) |
| Cumulative 3.0 changes for PRs and merges | [CHANGELOG-3.0.md](CHANGELOG-3.0.md) |
| Current decisions and supersession register | [DECISIONS.md](DECISIONS.md) |
| Current PTMagic-wide handoff | [17 December 2026 development handoff](handoffs/2026-12-17-ptm210-development.md) |
| November 10 checkpoint | [SOM safety, Phase 2 derivatives and persistence](handoffs/2026-11-10-som-enable-only.md) |
| Current Monitor handoff | [November 13 expandable asset metrics and value colors](handoffs/2026-11-13-monitor-inline-asset-metrics.md) |
| Concise user roadmap | [ROADMAP.md](ROADMAP.md) |

## D-053 scope — historical November 12 checkpoint (now complete)

The PTMagic 2.10 owner has withdrawn OI and long/short positioning rather than scaling the shared historical-data quota. The three currently implemented metrics `OpenInterestChange`, `OpenInterestValueChange`, and `GlobalLongShortAccountRatio` and their source-specific network/cache/registry/Monitor features are to be removed. The approved **post-removal 24-metric** catalogue retains **17 globally usable** metrics and **7 asset-only** metrics, including `FundingRate` and `FundingSum`. Remaining roadmap: taker-buy ratio/imbalance, funding and taker-flow market aggregates, transparent price/volume/flow analysis, liquidity/depth/stress, audit history and final performance work.

**Implementation not yet done.** Current app source is `d101b5a03e01f8f76acf8cc9a6bde7214ff34aa2`, user-local .NET 10.0.403 build PASS (14.8 seconds) and **18/18 offline harnesses PASS** with 80 ConfigurationLifecycle tests. Those tests verified the former 27-metric code, not the proposed removal. [D-053](DECISIONS.md#d-053--remove-binance-futures-open-interest-and-longshort-positioning-metrics-from-ptmagic-210) supersedes conflicting historical decisions; [current roadmap](roadmaps/CURRENT.md) is authoritative. Source cleanup and focused validation are next. Preserve strategy-settings separation.

## Present checkpoint

The latest user-executed application validation is source `875b4feb71104fbc609bd07dc3120405218d325f`: .NET SDK 10.0.403 solution build PASS in 17.4 seconds and **all 17 offline harnesses PASS**. Eight nonfatal nullable warnings were reported in two existing test projects. The current branch head is `66f88f73f46d5c7863ff27e55c00b98d6917cf83`; its two commits after the tested source only modify `RANDOM_THOUGHTS_AND_REMINDERS.md`, not application/runtime code.

**Phase 2:** Open Interest, settled funding and the three separate global-account, top-trader-account and top-trader-position long/short ratio metrics are implemented. Funding and ratio disk caches are integrated. The latest run passed 18 funding groups, 18 raw OI groups, 17 incremental OI groups and 29 ratio groups.

**Immediate next task:** add service-level restart tests proving newly constructed funding and ratio services restore persisted coverage and avoid duplicate provider requests. Then perform configured two-startup acceptance to verify request reduction and unchanged metrics. Live Binance/API-key and Monitor browser acceptance remain pending. Taker flow follows after persistence acceptance.

**Open Monitor item:** Possible Buys and Positions are not refreshing reliably. Preserve the original jQuery `.load()` request and limit any correction to scheduling in `Monitor/Pages/Index.cshtml`. Do not change PBL/Positions data retrieval, DashboardTop rendering, DashboardBottom, ticker refresh, tooltips or autocoloring. The zero-limit PBL experiment remains withdrawn.

## November 9 normalized OHLCV warm-start addition

PTMagic now has a disk-backed normalized five-minute candle cache under `_data/NormalizedOhlcvCache`. It restores validated closed bars before fetching missing history and is isolated by exchange/symbol. The expected benefit is avoiding a full normalized OHLCV redownload after a short restart. This targeted optimization was authorized under [D-040](DECISIONS.md#d-040--targeted-persistent-ohlcv-warm-start-now).

**Native verification passed:** eight new cache test groups passed at `925db7c`, alongside 16 analytics-reliability and 13 Phase 1C OHLCV checks (37/37); .NET SDK 10.0.403 solution build passed in 18.3 seconds. The 272 previously passing checks remain evidence for their earlier source revisions, not for `925db7c`. Legacy tick rebuilding is separate. [Current handoff](handoffs/2026-11-07-stabilization-correlation-validation.md).

## TestMode console visibility

The November 9 NLog presentation update colors all `TestMode`-identified console messages purple/magenta, matching the startup warning. Three application/Monitor/default logging configuration files are updated; severity and file-log content are unchanged. The user-local .NET 10 build passed in **15.1 seconds** and all **three NLog XML/rule checks passed** on November 9. **Visible Windows console color rendering remains unverified**. The test output did not print an exact `git rev-parse HEAD`. A deployed existing `nlog.config` must be updated for the change to appear.

## Scope boundary

This repository governs the PTMagic 3.0 application and its public capabilities. Personal trading strategies, strategy presets, long/short strategy roadmaps, and their trading results are independent projects. They are neither deliverables nor release gates for PTMagic 2.10.

The completed 2.9 modernization is historical context. Its performance results must not be presented as measurements of the expanded 3.0 pipeline.

## Read order and precedence

1. Read this README, [STATUS](STATUS.md), and the single current handoff.
2. Use [DECISIONS](DECISIONS.md) for accepted behavior and explicit supersession.
3. Use [the current technical roadmap](roadmaps/CURRENT.md) for the complete current and future scope.
4. Inspect the actual application branch before editing. Source determines what exists; execution evidence determines what has been verified. Neither silently changes the accepted contract.
5. Use earlier dated files for provenance. They are historical snapshots, even where their text originally called them “current.”

Current user instructions take precedence over earlier project decisions. Record such changes explicitly rather than leaving incompatible active instructions.

## Validation ownership

D-021 and D-022 remain active; D-038 blanket publication is superseded by D-058's scoped-write authority:

- The assistant implements source changes, reviews code, authors regression cases, and fixes reported failures.
- The user runs local .NET builds, regression harnesses, and configured PTMagic/ProfitTrailer runtime checks.
- Explain exact intended files and behavioral changes before any repository write, obtain user authorization, use existing branches and leave independent LONG/SHORT trading settings and analyzer work unchanged.
- A source commit, a written test, or a source review is not a passing execution result.
- GitHub is used for source control and documentation. Automatic GitHub Actions or remote build/test execution requires an explicit user request. The earlier automatic regression workflow was removed; do not restore it by following a historical handoff.
- Every source-change handoff supplies a complete, fail-fast PowerShell sequence with the exact current project paths and specific runtime checks.

The current commands and acceptance matrix are in the [active November 10 handoff](handoffs/2026-11-10-som-enable-only.md). Run them from the **PTMagic application repository**, not this documentation repository.

## Sequencing

Implement D-053 source removal of OI and long/short positioning first, then continue with validated funding and taker flow. The specifically deferred Phase 1 configured integration checks and live PT/Monitor acceptance remain open. The dedicated performance program is **deferred until all approved new metrics have been completed**, including derivatives and liquidity. This supersedes earlier recommendations to perform startup, snapshot-cache, logging, or incremental-calculation optimization before correlation.

Correctness work, bounded retention, and dependency validation continue as part of feature delivery. Do not use that exception to reintroduce a separate performance project ahead of the agreed gate.

## Release-change record for PRs and merges

[CHANGELOG-3.0.md](CHANGELOG-3.0.md) records the 3.0 changes that remain in effect, from the November 2 foundation through the current implementation. It is mirrored in the application repository so the file travels with code merges. Update both copies in the same development handoff, consolidate or remove superseded entries, and reference the relevant sections in PR, merge and release descriptions. Keep future work in the roadmap and preserve exact execution provenance. [D-039](DECISIONS.md#d-039--cumulative-effective-change-record-for-prs-and-merges) defines maintenance.

## Historical records

- [Historical roadmap index](roadmaps/README.md)
- [Development handoff index](handoffs/README.md)
- [Dated implementation and evidence updates](updates/README.md)
- [Pre-reconciliation document snapshots](history/README.md)
- [Phase 0 architecture audit](audits/phase-0-architecture-audit.txt)
- [Change log](CHANGELOG.md)

The November 7 reconciliation preserves the original dated roadmap, handoff, issue, and update files. Earlier mutable current documents were captured under `history/2026-11-07-pre-reconciliation/` before being replaced.


## Latest Phase 2 validation — November 11

The current tested PTMagic source is `1a1f1804237288433ed046b30fb7d9b780a32066`. Both top-trader ratio feeds and their API-key path have been removed. Only public `GlobalLongShortAccountRatio` remains. Solution build PASS (18.2s); 17/17 offline harnesses and 377 checks PASS. Adaptive per-raid acquisition redesign remains the next implementation task. [Validation details](updates/2026-11-11-top-trader-ratio-removal-validation.md).
