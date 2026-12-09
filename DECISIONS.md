# PTMagic 2.10 — Current Decision Register

## December 2026 — Owner-approved selectable OHLCV source (amends D-016)

`MarketAnalyzer.CandleIntervalMinutes` permits 3 or 5, defaulting to 5 when absent. Collect only the selected source; inactive disk caches are not updated and their in-memory series are released. Restoring an interval uses its own cache and missing-data backfill. Exchange MarketTrends must be positive integer multiples of the selected source to be evaluated. Invalid trends and their dependent conditions are unavailable, with explicit Monitor and log diagnostics; do not silently round durations or halt the analyzer. Preserve existing three-valued evaluation, FAILSAFE and best-available evidence policy. Reject unsupported source intervals themselves. Raid frequency and retention hours remain independent. Funding observations retain native timing. No active strategy changes.

**Evidence:** [application regression run #40](https://github.com/HojouFotytu/PTMagic/actions/runs/48231275493) at application `f5eff7daafd70b1006d6d2d6de52e8164c821793`: full solution build PASS, zero warnings/errors, 364/364 offline regression groups. 90 registered names include derived variants, not 90 independent measurements. Live deployment, exchange behavior and browser verification remain separate.



## D-063 — Optional operational FAILSAFE and best-available incomplete-data configuration (owner-approved November 26, 2026; engine source unverified)

**Binding policy:** A stale, inconclusive, partially missing or failed market analysis must no longer indefinitely defer delivery and leave an old Global represented as current. If Analyzer settings explicitly contain the reserved, case-insensitive `FAILSAFE` Global, activate it independently of normal trigger ordering, suppress all SMS overlays, issue configured native per-setting sell-only and keep ordinary native sell/stop behavior intact. Generic sample adds ONLY `DEFAULT_sell_only_mode_enabled=true` to PAIRS and comments; the owner can omit/remove the Global. If no FAILSAFE exists, select the best available ordinary Global from whichever current/retained market observations exist—even if permissive—rather than automatically impose a no-new-entry backstop due only to incomplete information. Unavailable cannot be numerically fabricated or described as fresh. This operational incomplete-data policy does not override a normal, sufficiently measured market condition whose configured regime itself blocks entries.

**Activation:** expired freshness deadline independent of raid completion; failed raid may request provisional delivery immediately; acknowledge complete payload to all configured PT targets before reporting the Global as confirmed; never promote failed/partial transfers. Record `(Incomplete Data)` and WARN on confirmed setting and configuration delivery until a fresh conclusive normal decision is successfully acknowledged. Persist quality separately from transport success; retain existing startup global SOM ownership and manual release (do not issue off). Resume normal Global+SMS only on acknowledged fresh recovery. Standard per-setting FAILSAFE does NOT by itself reset armed trails, tighten structural stops or guarantee favorable exits.

**Implementation / evidence:** PTMagic engine source checkpoint `24db0b56bd7c33e32fcccfc25f6aaf40a1883bd5`, branch `phase1/market-data-foundation`; two *generic* distribution Analyzer JSONC files, not LONG/SHORT variants. Current code chooses possible Globals using known-TRUE clause count plus original priority, a best-effort heuristic; watchdog without fresh data may rely on previously confirmed selection. Treat classification quality as unresolved pending focused validation, not a model of market strength. Current source not compiled/tested/deployed in reported evidence. [Exact current Dev 16 handoff](handoffs/2026-11-26-ptm210-dev16-current.md).

### D-063 related implemented-source changes (Nov 23–26)
HistoryRetentionDays unifies archival MarketData/DecisionHistory aging, removes 256 MiB size quota, leaves OHLCV active candle capacity separate; UI projects combined historical growth/free space. PT Data and PTMagic Logs support integer plus day/week/month/All ZIP periods; _data ZIP remains complete. Monitor Control menu has PTMagic Logs/Data above PT Data, short estimator labels, Global description (i) and no Global/SMS text tooltips. Raid-summary WARN on attempted failed delivery; subsequent provisional WARN on acknowledged incomplete data. Contextual metric/held-defense and logging/diagnostic changes must be tested with exact installed build. Operator earlier PASS checks DecisionHistory 17, PTDataExport 28 and full build do not certify the later code.


**CURRENT METRIC DEVELOPMENT RECORD — November 22, 2026:** [Price-path runtime acceptance](audits/2026-11-22-price-path-efficiency-runtime-acceptance.md) **CLOSED** on the 45-name catalogue. [Temporal metric-information audit](audits/2026-11-22-temporal-metric-information-audit.md) authorizes **assessment/design of a reusable comparable-value temporal operation** only; no application implementation or new registered metric names are implied. The **binding product objective is faithful market-regime characterization for any user's configured trends**, not ProfitTrailer profitability, entries/exits or price forecasting. Read D-062's trading-outcome wording below as dated historical context where it conflicts with this correction. Preserve its sound source-validity, no-quota/no-arbitrary-retention and explicit code-approval principles.

## Current analytics decision — November 19, 2026 (D-062)

**D-062 is the current metric-design policy:** [decision detail](#d-062--trading-need-first-metric-design-and-43-metric-reassessment-november-19-2026) and [November 19 authoritative handoff](handoffs/2026-11-19-ptm-210-metric-reassessment.md). It supersedes the older Phase 4/5 *development order* and the implication that 96h of diagnostic retention limits worthwhile metrics. **Trading need → analytical requirement → existing coverage → justified new measurement → required data/timeframes/history → Binance combined-bot feasibility → authorized implementation.** Existing source-specific decisions, runtime evidence, data-validity safeguards and D-053 retired OI/positioning scope remain unchanged.

**Latest current source:** 43 metric names (30 global-capable/13 asset-only), including overlapping algebraic transforms, threshold variants and binary sign conditions; none is approved for automatic removal. At application `4bbe299e`, four Phase 3 global flow-price volume shares use **≥90% observed frozen-cohort coverage**, with verified no-trade markets observed at zero volume, missing/invalid data excluded from actual turnover sums, and subset bias possible. This overrides **D-060's historical 100%-coverage implementation wording** for these four metrics only; unrelated strict-completeness metrics retain their current contracts. Source `561bbc32` includes an isolated G08-first TestMode fixture but not a validated decisive runtime G08 result. Historical 20/20 OHLCV PASS does not establish the 22/22 result required by the newer source.

**CURRENT PTM 2.10 DEVELOPMENT STATUS — NOVEMBER 17, 2026:** [Dev 10 → Dev 11 handoff](handoffs/2026-11-17-ptm-210-dev10-to-dev11.md) is the authoritative *analytics/application* continuation; older 35/26-metric and “Phase 3 planned” current-status statements below are retained as dated snapshots only. PTMagic application functional head `303b2e7` (subsequent docs-only `71bfc01`) registers **43 metrics (30 globally capable, 13 asset-only)**, with eight Phase 3 confirmations/divergences. A single direction-neutral 10-trend / 9 GS / 12 SMS test analyzer serves both isolated LONG and SHORT. Two deployed `24d70402` TestMode logs show 7 completed raids/bot, 6 conclusive post-cold/bot, **719/719 H1 Phase 3 global coverage**, new SMS12 active on **682–692** symbols, no PT writes or PTMagic ERROR/CRITICAL; first uncached raid **5m21s** deferred by unchanged 300s pinned freshness, steady raids **19–25s**. G08 fresh decisive global selection **pending** because earlier GS groups matched first. User-executed tests: **20/20 OHLCV** (before new 21st diagnostic group), **9/9 adaptive** (43-metric catalogue), **84/84 ConfigurationLifecycle twice** after final SMS single-line/no-extra-dots correction. **21/21 new OHLCV** and post-change deployed M15/M30 reason/log-output checks remain pending. Phase 4 integration / Phase 5 liquidity next, optional separate cold-start optimization. No strategy settings changes.


## Current Monitor 8 checkpoint — November 17, 2026 (KST)

**Monitor-specific current authority:** [Monitor 8 handoff](handoffs/2026-11-17-monitor-8.md). Earlier November 13–15 pagination failures and November 17 pre-live-monitor statements remain dated history, **not the current acceptance status**. PT Data `pt-history-v3` schema 1.3 **live All-available pagination PASS on both configured bots**: GeorgeLong (33 buys / four pages; 22 sales / three pages, reproducible across two actual ZIPs) and GeorgeShort (41 buys / five pages; 54 sales / six pages). Each archive passes ZIP CRC, has available buy/sell datasets, `complete_for_selected_sources`, `end_of_available_history`, no detected history duplicates or pagination failures. **Live bounded 7d/1m/3m/6m cutoff remains pending** (26/26 simulated export tests and Monitor build PASS); lifetime completeness and atomic source snapshots are not implied. `/api/v2/data/misc` Account Information remains deferred.

**Logs:** A real downloaded `PTMagic-Logs-2026-11-17T04-07-52Z.zip` passed CRC and contained five complete archived files from both `PTMagic/_logs` and `Monitor/_logs`, including historical Monitor dates (Nov 14–17) and a 507,706,695-byte uncompressed PTMagic daily log. Archive/file-content integrity PASS; an inventory of every file present on the server at export time is unavailable, so exhaustive directory completeness is not proved. Download is independent of the bounded live SSE viewer, and its ZIP is not an atomic snapshot. [`24d70402`](https://github.com/HojouFotytu/PTMagic/commit/24d704026ac017082eab663daad6639d818c9021) changes the upper **Previous raid summary** panel to refresh upon the completed summary marker instead of the *next raid start*: four focused simulations PASS, user-built solution **PASS 16.5s**, live rollover browser verification pending. [`829dea92`](https://github.com/HojouFotytu/PTMagic/commit/829dea92d5817fc5d8a5b36bbdddb1ffe2cfeff8) adds the configured Analyzer instance to future filenames (`PTMagic-Logs-GeorgeLong-<UTC>.zip`), using PT Data's 64-character safe naming; six filename cases PASS, renamed live download/build pending.

**Log-noise reduction without sacrificing analytics DEBUG:** [`f1d892cd`](https://github.com/HojouFotytu/PTMagic/commit/f1d892cd12c00f17b66a5530a317e453cc88e6ca) first-seen metadata progress, [`165a2d13`](https://github.com/HojouFotytu/PTMagic/commit/165a2d13821218fc282528fb19148f42bf9a1e20)/[`b439c00e`](https://github.com/HojouFotytu/PTMagic/commit/b439c00ed974dbf0fbf9f603ff038cfd676b4bfd) Futures normalized-5m progress, and [`8706aa87`](https://github.com/HojouFotytu/PTMagic/commit/8706aa879d761cffa713f9c3c026569a46b74d49)/[`e6df08a7`](https://github.com/HojouFotytu/PTMagic/commit/e6df08a745050328477b5256a30a58d0f5c3a823) SMS compilation replace per-symbol/per-SMS chatter with a single summary and console-only dots. Separate later [`fd4aa2e`](https://github.com/HojouFotytu/PTMagic/commit/fd4aa2ecfae53141013ccc517e7371aae6b323a2) collapses SMS **trigger evaluation** into one console line (one dot per 25 markets) and one DEBUG record; removes per-market/SMS DEBUG and ten-market INFO output. Preserve normalized MarketTrends history-requirement and metric DEBUG, RAID TIMING, warnings and decisions. **File DEBUG threshold has NOT been raised.** User .NET solution build **PASS 16.1s** at `b439c00e` and **PASS 16.5s** at `24d70402`; builds/runtimes for later commits remain unverified. Any claimed ~99% reduction from raising log threshold is only an abandoned proposal, not an implemented or measured result.

**Current app source inspected:** `fd4aa2e` on existing `phase1/market-data-foundation`; **current separate analytics authority remains its own workstream** and is not revalidated by Monitor ZIP/GUI tests. No Analyzer/DEFAULT settings modifications. See the handoff for exact filenames, commit-by-commit evidence, validation boundaries and remaining acceptance.


**CURRENT ANALYTICS AUTHORITY — NOVEMBER 17, 2026:** [35-metric dual-instance configured TestMode acceptance](handoffs/2026-11-17-phase2b-testmode-runtime-handoff.md). **18 completed raids (9 LONG/9 SHORT), 16/16 post-cold raids conclusive TestMode evaluation, zero post-warmup metric warnings, no PTMagic ERROR/CRITICAL or PT writes.** Compiled source `ef1f738` first 8 raids/bot; later `82ccf4a` in final warm restarts. Initial *uncached* raids still deferred after ~5m24s, with 302.7s normalized 5m acquisition exceeding the **unchanged 300s** pin-age check. Later raids **19–27s**, no cyclic H48 ~182s refetch; ~829,007 warm-cache candles restored on restart. Legacy 1m rebuild explicitly skipped. **35 metrics = 26 global-capable + 9 asset-only**, 10 MarketTrends, 8 GlobalSettings ending in uppercase `DEFAULT`, 11 SMS. Phase 3 price/quote-volume/taker confirmation/divergence is next; optional first-ever cold-start improvement separate. Current-source focused `NormalizedWarmStartCache` and `ConfigurationLifecycle` test PASS, non-TestMode delivery and browser acceptance not established. **Separate current Monitor authority:** PT Data schema **1.3 one-based** implemented and CI tested, real PT multi-page acceptance pending; old schema-1.2 repeated-page blocker is HISTORICAL. Earlier “Phase 2B planned”, “26 metrics current”, or “taker runtime unverified” statements below are superseded for current work.

---

## November 17 — Effective Monitor decisions (supersede conflicting November 13–15 instructions)

1. **Published asset data is displayable regardless of why acquired.** Under existing Market Analyzer Absolute/Relative asset rows, retain collapsed expansion and MarketTrend column alignment, but include every nonempty published `AssetMetrics` metric key (including PriceTrend and values calculated solely as global prerequisites). No `DisplayOnMarketAnalyzerList`, configured-trading-metric, registered asset scope, or `AssetSymbols` membership exclusion. This reverses the restrictive parts of D-055 below; no additional data acquisition, calculations, or new per-market page. Unpublished acquired data remain unavailable for display. Source `e7a74ea`/`99cbf01`/`ef8f2cb`.
2. **First-raid Monitor UX:** Start HTTP server before `LastRuntimeSummary.json` exists. Only raid-data-dependent pages/fragments show “Data Unavailable until PTMagic completes its first raid” with an existing Logs link, checking at 60-second intervals. Independent Login, Logs, PT Data, settings remain usable. Do not restore the superseded application-wide startup wait.
3. **Logs and ZIP:** When there is no previous completed raid, show current PTMagic startup messages/first raid immediately, continuing live via authenticated SSE. With a prior raid, retain only its summary plus the current live raid. The separate authenticated Logs ZIP includes **all files on disk from PTMagic and Monitor `_logs`**, not viewer-trimmed output, without a date cap; maintain limited read-only filesystem scope, reparse-point exclusion and temporary-file cleanup. Live content/auth acceptance pending.
4. **Build tooltip:** Hovering over full visible version shows `BuildIdentity.CommitBuildNumber` from Core assembly's stamped HEAD timestamp KST, not parsed `PTMagic.dll` `ProductVersion`; blank metadata displays “Build unavailable.” Keep compiled Core and PTMagic deployment consistent.
5. **PT Data active source:** `pt-history-v3` schema 1.3, one-based pages `1,2,...`, size 10 with true overflow reduction `10→5→1`; bounded date ranges stop at cutoff, `all` traverses available history. Old schema-1.2 page repetition is historical. 26 simulated tests + Monitor build PASS; real schema-1.3 multi-page acceptance pending. Do not implement deferred `/api/v2/data/misc` solely from these changes.

**Provenance:** Application source `aec54eb`, [full current contract and CI evidence](CHANGELOG-2.10.md#november-17-2026--monitor-current-behavior-and-acceptance-boundary). GitHub modifications require advance explanation, and no new branches. Separate PTMagic application code from independently developed LONG/SHORT strategies.


## November 15 — Monitor 5 scope and pre-commit tests

[Monitor 5 handoff](handoffs/2026-11-15-monitor-5.md). **Fix the existing PT Data buy/sell-history regression first**, by reproducing realistic pagination/validation cases offline, exposing safe specific failure reasons and verifying actual PT pages after a correction. The original exporter worked for a single PT page; the later `618b628` date-window rewrite is a behavioral boundary, **not proven failure cause**. A three-day bot history makes `7d` vs `all` an unsuitable isolation test. **Defer** Account Information `GET /api/v2/data/misc` with the seven specifically requested balance/TCV breakdown fields until history works.

**Testing rule:** slightly more upfront **simulated** checks, with complexity-sensitive API/pagination fixtures and regression cases, prior to commits. Minor UI changes need focused checks only; distinguish simulated, compile, runtime and browser PASS. Preserve the source-published SSE Logs viewer, previous-raid-summary and Monitor WARN/ERROR retention, and green TPS `fa-shield` only on explicit PT armed state.



## November 14 — Decision: date-based PT trade history

The previous first-page record-count export is superseded; use descending `BOUGHTDATE` / `SOLDDATE` pagination with the API's nested `data` response, no automatic AI uploads, no PT writes and no changes to strategies, Analyzer, dashboard or repository structure. Current Positions are snapshots and Funding Updates remain optional/off by default. 

**November 14, 2026 — PT Data Export handoff:** PTMagic [`618b628`](https://github.com/HojouFotytu/PTMagic/commit/618b6285d18e3c655139ae675bce389b72034ee5) replaces historical record limits with **7 days / 1 month / 3 months / 6 months / all available**, requests sorted descending buys/sales across page-zero-based `perPage=25` batches, and writes schema-1.1 manifests while preserving historical `extraInfo -- CV:` values. Application HEAD [`bda2394`](https://github.com/HojouFotytu/PTMagic/commit/bda2394eccd0e0439a8578bf7c7b1c4287e15382) does not further change the PT Data source. The November 13 **schema-1.0** ZIP showed 23 buys, 25 sales, eight PAIRS and two DCA; it does **not** validate the new multi-page exporter. Current live date-cutoff, multi-page and security acceptance remain open. The manifest's `range_coverage_complete` means only no duplicates were detected; it does **not** prove lifetime completeness. See [current PT Data handoff](handoffs/2026-11-13-monitor-performance-export-design.md).

**Current handoff — November 14, 2026:** [PTMagic 2.10 Dev 8 → Dev 9](handoffs/2026-11-14-ptm-210-dev9.md) is the authoritative next-session entry point. **D-053 complete:** build + 36 focused checks + four 519-market configured TestMode raids PASS at `e31635a1`. **Taker Flow implemented:** 26 metrics (17 global-capable; nine asset-only), source `f7d802f` build + **33/33 focused checks PASS**; **configured 26-metric Taker Flow runtime and v2 cache migration still unverified**. The supplied November 13 log/archive ran the **older 24-metric `e31635a1`** and cannot validate Taker Flow. **Commit-based KST build ID** at `146f5733`: build 13.1s, DecisionHistory **14/14 PASS**, `Build unknown` corrected and **deployed raid display verified by owner**. **PT Data date-window pagination `618b6285`** and **Linux startup path fix `bda2394e`** are separate Monitor/platform workstreams; live PT history/ZIP and Linux deployment acceptance not established by the cited source commits. Application branch `phase1/market-data-foundation` (latest pre-doc source `bda2394e`); docs `main`. Historical dated entries below may say pending; they do not supersede this checkpoint.

**November 13, 2026 — Phase 2 Taker Flow focused verification PASS:** User-supplied execution at exact PTMagic source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) confirmed `dotnet build .\PTMagic.sln` **PASS (16.1s; Core, PTMagic, Monitor net10.0)** and all **33/33 focused offline groups PASS**: Phase1COhlcv **15/15**, NormalizedWarmStartCache **10/10**, Phase2AdaptiveAcquisition **8/8**, including the 26-metric registry (17 global-capable, nine asset-only). **Next:** configured Binance Futures TestMode raid using the updated 26-metric analyzer, verifying source taker-buy quote volume, both computed metrics, cache upgrade, and repeat-raid behavior. **Not yet established:** configured taker-flow runtime acceptance, actual PT delivery, or browser acceptance. Prior statements that the taker revision's build or focused tests are pending are superseded; earlier historical test reports remain source-specific. [Implementation record](updates/2026-11-12-phase2-taker-flow-implementation.md).

**Phase 2 Taker Flow implementation — November 12:** application source [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278) now contains **26 registered metrics** (17 globally evaluable, nine asset-only), including `TakerBuyRatio` and `TakerImbalance`. The existing kline reader retains index-10 taker-buy **quote** volume, an opt-in exact-period feature engine calculates both metrics, legacy OHLCV cache **v1** remains readable, and cache **v2** persists source-verified taker fields with targeted repair of old cache windows. The existing diagnostic TestMode analyzer was extended in place; Monitor labels/colors and focused tests were updated. **Published and source-inspected; .NET build, new focused test execution and configured taker-flow raid are PENDING.** The earlier D-053 PASS cannot be reattributed to this feature. [Implementation and verification handoff](updates/2026-11-12-phase2-taker-flow-implementation.md).

**2026-11-12 D-053 configured verification — PASS:** user-run `.NET 10` solution build **PASS (12.9s)** at application source `e31635a1e67347918ca1bbf94d0fb64809b1cea0`; **Phase2Funding 28/28** and **Phase2AdaptiveAcquisition 8/8** (**36/36 focused offline checks**). The user-supplied log and `_data` archive show **four completed TestMode raids**, 519 COIN markets, **519/519 funding history coverage**, **4,169/4,169 available trigger inputs** per decision, **zero completed-raid metric warnings**, successful bulk-only funding acquisition (6/1/1/1 pages; no failures) and fresh determinate decisions. Obsolete OI/ratio warnings preceded the corrected analyzer reload. **D-053 source, focused checks and configured TestMode acceptance are complete**; non-TestMode PT delivery, startup SOM enforcement and Monitor browser acceptance remain unverified. **Next development: Phase 2 taker-flow assessment and implementation; do not repeat retired OI/ratio validation.** [Full D-053 configured evidence](updates/2026-11-12-d053-configured-testmode-validation.md).

**D-053 implementation and removal-audit checkpoint — November 12, 2026:** PTMagic source [`892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d`](https://github.com/HojouFotytu/PTMagic/commit/892a5f1f4729a3fccd3cb477ba6ad22fbbe0918d) contains the completed removal of `OpenInterestChange`, `OpenInterestValueChange` and `GlobalLongShortAccountRatio`, including their acquisition/services/active caches/registry/Monitor integrations. The source audit compared the **22-metric pre-introduction baseline** [`66629347`](https://github.com/HojouFotytu/PTMagic/commit/66629347f0dc9c7b68ea9f1c3f5bf536f3d7c427), **27-metric pre-removal** `d101b5a0` and current **24-metric** code: all 22 original metric identities and scopes survive; `FundingRate` and `FundingSum` also survive. A real shared Unicode symbol-validator dependency was temporarily broken by deleting OI, then repaired by [`02820822`](https://github.com/HojouFotytu/PTMagic/commit/02820822b9bb) and [`d7847c46`](https://github.com/HojouFotytu/PTMagic/commit/d7847c46190b). No further major/critical removal-related defect was established by source inspection; **current-revision local build, 15-harness test execution and configured runtime acceptance remain unverified**. The earlier 18-harness PASS at `d101b5a0` is strictly **pre-removal evidence**. [Full read-only audit](updates/2026-11-12-d053-removal-code-audit.md) (links relative to repository root). **This checkpoint supersedes all contradictory claims below that removal is pending, that retired OI/positioning is active, or that its tests/feature work remain required. Dated implementation evidence is retained as history.** No rollback and no strategy-settings work.


**Current scope (November 12, 2026): D-053 supersedes the open-interest and long/short positioning feature scope.** The approved future application contains **24 metrics (17 global-capable and 7 asset-only)** after source cleanup; `FundingRate`/`FundingSum`, kline-based taker flow, and funding/taker market-wide aggregates remain. The current D-053 code has removed all three withdrawn metrics; local post-removal execution has not been verified. Earlier OI/ratio entries below are retained for decision history, **not authorization for future development**.

**Reconciled:** November 11, 2026

**Current inspected application branch head:** `27da292158687bc0bf1aa3b990d06f53237b42d9`; last fully offline-accepted source `fb94373d8928b681e3ebe1f7209bd1439db42e72` (337/337; later Monitor changes/rollback not covered by that suite)

**Scope:** PTMagic 2.10 application development. Personal trading-strategy work is independent.

This register governs current intent. “Accepted” identifies a design or user decision, not successful execution. [STATUS.md](STATUS.md) records implementation and evidence separately. The previous register is preserved in [history](history/2026-11-07-pre-reconciliation/DECISIONS.md); dated implementation records remain unchanged.

## November 10 — SOM and Monitor validation accepted (latest evidence)

**Exact verified application source:** `fb94373d8928b681e3ebe1f7209bd1439db42e72`. The user ran the existing full validation script twice: .NET SDK 10.0.403 solution builds **PASS** in 15.6s and 10.3s; **all 16 offline harnesses and 337/337 test groups PASS in both runs**. This includes 71 ConfigurationLifecycle checks (SOM enable-only, startup manual-release notice, new metric snapshots), 28 Monitor settings roundtrip checks and 13 DecisionHistory checks. The first build reported eight nonfatal pre-existing nullable test-source warnings; the second reported no warnings, consistent with incremental compilation. No live exchange, PT API or browser acceptance is claimed.

The Market Metrics History Requirements **UI panel** is removed; its diagnostic calculations remain active. Global Settings Log captures all available **market-wide** metrics across configured trends at entry creation and highlights a metric in white when referenced by any selected-setting trigger (even if FALSE/UNAVAILABLE); other metrics are gray. Existing history must not be fabricated from later snapshots. The red startup `PT: SOM` notice lasts only the first two raids; PTMagic never automatically requests global SOM OFF and the user releases it manually. **Do not rerun this completed offline suite as a prerequisite for new Phase 2 work.** Current Phase 2 ratio scope and application-owned request scheduling are governed by D-051; configured runtime and Monitor browser verification remain separately open.

**Evidence:** [November 10 — 337-group offline validation](updates/2026-11-10-som-monitor-offline-validation.md).

## NEXT CHAT — verify SOM safety changes

Application source `891f709010c867259a6cde3df8e9c82781091b7f` (existing `phase1/market-data-foundation` branch) contains enable-only startup SOM, manual ProfitTrailer release, legacy release-checkpoint migration, and the red `PT: SOM` ticker plus raid-summary warnings on startup raids 1–2. **The source has NOT yet passed its new local .NET build or regression suite.** Last verified source `49f2aab66592b6e2922097ca5242b5a614090602` passed **332/332** before these changes.

**Historical next action (superseded; D-053 removal implemented):** remove `OpenInterestChange`, `OpenInterestValueChange`, and `GlobalLongShortAccountRatio` and their source-only OI/positioning acquisition, cache, registry, configuration and Monitor paths from PTMagic. Preserve funding, existing 17 global metrics, valid asset metrics, normalized OHLCV, startup SOM, and the existing eligibility filter. Update applicable existing tests/diagnostics. Then resume funding/taker-flow work and funding/taker Phase 2B aggregates. Source removal is **complete** at `892a5f1f`; post-removal runtime acceptance remains unverified; no strategy-settings development is in scope.

[Complete active new-chat handoff](handoffs/2026-11-10-som-enable-only.md). Only specified unfinished Phase 1 *configured integration* tests were deferred; normal source builds and regressions remain mandatory.

## Existing decisions and their present disposition

| ID | Current disposition |
|---|---|
| D-001 | **Active.** The market-analysis expansion belongs to PTMagic 2.10. The completed 2.9 modernization is separate historical work. |
| D-002 | **Superseded by D-023.** The original parallel legacy/normalized PriceTrend architecture was replaced. Remaining legacy snapshot/reconstruction code is an operational dependency to audit later, not authority to restore a legacy calculator. |
| D-003 | **Active, clarified by D-024.** Metrics use explicitly selected per-trend populations and record eligible versus valid samples. Global and asset populations can differ by the documented MaxMarkets contract. |
| D-004 | **Superseded by D-023.** Omitted trigger Metric now resolves normalized PriceTrend. |
| D-005 | **Active.** Missing, invalid, nonfinite, stale, or insufficient measurements are unavailable. Numeric zero is a valid value, never a missing-data substitute. |
| D-006 | **Active, window amended by D-031.** Concentration means Top10 return advantage in percentage points. Volume distribution has separate names. |
| D-007 | **Active.** Phase 4 is metric-trigger integration; Phase 5 is liquidity/depth/stress. |
| D-008 | **Historical prerequisite fulfilled.** Phase 1A readiness was contained and later a specific boundary defect was repaired. The performance follow-ups now follow D-032. |
| D-009 | **Active.** Preserve dated historical roadmaps, handoffs, and evidence. Snapshot materially replaced current documents and keep one current authority. |
| D-010 | **Active.** General cross-sectional readiness requires a nonempty eligible population and at least ceil(0.90 × eligible count) valid markets. Missing markets stay in the denominator. |
| D-011 | **Active, window amended by D-031.** Return Concentration requires the complete eligible ranking population, with valid returns and complete volume inputs. Volume-share families retain their documented 100% requirements. |
| D-012 | **Historical containment policy, refined by D-029.** Scheduled refresh recovery remains valid; pinning now prevents requesting a newer analytical endpoint during a long raid. Do not treat the original boundary diagnosis as still wholly unknown. |
| D-013 | **Active for continuous operation; startup extended by D-025.** When selection is indeterminate and no conclusively matching independent setting exists, retain the confirmed state rather than interpret unavailable as evidence for DEFAULT. |
| D-014 | **Active for ordinary warm operation; startup amended by D-025.** A transient incomplete warm raid does not itself mandate a new SOM transition. Same-setting reapplication is permitted when needed. Logs distinguish selection, application, reapplication, acknowledgement, and simulation. |
| D-015 | **Historical acceptance retained.** Phase 1A was closed as DONE—CONTAINED. The later Futures boundary-fix acceptance strengthens that record without rewriting it. |
| D-016 | **Active as amended December 2026.** Analytical duration comes from MarketTrend.TrendMinutes, with explicit endpoint contracts per metric. Selected OHLCV source resolution is 3m or 5m (default 5m); lookback N counts trend-sized periods. Incompatible trends are unavailable, not rounded or fatal. |
| D-017 | **Active, caller validation strengthened by D-028.** GlobalSetting, SMS activation, and SMS OffTrigger logic use true/false/unavailable. A conclusively true expression can match despite an unused unavailable branch. |
| D-018 | **Active.** Display all distinct grouped metric warnings in the raid summary. Group duplicates; do not reintroduce the superseded five-group truncation. |
| D-019 | **Active.** Phase 1C uses complete UTC trend-sized periods. Defaults: ATRPeriod=14, VolumeExpansionLookback=20, ATRPBreadthThreshold=0.5%, VolumeExpansionBreadthThreshold=1.0x, StrongVolumeExpansionThreshold=1.5x, TopNVolumeCount=10. Medians/breadth use 90% coverage; volume HHI/shares require their complete eligible volume population. |
| D-020 | **Superseded by D-023/D-024.** The selective legacy PriceTrend optimization was an intermediate architecture. Its removed test project and CMC/legacy behavior are not current requirements. |
| D-021 | **Active.** Assistant owns source review, implementation, regression authorship, and fixes. User owns local .NET builds, harness execution, and configured runtime checks. Automatic GitHub Actions/remote execution is opt-in. |
| D-022 | **Active.** Every verification handoff supplies complete fail-fast PowerShell, git pull, exact source SHA, dotnet build, exact current harness paths, and runtime acceptance instructions. |

## D-023 — Unified normalized PriceTrend and supported exchange scope

**Decision origin:** November 4, 2026 user instruction; consolidated November 7.

All supported Exchange MarketTrends use the normalized engine. Supported application exchanges are Binance Futures, Binance Spot, and Binance US. CoinMarketCap and the obsolete Bittrex/Poloniex paths are removed.

- Omitted or blank MarketTrend.Metrics enables normalized PriceTrend.
- A nonempty Metrics value explicitly selects published metrics.
- An omitted Trigger.Metric or OffTrigger.Metric requires normalized PriceTrend through the dependency mechanism.
- An explicitly named metric must be enabled on its referenced trend.
- A calculation may use internal dependencies without publishing them as selected outputs.
- Exchange TrendMinutes must be positive and exactly representable by the five-minute source.
- Runtime support in source does not establish identical acceptance on all exchanges or quote currencies.

[Original migration record](updates/2026-11-04-cmc-legacy-pricetrend-cleanup.md).

## D-024 — PriceTrend compatibility semantics

**Decision origin:** November 5, 2026; consolidated November 7.

- Global arithmetic PriceTrend uses the configured global population, including MaxMarkets.
- SMS Relative PriceTrend uses a separately computed uncapped asset-population reference.
- TrendThreshold filters the arithmetic PriceTrend means only. It does not suppress per-asset observations or remove markets from breadth, median, dispersion, MeanMedianSpread, volume, or concentration calculations.
- RelativeStrengthMarket retains its own documented market-median comparison; it is not the SMS Relative reference.
- Fiat PriceTrend combines synchronized asset/quote and quote/USDT return factors on the same exchange. USD/USDT use the existing identity convention. Missing conversion inputs remain unavailable.
- USDT identity-case tests do not establish non-USDT conversion acceptance.

[Compatibility restoration](updates/2026-11-05-pricetrend-compatibility-restoration.md) · [Recorded Futures validation](updates/2026-11-05-price-compatibility-nine-raid-testmode.md).

## D-025 — Startup SOM goal and release condition

**SUPERSEDED where this section describes automatic release.** D-047 now forbids global SOM OFF requests; this older text is historical only.

**User instruction:** November 7, 2026, assessment item 2D.

Application.StartupSellOnlyMode defaults to true. The startup goal is to establish sell-only protection before lengthy exchange bootstrap and retain it until a fresh raid reaches a conclusive decision under D-017 and PT acknowledges the resulting normal configuration.

The user subsequently rejected the initial unpublished implementation that submitted a full preset with pair SOM properties forced to true. [D-037](#d-037--direct-global-som-api-supersedes-the-startup-preset-overlay) replaces that mechanism with the direct global SOM API. No startup shadow preset or startup PAIRS/DCA/INDICATORS submission is part of the current design.

- Initial guard failure is not reported as successful protection. The raid stops before slow bootstrap and retries at the next interval.
- An indeterminate, stale, or failed raid cannot authorize releasing the guard.
- A failed normal-configuration delivery leaves pending work explicit; it does not authorize global SOM disablement.
- Normal configuration acknowledgement is a prerequisite for release, not evidence that the separate release API call succeeded.
- TestMode records simulation and sends no state-changing guard or configuration requests.
- StartupSellOnlyMode=false prevents acquiring a new API guard. Previously recorded pending PTM-owned guard work is still reconciled. Indeterminate or stale startup still cannot force DEFAULT as a fabricated prior state; retain a known confirmed state or defer publication while prior state is unknown.
- The guard uses PT's global SOM control. As clarified by the user, it stops new buys and DCA buys while allowing sells. It does not rewrite pair SOM properties, DCA, indicators, or sell settings.

This amends the startup portion of D-013/D-014. It does not add automatic SOM transitions to every incomplete warm raid.

## D-026 — Desired, pending, and confirmed delivery state

**User instruction:** November 7, assessment item 2B.

Configuration selection is distinct from confirmed application. PT delivery returns an explicit result. Failed or incomplete transfer remains pending and is retried even when the selected configuration has not changed.

Recompile from the current setting definition and preset contents even when the setting name is unchanged. A partial multi-target failure requires replay to every target; returning to an earlier confirmed payload does not clear that pending uncertainty.

Only acknowledged non-TestMode application advances the confirmed configuration checkpoint, stored in `_data/ConfigurationDeliveryState.json`. The checkpoint records configuration identity and payload hash, not raw properties, credentials, or license values. TestMode does not overwrite this checkpoint.

Logs and summaries must not claim that PT was updated solely because a configuration was compiled or a call returned after swallowing an error. Do not clear pending delivery state during ordinary raid cleanup.

## D-027 — SMS removal is a configuration transition

**User instruction:** November 7, assessment item 2A.

A transition from an applied nonempty SMS set to an empty set must generate the clean global configuration and require delivery, even if the GlobalSetting remains unchanged. Comparing only already-clean in-memory property lists cannot establish whether PT still has previous SMS overrides.

The remembered SMS set must follow the correct lifecycle, including empty transitions and failed delivery. Repeating an acknowledged unchanged configuration should not cause unnecessary retransmission.

## D-028 — Trigger identity, references, and editor preservation

**User instruction:** November 7, assessment items 2C/2E.

- Distinct triggers on the same MarketTrend retain separate identities, Metric, Tag, thresholds, relations, and other fields through Monitor load/save.
- A no-edit save must preserve configuration meaning, including full numeric precision.
- Global, SMS activation, and SMS OffTrigger references are validated consistently; missing or ambiguous reference identity must not silently become false or disappear from an AND expression.
- Custom expressions require the declared, unambiguous tags they use. AND/OR connections retain their supported untagged form.
- Runtime data availability still uses D-017. Intentional unavailable-metric diagnostics must remain distinguishable from structurally invalid references.
- No validation change may turn NOT unavailable into true or discard an unavailable condition from AND.

The current structural validator rejects missing MarketTrend references; blank or duplicate case-insensitive trend/setting names; duplicate nonblank tags; undeclared tags or malformed custom Boolean expressions; unsupported OffTriggerConnection values outside AND/OR; and invalid active metric parameter ranges. Unknown, disabled, or wrong-scope metric references remain accepted diagnostic configurations whose values are unavailable with warnings. This preserves the deliberate diagnostic fixtures used in prior validation.

The Monitor applies edits to detached ordered rows by original row index and verifies a SHA256 revision token before saving. New rows receive unique identities. Interleaved metric, age, volume, and time rows, omitted fields, inactive fields, native property values, and invariant numeric precision must survive the round trip.

The Monitor is part of the supported configuration lifecycle, not merely a viewer.

Unavailable SMS activation or OffTrigger expressions keep initial selection indeterminate; an already active ordinary SMS is retained when its activation becomes unavailable. Missing/sentinel/future age or activation-time observations and nonfinite/negative volume are unavailable rather than fabricated false or zero values. Conclusive three-valued expressions retain the normal AND/OR masking rules.

## D-029 — Pinned acquisition and bounded decision age

**User instruction:** November 7, assessment item 3.

Use one pinned UTC analysis boundary for normalized acquisition and evaluation. Per-symbol network requests must preserve the complete historical window required at that boundary, including tight retention when the fetch spans a new candle close.

Application.MaxAnalysisAgeSeconds defaults to 300 and accepts 1–86400 seconds. Decision freshness compares actual decision time with the pinned raid time. A missing, future, or expired pin prevents new normal configuration decisions from being published and keeps the startup guard where applicable.

Every normal configuration requires a completed raid analysis and a fresh runtime pin, including configurations whose conditions use only volume, age, or time. Omitting analytical trends does not bypass freshness or startup-release requirements.

This is separate from a metric's legitimate latest completed four-hour/daily endpoint. Do not apply a universal five-minute source-age rule to every analytical duration.

The previous boundary-fix acceptance remains valid for its tested case; the November 7 extension requires fresh validation.

## D-030 — Explicit history requirements

**User instruction:** November 7, assessment item 5.

Each enabled metric and internal dependency reports the history it requires. Retention is configured explicitly; the application does not silently increase StoreDataMaxHours or calculate shortened metrics.

Required complete-period lower bounds include:

- PriceTrend: two exact closes separated by TrendMinutes.
- ATR(P): P+1 complete trend bars, default 15 bars.
- VolumeExpansion(N): current complete bar plus N preceding complete bars, default 21.
- Correlation(N): N synchronized returns from N+1 trend-duration endpoints, with complete required source observations.
- Return Concentration ranking: the configured TrendMinutes volume window under D-031.

The exported HistoryRequirements report distinguishes minimum complete-source history, current-raid required stored slots (including the forming source candle and partial UTC trend period), the current-raid minimum StoreDataMaxHours, and conservative retention sufficient at every UTC alignment. It also reports configured capacity and insufficiency warnings. Capacity follows the production store's ceiling(hours / source interval) + 2 rule.

At a 24-hour trend duration with the default parameters, conservative StoreDataMaxHours guidance is 384 hours for ATR(14), 528 hours for VolumeExpansion(20), and 744 hours for Correlation(30). These are different from the complete-period lower bounds above. Do not describe 360 hours of complete ATR periods as sufficient at every point in a UTC day.

Insufficient configured history produces an explicit requirement warning and unavailable dependent values; it does not itself reject the entire configuration or silently resize retention. Unrelated valid metrics remain usable.

## D-031 — Return Concentration ranking window

**User instruction:** November 7, assessment item 5; resolves P1B-CONC-WINDOW in source.

Concentration keeps its established Top10 return-advantage meaning and percentage-point units. Rank the eligible population by complete quote volume over MarketTrend.TrendMinutes ending at the same normalized five-minute endpoint as the relevant return, replacing the fixed trailing 24-hour ranking window.

Keep the 100% eligible ranking/return coverage requirement. The calculation remains the mean return of the ten highest-volume eligible markets minus the mean return of the remaining eligible markets, requiring at least eleven markets. This is a deliberate semantic correction for non-24-hour trends and requires numerical/runtime revalidation; it is not covered by the prior 88-check baseline.

## D-032 — Performance work after all new metrics

**User instruction:** November 7, assessment item 4.

Defer the dedicated performance program until completion of **all approved new metric additions**, including derivatives ingestion/aggregation, higher-order measurements, and liquidity/depth families.

Deferred work includes legacy cold-start reconstruction optimization, shared or cross-raid snapshot caching, broader stateful incremental calculation, logging-volume optimization, allocation/GC work, and comparative CPU/network benchmarking.

Correctness, bounded storage, clear diagnostics, and respecting endpoint limits remain necessary during metric implementation. This does not authorize reopening a performance project before the agreed gate.

D-032 supersedes earlier Phase 1D handoff requirements to establish snapshot reuse as part of correlation, earlier optional-performance priority wording, and the November 7 assessment's suggested early optimization sequence.

## D-033 — Phase 1D correlation contract

**Authorized:** November 7, assessment item 8. Implementation choices below are part of the approved work. All 21 correlation harness checks passed at `86c2ea3`; configured runtime acceptance remains pending.

- Asset metric: CorrelationToBTC.
- Global metrics: MeanCorrelationToBTC and MedianCorrelationToBTC.
- Statistic: Pearson correlation of simple returns, coefficient in [-1,+1], unitless.
- MarketTrend.CorrelationLookback defaults to 30, valid range 3–1000.
- Use N returns and N+1 exact UTC-aligned complete TrendMinutes close endpoints.
- Require all observations in the declared vector; no zero fill, forward fill, shifted index matching, or reduced-overlap substitute.
- Missing source history, timestamp mismatch, nonfinite values, or zero variance produce unavailable values.
- BTC self-correlation is +1 only when its full vector is valid with nonzero variance.
- Global aggregates use the exact selected global population and 90% coverage. BTC is included only if it belongs to that selected population; no hidden denominator adjustment.
- Reuse normalized inputs; no new exchange endpoint solely for correlation.
- Full pairwise correlation remains an optional later feature requiring a separate value/cost decision.

## D-034 — Minimal native decision history

**Authorized:** November 7, assessment item 8.

Application defaults:

| Property | Default |
|---|---:|
| DecisionHistoryEnabled | true |
| DecisionHistoryRetentionDays | 30 |
| DecisionHistoryMaxMegabytes | 256 |

Retention accepts 1–3650 days; the quota accepts 16–102400 MiB. Oversized individual records are rejected rather than violating the segment bound.

Append JSONL records under `_data/DecisionHistory/YYYY-MM-DD-NNNNNN.jsonl`, rotating at 16 MiB and pruning complete oldest files by age and total quota.

Records identify the source/version, configuration and desired/confirmed payload hashes, analysis/decision times, evaluated metric inputs and validity, selection/SMS state, startup guard, and delivery outcome. Failed/pre-bootstrap raids record safe status/error categories when configuration and history services are ready.

Do not persist license values, tokens, raw general settings, raw PT payloads, or raw exception strings that may contain secrets. This is a bounded audit trail, not the complete Phase 6 backtest system or a persistent normalized candle cache.

All 13 decision-history harness checks passed at `d331fbd`, including bounded files, acknowledgement isolation, and production capture paths. Configured runtime integration remains separate from this deterministic evidence.

## D-035 — Application scope is independent of personal strategy development

**User instruction:** November 7, assessment item 7.

Personal strategy design, strategy repositories, long/short preset development, and strategy profitability are not PTMagic 2.10 deliverables, acceptance gates, or documentation dependencies. Use application-owned neutral fixtures to verify the engine.

Native analysis history and optional later interfaces to outcome data remain application capabilities; they do not absorb a personal trading-strategy project into this roadmap.

## D-036 — Acceptance and provenance

**Consolidated:** November 7.

Distinguish:

1. Source implemented.
2. Source inspected.
3. Deterministic tests authored.
4. Build/tests actually executed.
5. Configured TestMode behavior observed.
6. Actual PT acknowledgement/application observed.
7. Monitor/browser behavior observed.

A previous successful run does not validate later source. TestMode deliberately suppresses PT writes, so it cannot establish actual guard or configuration delivery. Record exact source/binary identity where available and label inferred provenance explicitly.

The accepted pre-change runtime baseline remains the November 5 build, 88 checks, and nine Futures USDT TestMode raids associated with d0b0b87. The November 7 deterministic inventory is now complete across two recorded revisions: ten harnesses passed 193 checks at `86c2ea3`, and the two-harness continuation passed 66 lifecycle plus 13 history checks at `d331fbd`. Only the fixture type qualifications and README evidence changed between those runs; production code and assertions were unchanged. Record the combined 272 passes with both source identities, not as a single twelve-project run at `d331fbd`. Subsequent documentation-only evidence updates do not require repeating those checks. Configured runtime, actual PT acknowledgement, and browser acceptance remain open.

## D-037 — Direct global SOM API supersedes the startup preset overlay

**SUPERSEDED in its ownership/automatic-release details by D-047.** Keep the original API transport and no-shadow-preset principle, but all references below to automatic `enabled=false`, ownership of the user's SOM flag and release retries are obsolete.

**User instruction:** November 7, 2026, after inspection of the initial startup implementation.

Use the ProfitTrailer control endpoint supplied in the user's Swagger excerpt:

```text
POST /api/v2/globalSellOnlyMode
query: token=<configured API token>&enabled=true|false
```

The initial unpublished full-preset overlay was rejected because it could reapply local preset changes and remove existing SMS/manual overrides before analysis. Startup protection now sends the global SOM control request without any PAIRS, DCA, or INDICATORS payload. The endpoint is resolved beneath each configured PT Monitor base URL, including any path prefix. Private instance addresses and real tokens do not belong in repository examples or logs.

The user clarified the native endpoint's behavior: global SOM stops new buys and DCA buys while allowing sells. The startup request therefore protects both kinds of buying without uploading a configuration preset.

Before slow market-data bootstrap, establish global SOM with `enabled=true` on every configured PT target and record its outcome separately from the configuration-delivery checkpoint. After a fresh conclusive raid, deliver the fully computed normal global/SMS configuration while protection remains enabled. Only then request `enabled=false`; that release requires its own acknowledgement and retry state.

`StartupSellOnlyMode=true` explicitly assigns control of the global SOM flag to PTMagic for this startup cycle. The verified input contract is a setter; the implementation does not read or restore an unknown prior global flag. Even if global SOM was already enabled before startup, PTMagic requests `enabled=false` after the release prerequisites are satisfied. Do not describe this as preserving an independently managed global SOM state.

Use `Application.ProfitTrailerServerAPIToken` for the primary PT target. `Application.ProfitTrailerServerAPITokenXtra` supplies comma-separated tokens aligned with the additional configured PT Monitor URLs. Its default empty value explicitly reuses the primary token for those additional targets. The base URL's path prefix must be retained.

Persist guard metadata separately in `_data/StartupSellOnlyModeState.json`; it contains no token, license, or raw properties. Guard enable acknowledgement must not mark a preset as applied. A successful normal configuration upload alone must never be recorded as successful global SOM release. Enable failure prevents slow bootstrap; release failure preserves the acknowledged normal configuration and leaves guard release pending for a fresh conclusive retry.

Persist the pending intent before sending enabled=true. If that intent cannot be recorded, defer the command and bootstrap rather than leave an unrecorded owned guard. If saving metadata fails after a command acknowledgement, retain the actual acknowledgement and report the I/O error; the earlier pending intent supports conservative recovery.

Acknowledgement is the command response; it is not a subsequent readback of PT's live global flag. Partial target failure or timeout leaves remote state uncertain. Reassert the owned guard before the next load and retry eligible release after fresh conclusive analysis; never present one target's acknowledgement as complete multi-target success.

Summary and decision history expose StartupSellOnlyModeActive, StartupSellOnlyModePending, and StartupSellOnlyModeStatus separately from ConfigurationDeliveryStatus. The Monitor's general settings page exposes the startup global SOM option and additional-target API tokens. The active flag alone must not hide pending or unconfirmed delivery.

TestMode makes no SOM API calls and writes neither live acknowledgement checkpoint. Disabling the startup option prevents a new guard; it does not automatically clear an untracked existing global SOM flag. A matching checkpoint with pending PTM-owned release still resumes recovery, even after opt-out, so the earlier owned guard is not stranded. Neither the user-supplied endpoint contract nor source implementation is evidence that the new code has passed native PT acceptance; record that separately under D-021/D-036.

This decision replaces the transport and payload design originally drafted for D-025. The conclusive/fresh/acknowledged normal-configuration prerequisite remains active. Dedicated performance ordering and independent strategy scope are unchanged.

## D-038 — Standing authorization to publish PTM 2.10 development

**User instruction:** November 7, 2026. The user explicitly approved publication and instructed the assistant to stop asking again.

The assistant is authorized to commit and publish PTM 2.10 application development changes and their roadmap, handoff, and evidence updates to these destinations:

| Repository | Branch |
|---|---|
| HojouFotytu/PTMagic | `phase1/market-data-foundation` |
| HojouFotytu/PTM_2.10_Roadmaps_Handoffs | `main` |

This authorization persists across subsequent development work in the agreed PTM 2.10 scope. Continue publication to these branches without renewed conversational approval. Actual tool-level restrictions still apply; if a tool blocks an action, report the specific restriction without treating the user's existing authorization as missing or asking for the same consent again.

This decision covers application and documentation development. It does not extend to the user's independent personal strategy work or authorize live ProfitTrailer/API/trading actions. D-021 and D-022 remain active: the user runs local builds, harnesses, and configured runtime checks, and handoffs retain exact source pins and verification commands. Publication does not establish execution acceptance.

## D-039 — Cumulative effective-change record for PRs and merges

**User instruction:** November 7, 2026. Create a record from the beginning of 2.10 through the current implementation, including only changes that remain in effect.

Maintain [CHANGELOG-2.10.md](CHANGELOG-2.10.md) in this repository and an identical application-repository copy that is included in 2.10 code merges. Update the applicable sections whenever a PR changes behavior, metrics, settings, compatibility, diagnostics or validation, and reference those sections in PR, merge and release descriptions. Synchronize both copies as part of the same development handoff.

The record describes the cumulative resulting release, beginning with the normalized foundation on November 2, rather than a sequence of interim implementations. Consolidate or remove an entry when it is replaced or reversed. Keep planned work in the roadmap, chronological provenance in dated records/source control, and personal strategy development outside application scope. Retain exact tested-source identities and acceptance limits when describing validation.

The initial record includes the native startup global SOM setting, both supplied general-settings templates and the Monitor General Settings APPLICATION toggle. The packaged template already declared the true default; the development template now declares it explicitly too. Monitor already has on/off persistence; visible help now states that TestMode leaves the remote SOM flag unchanged.

## D-040 — Targeted persistent OHLCV warm start now

**User instruction:** November 9, 2026, following repeated short-restart full downloads.

Implement a persistent cache now for **normalized five-minute OHLCV candles**. Save validated complete candle histories locally, reload the cache on startup, and use the existing pinned refresh and coverage gates to fetch only missing/overlapping candles or repair incomplete history.

Keep exchange identity isolation, bounded history, strict validation, fail-open corrupt/missing-cache behavior, atomic file replacement, and cache-write throttling. Cache content must never establish a metric as available without passing the existing completeness, source-timestamp, freshness and population checks. Cache I/O failure must not change ProfitTrailer delivery or SOM acknowledgement.

This **specific warm-start optimization** is an accepted exception to D-032. The dedicated wider performance program (legacy reconstruction redesign, cross-raid vector reuse, allocation profiling, etc.) is still deferred until all approved metrics are complete.

Published implementation source: `925db7c153ee4d53cfe3b7bf736318e7a30bccf1`. Eight focused tests **passed** at `925db7c` on November 9; the .NET solution build and two existing relevant harnesses passed in the same 37/37-check run; configured cold/restart acceptance is **pending** under D-021. Existing 272 passed checks from prior commits remain valid only for their executed revisions. Cache does not yet eliminate legacy tick reconstruction or first-seen-date acquisition.

## D-041 — Uniform TestMode console color

**User instruction:** November 9, 2026.

All TestMode-related PTMagic and Monitor console lines should use the same purple/magenta color as the startup `TESTMODE ENABLED` warning. Use NLog `ColoredConsole` message-based highlighting (case-insensitive), not a changed log level. Preserve INFO/WARN meaning, normal unrelated colors and uncolored file logs. Keep the application, Monitor and packaged default logging configs aligned.

Application source `87b9eaa1c865e39d8fff6a657e1b332012be8c16` implements the shared rule. Source inspection is complete; user-local .NET build and live Windows console rendering are not yet verified. A source update alone cannot replace a running instance's already-installed `nlog.config`.

## D-047 — Startup global SOM is enable-only; manual PT release

**Owner directive:** November 10, 2026.

PTMagic may enable ProfitTrailer's native global SOM on a new disruptive startup when configured, but **must never turn it OFF automatically**. The user manually releases SOM from ProfitTrailer when ready; the software does not assume ownership of an already enabled SOM or of manual changes made later. Automatic release after normal setting acknowledgement is withdrawn. The global SOM API adapter must reject any `enabled=false` request to prevent accidental old-call-site releases. Enabling global SOM must not alter PAIRS, DCA or INDICATORS settings. Failed or unconfirmed enable commands must not be silently treated as safe startup protection.

Legacy v1 checkpoints containing a pending automatic release must not trigger an off request. Migrate to v2 enable-intent/acknowledgement/manual-review metadata and preserve explicit pending uncertainty. TestMode never calls the PT global SOM API.

**Owner UI directive:** On first and second startup raids, issue a prominent warning in the RAID SUMMARY explaining that PTMagic requested SOM ON and the user must turn it off manually when ready. Show a **red `PT: SOM`** indicator alongside the global setting, SMS and PT health top Monitor tickers for those same first two raids, with an `(i)` tooltip. The ticker disappears after raid 2, but does not represent the actual PT global flag or remove the user's obligation to review it. Keep additional manual-review details available in the Status Summary.

This decision supersedes the automatic-release paragraphs of **D-025 and D-037**; their separately acknowledged normal configuration delivery and startup enable/freshness safeguards remain valid. New implementation published at `891f709010c867259a6cde3df8e9c82781091b7f`, with local build/regression acceptance still pending.

## D-046 — Binance USD-M funding metrics use settled events and dynamic history

**Date:** November 10, 2026. Opt-in `FundingRate` and `FundingSum` are per-asset percentage-point metrics of **Regular** historical funding settlements (native decimal ×100). Preserve Special and unknown types separately; never treat an unknown type as a regular zero. The full user-specified MarketTrend window must be source-verified, not replaced with an assumed 8-hour funding period. `FundingRate` is the latest regular settlement in that window, unavailable if none. `FundingSum` is the arithmetic sum of regular settlements, valid zero only for fully verified empty regular history. No annualization or future estimated rates.

Use the historical Binance USD-M `fundingRate` endpoint with pinned time, limited pages, fair request budgeting, and incomplete/failed history remaining unavailable. Funding history derives exclusively from configured funding-enabled MarketTrends, not an independent fixed retention setting. The request budget (default 60 pages/raid) is a separate operational throttle. Futures-only; no queries on Spot/US. Provider's `fundingIntervalHours` changes and interval metadata require distinct handling from raw settlement history.

Source published at `6430bab1afa262fadd4ae31199c11084508b28c7`; **new funding build and deterministic test results pending** under D-045. Earlier OI 315/315 tests remain verified only at their actual tested revision.

## D-045 — Development tests are not deferred

**Owner clarification:** November 10, 2026.

D-042 deferred only the remaining Phase 1 configured integration checks explicitly discussed before proceeding to Phase 2. This never deferred normal Phase 2 builds, new-feature unit/scenario tests, affected regression harnesses, or fixing and re-running failed tests. Every new code batch requires execution evidence tied to the actual source SHA before it can be reported as validated. Authored but unexecuted tests do not count as PASS.

The remaining Phase 1 real PT API, Monitor/browser, selected cross-exchange and restart tests stay pending for a future integration/release gate. They are not a reason to skip ordinary Phase 2 verification. Use the fail-fast PowerShell runner documented in the current Phase 2 handoff.

## D-044 — Open-interest history derives from configured MarketTrends

**HISTORICAL — superseded entirely for future scope by D-053 (November 12).** This records prior implemented behavior, not an active requirement.

**Owner instruction:** November 10, 2026.

Remove the independent OI retention-hours setting and any fixed application history horizon. All OI data requirements must follow the user's explicit OI-enabled MarketTrends, just as the existing normalized metric families use their own TrendMinutes and lookbacks. Retain enough source observations for the longest required OI duration, with the exact reference and overlap. Recompute the requirement on configuration changes. The exchange's supported historical availability is an external limitation to report as unavailable, never justification for silently truncating a user's chosen trend. The OI request budget is a separate operational throttle, not a retention setting. Fixed-size corruption protections do not dictate metric history. Published at `0ae76f4c7886397a06ad346b42a375f6aa06be00`; native build/tests remain unexecuted.

## D-043 — Opt-in bounded Binance Futures open-interest metrics

**HISTORICAL — superseded entirely for future scope by D-053 (November 12).** The OI metrics and acquisition are withdrawn.

**Implementation record:** November 10, 2026.

Historical Binance USD-M open interest is sourced separately from normalized OHLCV, without any implied requests in PriceTrend-only settings. Add explicit per-asset `OpenInterestChange` and `OpenInterestValueChange` metrics (both percent changes from exact 5m provider endpoints), preserving native quantity and reported value independently. Missing, inconsistent, stale or insufficient source remains unavailable; no conversion or interpolation. Limit network requests and source retention separately from `StoreDataMaxHours`. The first batch adds a bounded serialized collector, compressed persistent cache, and existing metric/trigger/export integration. These are implemented, **not yet compiled or acceptance-tested**. Owner-deferral of testing under D-042 remains active.

## D-042 — Start Phase 2 and defer remaining Phase 1 testing

**Owner instruction:** November 10, 2026.

Continue PTMagic 2.10 **application** development from Phase 2 futures raw observations without waiting for further Phase 1 runtime, native PT API, Monitor/browser or two-startup cache testing. These are explicitly deferred, not passed or waived; retain their evidence and release-acceptance obligations. Do not request repeat tests of previously reviewed captures. Continue source implementation and clearly label authored versus executed tests.

Phase 2 concerns data acquisition, normalization, calculations, registry/trigger/Monitor integration and diagnostics **inside PTMagic**. Personal LONG/SHORT strategy settings and PT property trios are outside scope.

Published first source slice: `314214b1a20bcddd1643b8fa8df032db5463b04d` (open-interest raw models and opt-in client); offline 18-case harness **not run**. Resume later acceptance only when the user explicitly reopens testing or release readiness requires it.

## Remaining open design decisions

- Phase 2 endpoint availability, supported exchange/contract scope, units, history limits, cadence, and retention must be verified against current official API documentation before implementation.
- Derivatives weighting and aggregation coverage are defined per metric family, not inherited blindly from raw notional size.
- Higher-order state formulas and any component weights require explicit transparent contracts.
- Liquidity sampling, book freshness, notional sizes, and depth aggregation remain planned.
- Full Phase 6 history schema/query engine and independent chronological validation remain planned.
- Pairwise correlation has not been approved for first-release implementation.

The previously open Phase 1C formula choices were resolved by its implemented and accepted contract; do not reopen them as if ATRP and volume expansion had not been developed.


## D-048 — Preserve the existing DashboardTop refresh mechanism; refresh only required card data

**Owner direction:** November 11, 2026.

The dashboard needs current **Possible Buys (PBL)** and **Positions** data. Preserve the existing DashboardTop jQuery `.load()` request and its callback. The authorized refresh correction is **scheduling-only in `Monitor/Pages/Index.cshtml`**; do not replace the request mechanism, add endpoints/count caches, change PBL/Positions retrieval or calculations, modify DashboardTop rendering, or alter the separate ticker tooltip-preservation code, DashboardBottom, tooltip behavior or profit coloring. Do not reintroduce the experimental `PossibleBuysCount` endpoint, asynchronous count cache, or custom AJAX replacement.

Before any source edit, explain the exact proposed scheduling change, affected files, and scope, then wait for the owner's review. No refresh fix is yet approved or implemented. The current dashboard/PBL source files are restored to exact baseline `438acbe` blobs. The top refresh defect remains open. November 2 callback-driven polling changes (`ec19a5e`, `26ce2d8`) are a code-level investigation lead, not a runtime-confirmed root cause. See [November 11 dashboard refresh history and current state](updates/2026-11-11-dashboard-refresh-history-and-current-state.md).


## D-049 — Binance Futures long/short ratio metric contract

**HISTORICAL — superseded first by D-051 and now fully excluded by D-053.**

**Historical owner direction:** November 11, 2026. **Superseded on November 11 by D-051.** The three-source/top-trader design and optional API-key requirement below are preserved as historical rationale, not current scope.

Implement three separate, opt-in, asset-scoped Binance USD-M Futures metrics: `GlobalLongShortAccountRatio`, `TopTraderLongShortAccountRatio`, and `TopTraderLongShortPositionRatio`. Global account participation, top-trader account counts and top-trader position-size participation are distinct and must not be conflated. No exchange-wide aggregates are introduced in this batch.

Use native five-minute observations over each configured MarketTrend's exact `TrendMinutes` window. Preserve provider `longShortRatio`, `longAccount` and `shortAccount` independently. Calculate the window metric by converting each provider ratio to its implied long-side share `r/(1+r)`, averaging those shares, then converting the mean back to a ratio. Neutral is 1.0. Require every expected five-minute observation; never interpolate, use a nearest timestamp, fill zero or silently shorten the window.

The two top-trader endpoints require an optional Binance API key with read-only market-data access; no API secret or signed request is required. Do not echo the key in Monitor or log it. Missing credentials leave only the top-trader metrics unavailable; the global account source remains usable.

All three sources share a bounded per-raid request budget (default 60; zero disables; maximum 80), fair source/symbol scheduling and at most two pages per source/symbol per raid. Provider history is limited to the latest 30 days and 500 rows per request. Disk persistence for ratios and funding was subsequently added under D-050; service-level restart and configured two-startup acceptance remain pending.

Implementation is published on the existing `phase1/market-data-foundation` branch. The .NET 10 solution build and all 17 offline harnesses passed at `875b4feb71104fbc609bd07dc3120405218d325f`. Live Binance/API-key acceptance, end-to-end service restart acceptance and Monitor browser verification remain pending.


## D-050 — Persist Futures funding and long/short ratio histories

**Partially superseded by D-053:** settled-funding persistence remains approved; OI and ratio persistence become historical and are no longer active feature requirements.

**Implementation direction:** November 11, 2026.

Funding and the retained Binance USD-M Futures global-account long/short ratio data source use disk persistence, consistent with the existing OI and normalized OHLCV warm-start approach. The original all-three-source wording is superseded by D-051. The active runtime paths are:

- OI: `_data/DerivativesOpenInterestCache` (existing).
- Funding: `_data/DerivativesFundingCache`.
- Ratios: `_data/DerivativesLongShortRatioCache`, partitioned by source and symbol.

The funding and ratio caches store versioned compressed raw observations and verified provider-query coverage intervals. Coverage records mean a bounded provider query was exhausted; they are not synthetic observations and do not imply missing periods are zero. Cache writes use a temporary file and atomic replacement. Restore validates schema/version, symbol/source identity, timestamps, values and defensive size/count limits. Corrupt cache files are discarded fail-open so normal bounded incremental acquisition can repair the history.

Funding cache ordering permits distinct `Regular` and `Special` rate types at the same settlement timestamp while rejecting duplicate same-type observations. Ratio caches keep the three endpoint sources separate for each symbol.

**Verification:** the user executed a .NET 10.0.403 solution build (17.4s) and all 17 offline harnesses successfully at `875b4feb71104fbc609bd07dc3120405218d325f`. Direct cache save/restore, source isolation and corruption recovery tests passed. This does **not** yet prove end-to-end restoration through newly constructed data-service instances or configured two-startup request reduction. Those service-level tests and runtime acceptance remain required before persistence is considered fully accepted.


## D-051 — Public global-account ratio only; application-managed derivative acquisition

**Partially superseded by D-053:** the retained global-account ratio is now withdrawn; provider-safe admission, cooldowns and application-owned scheduling remain applicable to retained funding and future data families.

**Owner direction:** November 11, 2026.

Retain only the public, asset-scoped Binance USD-M Futures metric `GlobalLongShortAccountRatio`. Remove `TopTraderLongShortAccountRatio` and `TopTraderLongShortPositionRatio` from the approved PTMagic 2.10 metric scope entirely. Do not retain them as disabled, optional, or credential-gated alternatives. Their account-count and position-size distinctions are no longer part of the active metric design.

The top-trader-only API-key dependency and authentication path are unnecessary for the retained ratio scope. No additional Binance API key should be required for the global-account ratio.

The three per-raid request-budget properties `OpenInterestMaxRequestsPerRaid`, `FundingMaxRequestsPerRaid`, and `LongShortRatioMaxRequestsPerRaid` are not user-facing controls. PTMagic must manage derivative acquisition internally and dynamically using the shared Binance rate-limit state, endpoint request weights, response headers and exchange cooldowns. Do not replace them with other arbitrary user-configurable static limits. The exact internal scheduler implementation and its validation remain future application work; this decision does not claim that adaptive scheduling is already implemented.

Retain internal safeguards needed for correctness and service stability: endpoint pagination limits, bounded per-symbol page progress, fair scheduling, incremental coverage, persistent caches, cancellation, retry/cooldown handling, and UNAVAILABLE semantics for missing data. These are application-owned mechanics, not user strategy settings.

This decision supersedes D-049's three-source ratio contract and static shared ratio request budget. Existing source/offline evidence remains historical evidence for the implementation at its tested revision; it does not validate the revised single-source/adaptive-scheduling design.

## D-052 — Strict separation of PTMagic application and ProfitTrailer strategy-settings development

**Owner direction:** November 11, 2026.

PTMagic 2.10 application development and ProfitTrailer LONG/SHORT strategy-settings development are independent workstreams with no implicit crossover. PTMagic code, API, data-acquisition, analytics, Monitor and PTMagic project documentation work must not trigger changes to the separate strategy-settings repositories or artifacts.

Do not modify LONG/SHORT strategy analyzers, GlobalSettings/SMS designs, PAIRS/DCA/INDICATORS property files, strategy settings repositories, or related settings-development documents during PTMagic work unless the user explicitly requests that separate work. Likewise, strategy-settings decisions do not authorize PTMagic source or configuration changes.

For this PTMagic request, the authorized action is limited to the PTM 2.10 roadmap/handoff documentation. No application source, PTMagic configuration/settings files, or ProfitTrailer strategy-settings files are changed by this documentation update.


## D-053 — Remove Binance Futures open-interest and long/short positioning metrics from PTMagic 2.10

**Owner direction:** November 12, 2026. **Implemented and source-audited at `892a5f1f`; post-removal build/runtime acceptance pending.**

Remove all three presently implemented asset-specific metrics:
- `OpenInterestChange`
- `OpenInterestValueChange`
- `GlobalLongShortAccountRatio`

Remove the OI and positioning-only endpoint clients, service models, acquisition and scheduling work, caches as active dependencies, metric registry entries, exported/Monitor calculations, trigger paths, and obsolete configuration controls/diagnostics when performing application cleanup. Do not merely disable the metrics or preserve a hidden legacy calculation path. Do not fabricate values for references to withdrawn names. Existing user data/cache files must not be silently deleted by this documentation decision. Update tests and the existing diagnostic test configuration when source removal is performed.

**Reason:** USD-M OI and global-account-ratio sources are symbol-specific. PTMagic's current conservative shared historical-data allowance is 800 requests per rolling five-minute window. The November 12 live raids showed exactly 800 combined OI/ratio requests, with 519 assets per family and rotating incomplete coverage. This makes a 90% current-window market-wide requirement unattainable for both families together under that acquisition model (at least 936 current requests for 519 assets if each family requires one per symbol). Do not presume the provider has independent quotas or relax the safety allowance as a workaround. The owner elects scope removal rather than an acquisition redesign for these metrics.

**Retain:** all 17 existing globally evaluable metrics; `RelativeStrengthMarket`, `RelativeStrengthBTC`, `ATRP`, `VolumeExpansion`, `CorrelationToBTC`, `FundingRate`, and `FundingSum` as the seven remaining asset-only metrics. The approved target registry is **24 metrics** (17 global-capable, including global/asset `PriceTrend`, and 7 asset-only). Funding's separate bulk acquisition, cache, exact settlement semantics and source-aware availability remain. Continue planned `TakerBuyRatio` and `TakerImbalance`, preferably deriving their inputs from existing Binance kline taker-buy fields if validated, then Phase 2B funding and taker-flow market aggregates.

**Withdraw from future roadmap:** OI median/expansion/contraction/extreme breadth; long/short account/position median, concentration and breadth; leverage expansion; OI/positioning-based long and short crowding; OI-based deleveraging; OI-dependent branches of flow confirmation/divergence and composite market stress. Flow confirmation/divergence may continue on price, volume and taker-flow evidence. Funding extremes, volatility, spread, book depth and liquidity stress remain eligible independent measurements, but funding alone must not be labeled as verified trader crowding.

**Implementation and evidence boundary:** On November 12 the user built and passed all 18 current offline harnesses at application source `d101b5a03e01f8f76acf8cc9a6bde7214ff34aa2` (80 ConfigurationLifecycle checks, eight pre-existing nullable warnings). That binary still contains the three withdrawn metrics. This is a **new roadmap decision**, not proof the removal is implemented, built, tested or live-accepted. Keep earlier commits and dated test evidence immutable as historical facts.

**Preserve:** the separate LONG/SHORT strategy-settings boundary (D-052), SOM enable-only safety (D-047), explicit underlying-type eligibility, frozen metric populations and strict UNAVAILABLE semantics. Only the PTMagic software/documentation workstream is authorized by this decision.


## D-054 — Opt-in kline-derived taker-flow metrics and legacy-cache compatibility

**Accepted and source-implemented:** November 12, 2026. **Post-implementation .NET build and runtime acceptance pending.**

Add `TakerBuyRatio` (summed taker-buy quote volume / summed total quote volume; 0–1) and `TakerImbalance` (twice that ratio minus one; −1 to +1) as **asset-only** metrics evaluated on the latest complete UTC-aligned `MarketTrend.TrendMinutes` period. Source is Binance kline index 10, not index 9; reuse the existing normalized 5m OHLCV feed, frozen populations and standard metric/trigger/Monitor pipeline. Do not add another provider endpoint or independent acquisition subsystem. Missing, malformed, stale or gapped taker volume and zero total quote volume remain UNAVAILABLE, never invented zero. Ratio and imbalance are algebraically dependent, not independent sources of market evidence.

Preserve legacy normalized OHLCV warm-start **version 1** cache compatibility for existing price/volume metrics; introduce nullable taker fields in **version 2** cache records and selectively source-verify only the needed taker period on configured trends. Verified taker repair must persist immediately despite the normal save throttle. Do not delete or invalidate the full old cache, or fetch extra taker data when disabled.

**Implemented reference:** application revision [`f7d802facfabb4611098d695d88a269d60daa278`](https://github.com/HojouFotytu/PTMagic/commit/f7d802facfabb4611098d695d88a269d60daa278); [implementation record](updates/2026-11-12-phase2-taker-flow-implementation.md). The existing TestMode analyzer is updated in place to 26 metrics (17 global-capable, nine asset-only). Only PTMagic software development is in scope; the user's personal LONG/SHORT settings and strategy repositories remain independent. This supersedes older language that taker flow is not yet implemented, but is **not** a build PASS claim.

## D-055 — Inline expandable asset metrics in Market Analyzer

**Initial implementation November 12–13; current scope revised November 17 above.** Do not reinstate the separate Per-Market Metrics page/table. Instead, add collapsed-by-default metric detail rows under the existing market rows of Market Analyzer Absolute/Relative Trend Changes, with names indented and native values aligned to their requesting MarketTrend columns.

**Superseded November 17:** The “only explicitly configured asset-scoped / selected population / no PriceTrend” restriction from the initial design is withdrawn. Include **all already-published** per-asset metric keys in the existing asset table regardless of calculation purpose, selected trigger, asset scope or displayed-trend flag; preserve native value/originating MarketTrend alignment, collapsed rows, mode-switch/sort handling and `--` for unavailable values. Do not fabricate data or recalculate solely for display.

Determine colors from **unrounded numeric values**: green above / red below each metric's neutral reference, which is 0 for signed metrics, 1.0x for `VolumeExpansion`, and 0.5 for `TakerBuyRatio`. Exact neutral, unavailable and stale values are muted. Colors describe numeric direction, not trading profit. Use the existing `AssetMetrics` snapshot; do not add collection, calculation, a new page or settings.

D-053 withdrawn open-interest and long/short-positioning metrics remain removed; D-054 taker metrics join the active 26-metric registry. Do not restore retired metrics because historic UI mockups mentioned them. Preserve strict PTMagic/strategy-settings separation (D-052).

**Implementations:** [`f70c0e1` — expansion](https://github.com/HojouFotytu/PTMagic/commit/f70c0e1b7bb0171066998acb84d39c5b1aeac57a), [`68ee15c` — color correction](https://github.com/HojouFotytu/PTMagic/commit/68ee15c0d693d3a63003ed4e1de9d0333354e9c1). [Current Monitor handoff](handoffs/2026-11-13-monitor-inline-asset-metrics.md). Initial browser layout confirmed except color; post-color-fix browser confirmation remains pending.


## November 14 — Verified commit-time build identity and authoritative Dev 9 handoff

**Accepted and verified:** The application version is still `2.10.0`. Each compiled Git source embeds the HEAD commit timestamp in KST as `MMddyyyyHHmm` and the raid summary shows `(Build <number>)`; the full Git source SHA remains authoritative. The initial `Build unknown` failure was corrected. User-run source `146f57336eee28fa5bc5f30116420e323413bf89`: build PASS 13.1s, DecisionHistory 14/14 PASS, and **deployed raid display verified**. Do not infer that a source checkout/build has been deployed merely from its Git SHA. Preserve the `Core.dll`/PTMagic executable deployment pairing.

**Current work order:** Continue from [Dev 9 active handoff](handoffs/2026-11-14-ptm-210-dev9.md), with current installed 26-metric Taker Flow configured TestMode acceptance first. The November 13 log/archive is strictly old `e31635a1`/24-metric/v1-cache evidence; the 33/33 offline Taker Flow source tests at `f7d802f` do not prove runtime behavior. Monitor PT Data export and Windows/Linux startup fixes have separate verification boundaries. D-053 removed metrics remain permanently out of scope, and D-052 PTMagic/strategy separation remains in force.


## D-056 — Phase 2B retained global funding/taker metrics (current scope)

**35 registered metrics, 26 global-capable, nine asset-only**. Five global funding aggregates: median latest verified Regular rate; positive/negative breadth for >0/<0; inclusive extreme positive/negative breadth default thresholds +0.05/−0.05 percentage points. Four global taker aggregates: median asset taker-buy quote-volume ratio, buyer-dominance breadth ratio >0.5, strong buyer dominance ≥configured 0.60, and population standard deviation of asset `TakerImbalance=2×TakerBuyRatio−1` (nondirectional). Source cohorts are frozen; minimum ≥ceil(90%×eligible) valid coverage and equal weighting per valid market. Missing data unavailable; OI/positioning withdrawn.

## D-057 — Already-computed metric display is separate from calculation/trigger permission

If a metric was actually computed for a selected global/SMS metric, publish and display it in the correct MarketTrend even if it is not independently selected for triggers; never compute extra values merely to populate Monitor. Global funding does not need extra unselected FundingSum; dispersion needs per-asset taker imbalance while ratio-based globals need the ratio. Published-but-unselected dependencies remain ineligible for triggers. Supersedes selected-only display instruction in historical D-055 and aligns with current Monitor display decision.

## D-058 — Explicit scoped-change rule supersedes old publication permission

Explain files and exact scope before GitHub writes, obtain authorization, do not create branches or modify independent LONG/SHORT personal analyzer, settings, strategy or preset work without a request. Previous D-038 blanket publication language is superseded. Distinguish code source, user-run .NET/focused test evidence, configured TestMode, actual PT delivery, and browser checks; do not upgrade historical source-specific PASS.

## D-059 — Runtime acceptance of three corrections; first uncached raid still exceeds age cap

Nov17 dual-instance TestMode log shows the cyclic H48 refetch avoided, normalized-only Futures legacy 1m reconstruction skipped, and unrelated **property-free, non-stopping** SMS uncertainty no longer blocks a conclusive configuration decision. Unknown property-changing/stop-process SMS and global uncertainty still fail closed. **18 total raids; 16 post-cold conclusive decisions, zero metric warnings, no PT writes; two first cold raids ~5m24s deferred under unchanged 300s source-pin age limit.** No browser or non-TestMode PT delivery PASS implied. [Evidence and next work](handoffs/2026-11-17-phase2b-testmode-runtime-handoff.md).

## D-060 — Phase 3 native flow confirmation/divergence, shared diagnostic fixture (November 17)

Accept four binary asset flags and four global net-aggressive quote-volume share metrics (total catalogue **43**, 30 globally capable, 13 asset-only) from existing taker-ratio source pass. Use latest complete epoch/UTC-aligned TrendMinutes; first OPEN, final CLOSE and sum native quote volume without a second candle traversal or recalculating rolling PriceTrend. Asset agreement/divergence uses signed price change versus `2×TakerBuyRatio−1`; neutral valid zero, missing UNAVAILABLE. Global share `100×Σ_matching|Q×imbalance|/Σ_all_eligible Q`, requiring **100%** fixed-cohort validity rather than normal 90% coverage. Existing 10-trend fixture v2.3.0 adds H1 eight metrics, G08 and SMS12, with no settings overrides, retains uppercase DEFAULT and is used unchanged for independently isolated LONG/SHORT TestMode. H1 actual metric/SMS TestMode PASS at deployed `24d70402`; G08 decisive global selection still pending. No retired OI/positioning proxies or new endpoint.

**November 19 D-062 current-source override:** The D-060 100%-complete global Phase 3 flow-share denominator describes the original November 17 implementation; `4bbe299e` subsequently adopted ≥90% observed frozen-cohort coverage, with verified zero-volume no-trade observations counted as observed and missing/invalid markets absent from weighted sums. The D-060 100% claim is no longer current for these four globals. Other 100%-complete volume metrics are unchanged. The change is already implemented in application source; no new code is authorized by this note.

## D-061 — One whole-pass SMS progress line, preserve diagnosis and fail-closed semantics (November 17)

Whole SMS evaluation emits **one console progress line**, dot per **25 markets** plus final group, **one DEBUG file summary**; no per-market/SMS DEBUG chatter, ten-market INFO, per-SMS-name summary counts, or separate compilation dots. `fd4aa2e` evaluation change and `303b2e7` property-compiler-dot removal, `70146fa` stale Monitor assertion repair; owner-run **84/84 ConfigurationLifecycle PASS** on the final code. Keep NLog file DEBUG threshold, MarketTrend/RAID TIMING/warning/error/decision logging, three-valued selection, actual PT delivery and original SMS behavior. `f45360d` taker diagnostics distinguish zero total `0/0`, invalid volume, missing/incomplete/unverified candles while still returning UNAVAILABLE; new **21st** OHLCV group needs user-run validation. Earlier M15/M30 combined warnings cannot by themselves prove zero-volume cause. Latest deployed LONG/SHORT logs predate the diagnostics/log formatting. Do not mistake source/test evidence for running code.

## D-062 — Trading-need-first metric design and 43-metric reassessment (November 19, 2026)

**Owner-approved development policy; documentation-only decision.** The current analytics authority is [November 19 reassessment handoff](handoffs/2026-11-19-ptm-210-metric-reassessment.md), aligned with the [technical roadmap](roadmaps/CURRENT.md) and application [November 19 audit](https://github.com/HojouFotytu/PTMagic/blob/phase1/market-data-foundation/CHANGELOG-2.10.md#november-19-2026--trading-need-first-metric-reassessment-documentation-only-design-authority). This **supersedes all earlier metric-development *sequencing mandates and quotas*** that prioritize new measurement families because of a phase number, 96-hour cache size or already-available inputs. D-053 retired OI/positioning families, actual published features, source-specific tests and all existing safety/delivery policies remain intact.

**Required hierarchy:** (1) specify LONG/SHORT trading need and behavior; (2) define information needed to recognize it; (3) test individual/combined existing metric coverage; (4) identify an actual missing measurement with incremental decision value; (5) derive timeframe, resolution, history, source validity, coverage and freshness from the measurement; (6) establish reliable Binance/API + combined LONG/SHORT acquisition, cold/warm refresh and operating feasibility; (7) only then authorize implementation of collection, persistence, computation, triggers, tests and UI.

**Current catalogue:** 43 metric names, 30 global-capable/13 asset-only; `PriceTrend` is also asset-capable. Several outputs share underlying information: `TakerImbalance=2*TakerBuyRatio-1`; `MeanMedianSpread` is derived from full mean and median; ordinary/strong breadths are threshold variants; four Phase 3 asset flags classify one price/taker sign system; four global flow-price shares are related weighted condition aggregates. Correlated-but-distinct `ATRP` and cross-sectional `Dispersion`, benchmark-relative strength and turnover concentration must not be conflated. **No blanket removal** and no assertion of trading edge from registry membership or TestMode calculation.

**Important changed implementation contract:** [`4bbe299e`](https://github.com/HojouFotytu/PTMagic/commit/4bbe299e64180ac1aaa9fe2bfccb342def8acad3) permits the four Phase 3 global flow-price volume shares at **≥90% observed fixed-cohort coverage**, including source-verified no-trade markets as observed zero-volume periods, not the original 100% rule. Invalid/missing markets remain missing and do not contribute numerator/denominator; a subset share is not an assured full-population share. Other strict 100%-coverage volume metrics retain their own requirements. Historical `24d70402` full 719/719 H1 TestMode results do not prove the later 90%-rule runtime. The current OHLCV suite contains 22 groups; only earlier 20/20 is evidenced in prior owner execution.

**Not an analytical limit:** diagnostic `StoreDataMaxHours=96`. Increase retained PTMagic-acquired current/recent history if a valuable metric mathematically requires it and API/storage/freshness constraints can support it. Neither reject worthwhile data because it exceeds 96 hours nor build a measure solely because data exists. No external historical database assumed. The **300-second pinned source-age limit** is independent and remains enforced.

**Priority investigations, not approvals:** (a) existing multi-timeframe metric combinations and histories for persistent versus transitioning regimes; (b) intra-window price path quality versus repeated reversals, using already collected candles if useful; (c) executable spread/depth/order-size slippage, a real missing source category, acquired selectively if justified; (d) conditional rapid-shock, funding-event/mark-index, and portfolio exposure needs. Evaluate marginal LONG/SHORT entry/exit/risk effect before source design. Do not infer OI, leverage crowding or positioning from funding.

**GitHub and production constraints:** documentation change only; no metric creation, source/config/settings changes, additional endpoints, test execution, deployments, personal strategy edits or new branch is authorized by D-062. Explicitly explain and obtain owner authorization before those future changes. Preserve three-valued unavailable semantics, frozen cohorts, coverage provenance, SOM enable-only startup, manual release, pin freshness and independent Monitor/strategy workstreams. Keep earlier handoffs as historical evidence rather than live work orders.

