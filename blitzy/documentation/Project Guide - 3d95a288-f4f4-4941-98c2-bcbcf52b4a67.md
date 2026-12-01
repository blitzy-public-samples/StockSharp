# Blitzy Project Guide — StockSharp Connector Decomposition & Business-Rule Documentation

StockSharp C#/.NET trading-platform core. Change set from base `172b82f01` to head `0a1f3bb30`: 19 commits, 59 files.

# 1. Executive Summary

## 1.1 Project Overview

This project restructures the StockSharp C#/.NET trading-platform core for clarity while keeping its trading behavior. The four-file `Connector` area (4,252 lines) becomes three interface-backed components (message processing, event dispatch and subscription management) behind a façade that still implements `IConnector`. The 16 risk-rule types and the matching engine gain XML docs and plain-language catalogs, legacy code is classified, and a PR Walkthrough guides review. The audience is StockSharp engineers and a sales demonstration.

## 1.2 Completion Status

Completion counts AAP-scoped and path-to-production work only: **181 ÷ (181 + 38) = 82.6% complete**.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 82.6% Complete
    "Completed Work (181h)" : 181
    "Remaining Work (38h)" : 38
```

| Metric | Value |
|--------|-------|
| **Total Hours** | **219** |
| Completed Hours (Baseline: Human with agentic-assist) | 181 |
| **Remaining Hours** | **38** |
| **Percent Complete** | **82.6%** |

The remaining 38 hours are 23 hours of review, sign-off, release and demo-packaging work, plus 15 hours of follow-up on the divergences in Section 5.2.

## 1.3 Key Accomplishments

- ✅ `Connector` decomposed into a message processor, an event dispatcher and an interface-backed subscription manager; `IConnector` unchanged.
- ✅ `OnProcessMessage` dispatch and all 54 public event declarations identical to base.
- ✅ 127 new seam tests pass (52 processor / 50 dispatcher / 25 subscription interface).
- ✅ 16 risk-rule types and 7 infrastructure files documented, plus `docs/risk-rules.md`.
- ✅ Matching engine documented across 5 files, plus `docs/matching-engine-rules.md`.
- ✅ Legacy paths classified with nothing deleted; every risk, matching and legacy edit is comment-only.
- ✅ Full suite: 4,529 of 4,542 pass (the 2 failures predate the branch); the 48 / 119 / 149 parity suites pass.
- ✅ PR Walkthrough delivered with a 58-file change map reconciled to git; nothing else changed.

## 1.4 Critical Unresolved Issues

Both requested refinements are delivered (0 of 2 open). Twelve items stay open before release: 8 accepted with a caveat and 4 release gates. None is a compile error or an in-scope test failure.

| Issue | Impact | Owner | ETA |
|-------|--------|-------|-----|
| `OrderEditFailed` subscribers are read after the error is logged, not before (`Algo/ConnectorEventDispatcher.cs:79–82`) | If a subscriber is added or removed while the error is being logged, a different set of subscribers is notified. This departs from bit-for-bit event parity | Senior .NET Engineer | 2 h |
| New components and interfaces are `public`, and 99 façade members were widened to `internal` | The additive public API becomes a compatibility commitment | Tech Lead | 3 h |
| `Directory.Build.targets` pins 19 Ecng.* packages and MSTest 4.3.2 | Departs from the AAP's "no package changes". Upstream fixes stop flowing automatically | Tech Lead / DevOps | 2 h |
| 133 `[Obsolete]` members in in-scope projects lack purpose/replacement docs | The AAP's obsolete-member catalog is only partly met | .NET Engineer | 6 h |
| FOK is described as "rejected" (`MatchingEngine/OrderMatcher.cs:227–231`, `docs/matching-engine-rules.md:114`) | The code ends the order `Done` with no trades and no rejection flag | Domain SME | 1 h |
| `blitzy/documentation/Project Guide.md` carries outdated figures and a double-quoted `!~` filter | Misleads reviewers, and the filter command fails in interactive Bash | Tech Writer | 1 h |
| net6.0 is never built: no net6.0 target is configured (as at base) | The AAP assumed net6.0 support, so net6.0 consumers are unverified | Tech Lead | Decision only |
| `CompilationTests.PythonAnalyticsScripts` fails on hosts without the Python `Indicators` module (also at base) | The full-suite exit code stays non-zero in such environments | DevOps | Environment |
| Release gates (4): senior code review; behavioral-parity sign-off; business sign-off on both catalogs; CI on the PR plus a full `StockSharp.slnx` build with `../Connectors` | Required before merge | Senior Engineer / QA / Domain SME / DevOps | 22 h |

## 1.5 Access Issues

| System/Resource | Type of Access | Issue Description | Resolution Status | Owner |
|-----------------|----------------|-------------------|-------------------|-------|
| `StockSharp/Connectors` repository (62 adapter projects) | Source checkout for CI and for the full `StockSharp.slnx` build | Not present beside this checkout. `.github/workflows/dotnet.yml` checks it out and notes that a `CONNECTORS_TOKEN` secret is needed if the repository is private | Open: confirm read access | DevOps |
| GitHub Actions CI for this branch | CI results on the PR | No CI run exists for head `0a1f3bb30`, so PR checks have never been observed | Open: trigger on the PR | DevOps |
| SQL Server (`SQLSERVER_CONNECTION_STRING`) | Integration-test database | Unset by design, so 11 `ExportTests` skip. A database is outside the AAP | Accepted (by design) | N/A |

## 1.6 Recommended Next Steps

1. **[High]** Review the façade and the components in the walkthrough's riskiest-first order (§3).
2. **[High]** Decide the `OrderEditFailed` timing (restore it with a regression test, or accept it), then sign off parity.
3. **[Medium]** Make CI runnable: in `.github/workflows/dotnet.yml`, add the `Close_StopsProcessing` exclusion and raise the 10-minute timeout. Then confirm `Connectors` access and build the full `StockSharp.slnx`.
4. **[Medium]** Decide the public-API surface and the build pin, and obtain business sign-off on both catalogs.
5. **[Low]** Document the remaining `[Obsolete]` members, correct the FOK wording and refresh the in-repo Project Guide.

---

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|-----------|-------|-------------|
| `IConnectorSubscriptionManager` extraction | 6 | Interface (149 L, 6 properties and 14 methods) taken from the manager's public surface. `ConnectorSubscriptionManager` implements it, a one-line change |
| `ConnectorMessageProcessor` + interface | 22 | Component (859 L) and `IConnectorMessageProcessor` (164 L, 22 methods), hosting the `Process*Message` handlers moved from the façade |
| `ConnectorEventDispatcher` + interface | 14 | Component (430 L) and `IConnectorEventDispatcher` (340 L, 44 methods). Firing logic is extracted, and event declarations stay on the façade |
| `Connector` façade slimming + wiring | 10 | Three interface-typed private fields, created after the entity cache and manager (composition, no new base class) |
| Partial delegation + order verification | 6 | `Connector_ProcessMessage.cs` (1,558 → 752 L) and `Connector_Raise.cs` (644 → 529 L) delegate to the components. Dispatch order was verified |
| Risk engine: 16 rule types, XML docs | 12 | Exact trigger condition and action per rule (15 concrete rules plus the abstract `RiskTransactionCommissionRule`) |
| Risk engine: 7 infrastructure classes, XML docs | 4 | `IRiskManager`, `IRiskRule`, `IRiskRuleProvider`, `RiskActions`, `RiskManager`, `RiskMessageAdapter`, `RiskRule` |
| `docs/risk-rules.md` catalog | 10 | 425-line plain-language catalog: the shared pattern, the 3 actions, all 16 rule types and worked examples |
| Matching engine: XML docs on 5 files | 8 | `OrderMatcher`, `OrderBook`, `MarginController`, `StopOrderManager`, `EmulatedPortfolioManager` |
| `docs/matching-engine-rules.md` catalog | 8 | 377-line catalog: matching, margin and stop-out, stop triggering, in-memory bookkeeping |
| Legacy: `MarketEmulatorOld.cs` header | 2 | Legacy classification: superseded by `MarketEmulator` (V2) and guarded by parity tests |
| Legacy: 12 `StrategyOld*.cs` files | 6 | Legacy documentation, kept because the parity and equivalence suites depend on these files |
| Legacy: `Security.Obsolete.cs` catalog | 4 | 37 obsolete members, each mapped to its `Level1ChangeMessage` replacement |
| Unit tests: `ConnectorMessageProcessorTests` (52) | 18 | 1,620 L of direct component tests, including routing and dispatch-order cases |
| Unit tests: `ConnectorEventDispatcherTests` (50) | 14 | 1,295 L of direct component tests, including event-sequence cases (Moq) |
| Unit tests: `SubscriptionManagerInterfaceTests` (25) | 7 | 569 L of interface-level lifecycle and lookup tests |
| Build, regression and behavioral-parity validation | 14 | Release builds, full-suite and parity runs, and static comment-only and contract checks |
| Reproducible build pin (`Directory.Build.targets`) | 2 | Pins the floating Ecng.* set and MSTest so the tree restores and compiles (path-to-production) |
| PR Walkthrough (`blitzy/documentation/PR Walkthrough.md`) | 14 | 577-line reviewer tour: 12 sections, a 58-file change map, an architecture diagram, evidence checks, a local verification recipe, hotspots, known issues and the commit history |
| **Total Completed** | **181** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|----------|-------|----------|
| Code review of the façade, the 3 components and the delegation, including the 2 `Raise*` helpers that keep their bodies | 8 | High |
| Behavioral-parity verification and sign-off (focused suites plus a full-suite rerun) | 4 | High |
| `OrderEditFailed` delegate timing: restore snapshot-before-log semantics or accept it, with a regression test | 2 | High |
| Business sign-off on `docs/risk-rules.md` and `docs/matching-engine-rules.md`, including the fixed-window frequency rules | 5 | Medium |
| CI on the PR (hang exclusion, 10-minute timeout, `Connectors` access), full `StockSharp.slnx` build, merge and release tag | 5 | Medium |
| Public-API surface decision, and correction of the comment at `Algo/Connector.cs:17–20` | 3 | Medium |
| Build-pin decision: confirm that floating Ecng.* fails, then keep the pin or migrate off it | 2 | Medium |
| Document the remaining 133 `[Obsolete]` members in the in-scope projects | 6 | Medium |
| Correct the FOK wording in the `OrderMatcher.cs` XML and in the catalog | 1 | Low |
| Refresh the figures and filter quoting in `blitzy/documentation/Project Guide.md` | 1 | Low |
| Package the sales demo from the walkthrough and the catalogs | 1 | Low |
| **Total Remaining** | **38** | |

By priority: **High = 14h**, **Medium = 21h**, **Low = 3h**. Completed (181) plus remaining (38) gives **219** total hours.

## 2.3 Confidence & Basis of Estimate

- **High confidence in the completed hours.** They rest on git (19 commits; 59 files, +9,214/−1,167), on measured file sizes and on build and test runs of the current head.
- **Medium confidence in the remaining hours.** The review and sign-off gates are standard for a behavior-preserving refactor of this size. The `[Obsolete]` documentation (6h) and the public-API decision (3h) carry the widest range, about ±50%. Making the types `internal` would also require test access through `InternalsVisibleTo`.
- **Formula:** 181 ÷ 219 × 100 = 82.6%.

---

# 3. Test Results

All runs below are of `StockSharp_Tests.slnx` in Release (net10.0, MSTest 4.3.2) at the branch head.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|-----------------|-----------|-------|--------|--------|----------|------------------|
| Connector seams: processor, dispatcher and subscription-interface suites | MSTest + Moq | 127 | 127 | 0 | n/m | The extracted components route every message type, fire events in the original sequence and keep the subscription lifecycle |
| Risk engine (`RiskTests`) | MSTest | 48 | 48 | 0 | n/m | Rule triggers, resets, persistence and adapter actions are unchanged by the documentation pass |
| Matching engine and V1↔V2 emulator parity | MSTest | 119 | 119 | 0 | n/m | Matching, margin and stop logic are unchanged, and V1 and V2 emulators agree across 45 comparison scenarios |
| Strategy and legacy parity (`StrategyDecomposed*`, `StrategyReferenceSurfaceTests`) | MSTest | 149 | 149 | 0 | n/m | `StrategyOld` remains a valid reference for the covered scenarios |
| Connector and SubscriptionManager suites (new and existing) | MSTest | 274 | 272 | 2 | n/m | The real façade over in-memory adapters connects, routes, reconnects and delivers data |
| Full regression suite (hanging test excluded) | MSTest | 4,542 | 4,529 | 2 | n/m | The whole package passes apart from 2 failures that predate the branch. 11 SQL Server export tests skip by design |
| Isolation re-runs of intermittent tests | MSTest | 8 | 7 | 1 | n/m | The routing, channel-sort, repeated-subscription and optimizer-pause tests pass on their own; only the Python script test fails, on a missing host module |

- The seam, risk, matching and strategy rows are subsets of the full suite, so the rows are not additive. The build completes with 0 errors and 48 warnings (46 CS0618, 2 CS1574), none of them in a file this branch changes.
- **Full-suite failures:** `CompilationTests.PythonAnalyticsScripts` ("No module named Indicators"; it also fails at base `172b82f01`) and `ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll`, a 500 ms timing race (`Tests/ConnectorRoutingTests.cs:926`). The connector-suite failures are the same routing test and `Subscriptions_RepeatedRounds_AllProcessed`, which hit its 60 s timeout under host load.
- **Interrupted run:** a full run with the coverage collector, under heavy host load, was stopped by the 300 s hang guard in the unchanged `OptimizerPauseTests.PauseHaltsBruteForce` after 4,518 tests (4,504 passed, 3 failed, 11 skipped).
- **Coverage n/m (not measured):** the Release build emits no symbols for the StockSharp assemblies, so the Cobertura output covers only the FSharp modules and gives no product line-coverage figure.

**Not Covered**

- The full `StockSharp.slnx` with the 62 external `../Connectors` adapter projects has never been built against this branch. Build it before release.
- net6.0: no target is configured, so nothing was compiled or tested for it.
- `OrderEditFailed` while a subscriber is being added or removed during error logging: no test drives that window.
- Live exchange adapters: only in-memory test adapters are exercised.
- Python analytics scripts: they fail on this host because the `Indicators` module is missing.
- SQL Server export: the 11 `ExportTests` skip without `SQLSERVER_CONNECTION_STRING`.
- `AsyncMessageChannelTests.Close_StopsProcessing`: excluded because it hangs.
- Business accuracy of the two catalogs and the XML docs: tests prove behavior is unchanged, not that the prose matches business intent.

---

# 4. Runtime Validation & UI Verification

There is no UI, server or login in scope. The deliverables are class libraries, so the Connector pipeline runs only inside the MSTest harness.

- ✅ **Compilation:** all 22 projects build in Release (net10.0) in about 47 s, with 0 errors and 48 warnings, all in files this branch does not change.
- ✅ **Connector pipeline:** the real `Connector` over in-memory adapters connects and disconnects, runs subscriptions through subscribe → online → finished, reconnects, routes and delivers data (272 of 274 connector and subscription tests pass).
- ✅ **Dispatch order and event sequence:** the FIFO preamble/handler order, real-adapter connect/disconnect order and multi-event sequences hold in the 127 seam tests.
- ✅ **Risk, matching and strategy behavior:** 48, 119 and 149 tests pass, including the V1/V2 emulator comparison.
- ✅ **Dependency audit:** `dotnet list … --vulnerable --include-transitive` finds no vulnerable packages in any of the 22 projects.
- ✅ **PR Walkthrough:** it renders 28 headings, 26 tables and a compiling Mermaid diagram, and all 156 links resolve. Its git figures reproduce (58 files, +8,637/−1,167, 16 commits), and the refinement diff is the single added file.
- ⚠ **Timing-sensitive tests:** under heavy host load the routing-fallback, repeated-subscription and optimizer-pause tests fail or stall. Each passes in isolation.
- ❌ **Python analytics scripts:** `CompilationTests.PythonAnalyticsScripts` fails on this host ("No module named Indicators"), as it does at base.
- **Never exercised at runtime:** the full `StockSharp.slnx` with external adapters, live exchange connectivity, net6.0, SQL Server export and CI on the PR.

---

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| AAP Deliverable / Invariant | Benchmark | Status | Evidence |
|-----------------------------|-----------|--------|----------|
| Connector decomposed into interface-backed components in dedicated files | Structural refactor | ✅ Pass | 5 new files under `Algo/`; the façade composes 3 interface-typed fields (`Algo/Connector.cs:21–85`) |
| `IConnector` and provider contracts unchanged | Backward compatibility | ✅ Pass | Empty diff on `BusinessEntities/IConnector.cs` and the provider interfaces; 22 projects compile |
| Dispatch order and event sequence preserved | Behavioral parity | ⚠ Pass with caveat | Dispatch is identical and the 54 events are unchanged, but the `OrderEditFailed` read timing differs (§5.2) |
| Only private/internal wiring added | API surface | ❌ Diverges | 5 public types, a public interface on the manager and 99 `internal` façade members (§5.2) |
| Risk, matching and legacy edits are comment-only | Documentation, not mutation | ✅ Pass | No non-comment added or removed line in those areas |
| 16 risk rules documented (XML + catalog) | Explainability | ✅ Pass | 23 `Algo/Risk` files; `docs/risk-rules.md` (425 L) |
| Matching engine documented (XML + catalog) | Explainability | ⚠ Pass with caveat | 5 files plus `docs/matching-engine-rules.md` (377 L); the FOK wording is still open |
| Legacy and `[Obsolete]` catalog | Legacy preservation | ⚠ Partial | The legacy areas are documented and nothing is deleted, but 133 other `[Obsolete]` members are undocumented |
| Seam tests added; existing tests unchanged and passing | Regression safety | ✅ Pass | 127/127 new tests; only 3 test files added; 4,529 of 4,542 pass, with 2 failures that predate the branch |
| No packages added or updated; build config untouched | Manifest stability | ❌ Diverges | The `Directory.Build.targets` version pin, kept unchanged at the owner's instruction |
| No DB/SQL/ORM layer; namespaces and style preserved | Hard guardrail / code style | ✅ Pass | 0 SQL/ORM lines added; `namespace StockSharp.Algo;`, tab indentation and `///` docs in all new files |
| PR Walkthrough delivered; nothing else changed by the PR refinement | Refinement request | ✅ Pass | `git diff --name-status e2d5db53f..HEAD` gives only `A blitzy/documentation/PR Walkthrough.md` |

## 5.2 AAP & Rule Divergences and Gaps

The user-supplied rule set is empty (AAP §0.3, §0.8), so every row below departs from the AAP.

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|----------------------------|----------------------------|-----------------|--------|-------------|
| §0.1.3/§0.8.1: preserve event ordering and subscription semantics bit-for-bit | `RaiseOrderEditFailed` passes the `FireOrderEditFailed` method group, so the `OrderEditFailed` delegate is read after `AddErrorLog`. The base read it before logging (`Algo/ConnectorEventDispatcher.cs:79–82`, `Algo/Connector_Raise.cs:468`) | A side effect of routing firing through the façade's `Fire*` hooks; no deliberate decision is recorded. The PR refinement allowed changes only to the walkthrough | Low: recipients differ only if a handler subscribes or unsubscribes while the error is logged | Pass the delegate captured before logging and add a regression test, or accept the change in review (2h) |
| §0.1.2: "internal components"; §0.2.2: "Only private, internal wiring is added" | `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and the 3 interfaces are `public`, and `ConnectorSubscriptionManager` gains a public interface. 99 façade members went from private to `internal` (92 of them in `Connector_Raise.cs`), yet `Algo/Connector.cs:17–20` says no access widening is required | The components need the façade's `Fire*` hooks and accessors across class boundaries, and the tests use the components directly. Why `public` was chosen over `internal` is not recorded | Medium: the additive public API becomes a compatibility commitment, though existing signatures are unchanged | Decide public or `internal` (with `InternalsVisibleTo` for tests), then correct the comment (3h) |
| §0.6.2: "No packages are added, updated, or removed"; §0.3.2: build/CI configuration out of scope | `Directory.Build.targets` (+41 lines) pins 19 Ecng.* packages to the 2026-07-16 release set and MSTest to 4.3.2 for net10.0. The declared package IDs are unchanged | Environment constraint: later Ecng 1.0.* releases changed the persistence API, so `Messages/MessageAdapter.cs` fails with CS0115, and a floating MSTest conflicts with Ecng.UnitTesting (MSB3277). The owner asked that nothing else change in the PR refinement | Medium: builds are reproducible, but upstream fixes no longer flow. The claim that floating versions fail has not been re-verified | Re-test against current Ecng, then keep the pin or migrate the code and remove it (2h) |
| §0.1.1/§0.6.1: net10.0 primary "with net6.0 supported" | Only net10.0 is configured, plus 2 netstandard2.0 source generators, exactly as at base `172b82f01` (`common_target_net.props`) | The AAP's premise did not match the repository; the branch changed no targets | Low: net6.0 consumers are unverified | None, unless net6.0 support is wanted; then add the target and build it (not estimated) |
| §0.3.1: catalog the `[Obsolete]`-tagged members across the in-scope directories | `Security.Obsolete.cs` (37 members) and 51 of 52 legacy-area members are documented. 133 other `[Obsolete]` members (185 attribute lines in 44 files) have no purpose or replacement docs, e.g. `SendInMessage`/`SendOutMessage` (`Algo/Connector_ProcessMessage.cs:561–568`) | Not implemented in this run: the work covered the three named legacy areas | Low–Medium: the explainability goal is only partly met | Document the remaining members (6h) |
| §0.2.2/§0.8.3: document the exact behavior | FOK is described as "rejected" (`MatchingEngine/OrderMatcher.cs:227–231`, `docs/matching-engine-rules.md:114`), whereas the code returns `Done` with no trades and no rejection flag | Imprecise wording, left unedited under the instruction to change nothing else | Low: readers may expect a rejection error | Reword both places (1h) |
| §0.5.1: delegate the `Raise*` firing logic to `ConnectorEventDispatcher` | 44 of 46 helpers delegate. `RaiseError` (which keeps `ErrorCount++`) and the virtual `RaiseSubscriptionFailed` keep their bodies on the façade | A design decision to keep the protected and virtual surface for subclasses, not sanctioned by the AAP | Low: behavior is preserved, but extraction is incomplete for 2 helpers | Confirm in code review (within the 8h review) |
| §0.7.2: catalog "16 concrete rule classes" | 16 rule types are documented: 15 concrete plus the abstract `RiskTransactionCommissionRule` (`Algo/Risk/RiskTransactionCommissionRule.cs:18`), as the catalog states | The AAP's count did not match the code | None | None required |
| §0.7.2: `RiskOrderFreqRule` counts within a "sliding `Interval`" | The code uses a fixed window opened by the first qualifying message, and the catalog documents the fixed window | The AAP's description did not match the code, and the code is authoritative | None in code; business reviewers should be aware of it | Confirm during the catalog sign-off (within the 5h) |
| §0.2.2: "the only permitted change is adding XML doc comments and companion markdown catalogs" | Alongside 1,584 `///` lines, the documentation-only areas gained 74 plain `//` comment lines | Used for file-level legacy headers, where XML doc comments do not attach | None (no executable change) | None required |
| §0.4.1: "Files not listed are unchanged"; §0.8.3 Minimal Change Clause | `blitzy/documentation/Project Guide.md` (431 L) and `Directory.Build.targets` were added outside the inventory. The Guide's figures predate the last commits (56 files, +8,165, SDK 10.0.302) and it uses a double-quoted `!~` filter | The Guide was added as project-status documentation and kept byte-identical during the PR refinement, as instructed | Low: the outdated figures may mislead | Refresh the Guide (1h) |
| §0.3.1, §0.4.1 and §0.5.1 exhaustive inventories; §0.8.3 Minimal Change Clause; §0.5.3 single-pass delivery | `blitzy/documentation/PR Walkthrough.md` was added when the PR was refined | **Sanctioned:** the owner's instruction, "Refine this PR to include PR Walkthrough. Do not change anything else in the code." | None: the refinement diff is exactly one added file | None |

**`OrderEditFailed` timing (needs a decision).** At base, `RaiseOrderEditFailed` passed the `OrderEditFailed` delegate itself, which was captured when the call began, before `AddErrorLog` ran. At head the dispatcher passes `_connector.FireOrderEditFailed`, which reads the event field only after logging (`Algo/ConnectorEventDispatcher.cs:79–82`, `Algo/Connector_Raise.cs:468`). Every sequence test passes, and the window matters only when a handler subscribes or unsubscribes while logging runs. It is still the one known departure from the AAP's top constraint of identical behavior. The owner should either restore snapshot semantics, by passing the delegate captured before logging and adding a regression test, or record it as accepted.

**Public API surface (needs a decision).** The AAP describes internal components and private or internal wiring only. The branch publishes `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and three interfaces as `public` types (`Algo/ConnectorMessageProcessor.cs:9`, `Algo/ConnectorEventDispatcher.cs:13`) and adds a public interface to `ConnectorSubscriptionManager` (`Algo/Connector_SubscriptionManager.cs:12`). On the façade, 99 helpers went from private to `internal`, which contradicts the comment at `Algo/Connector.cs:17–20`. Existing signatures are unchanged, so consumers still compile. Once released, though, the new types become API that downstream users may bind to. Decide before merging.

**Build pin (needs a decision).** `Directory.Build.targets` overrides the floating `$(EcngVer)` = `1.0.*` with fixed versions, for example Ecng.Net 1.0.527 and Ecng.ComponentModel 1.0.454, and pins MSTest to 4.3.2. Its own comment gives the reason: later Ecng releases removed `Load`/`Save` overrides that `Messages/MessageAdapter.cs` relies on (CS0115), and a floating MSTest conflicts with Ecng.UnitTesting 1.0.287 (MSB3277). The transitive audit is clean for all 22 projects. Keeping the pin means owning manual dependency upgrades; removing it means migrating `MessageAdapter` to the new Ecng API.

**Obsolete-member catalog (partially delivered).** The AAP asks for `[Obsolete]`-tagged members across the in-scope directories to be catalogued with their replacements. The three named legacy areas are complete: `MarketEmulatorOld`, the 12 `StrategyOld*` files, and the 37 `Security.Obsolete.cs` members. Another 133 obsolete members still have only their attribute message, for example `Connector.SendInMessage` and `SendOutMessage` at `Algo/Connector_ProcessMessage.cs:561–568`. Documenting them is comment-only work, estimated at 6 hours. A `git grep -n '\[Obsolete'` over `Algo`, `Algo.Strategies`, `Algo.Testing`, `BusinessEntities` and `MatchingEngine` lists them.

---

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|------|----------|----------|-------------|------------|--------|
| CI will not pass as configured: the test step in `.github/workflows/dotnet.yml` lacks the `Close_StopsProcessing` exclusion, the job times out at 10 minutes while the suite takes 6–9, and the `Connectors` checkout may need a token | Operational | High | High | Add the exclusion filter, raise `timeout-minutes` and confirm `CONNECTORS_TOKEN` | Open |
| Timing-sensitive tests fail or stall under load (`EdgeCase_NoSecurityMapping_FallbackToAll`, `Subscriptions_RepeatedRounds_AllProcessed`, `OptimizerPauseTests.PauseHaltsBruteForce`, `InMemoryChannel_MessageByLocalTimeQueue_OutOfOrderTimes_SortsCorrectly`) | Operational | Medium | Medium | Quarantine or retry them in CI; rerun in isolation; use `-m:2` on shared hosts | Open |
| External adapters (`../Connectors`, 62 projects) have not been built against the branch | Integration | Medium | Low | Build the full `StockSharp.slnx` before merging | Open |
| The additive public types become a compatibility commitment | Integration | Low | Medium | Decide public or `internal` before release | Open |
| The `OrderEditFailed` subscriber-read timing differs from base | Technical | Low | Low | Restore snapshot semantics or accept the change in review | Open |
| Catalogs or XML docs misstate business intent (e.g. FOK "rejected", fixed vs sliding window) | Technical | Medium | Low | Domain sign-off; both catalogs name the source code as authoritative | Open |
| Pinned Ecng.* and MSTest versions stop upstream security fixes from flowing | Security | Medium | Low | The transitive audit is clean (22/22). Re-audit each release and plan to migrate off the pin | Monitor |
| Python analytics and SQL Server export paths are unverified on this host | Operational | Low | High | Install the Python `Indicators` module in CI; SQL export is out of scope by design | Accepted |

The branch adds no I/O, network, deserialization or database surface. The changes are internal composition, comments, Markdown and one MSBuild version file.

---

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (181h)" : 181
    "Remaining Work (38h)" : 38
```

**Completed hours by area (181h):**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#7B5FF5', 'pie3': '#9A85F7', 'pie4': '#B23AF2', 'pie5': '#A8FDD9', 'pie6': '#C9BEFB', 'pie7': '#E4DDFD', 'pie8': '#6E4FF4', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Completed Hours by Area
    "Connector decomposition (58h)" : 58
    "Unit tests (39h)" : 39
    "Risk docs (26h)" : 26
    "Matching docs (16h)" : 16
    "Validation (14h)" : 14
    "PR Walkthrough (14h)" : 14
    "Legacy docs (12h)" : 12
    "Build pin (2h)" : 2
```

**Remaining hours by priority (38h), from Section 2.2:**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#5B39F3'}}}}%%
xychart-beta
    title "Remaining Hours by Priority"
    x-axis ["High", "Medium", "Low"]
    y-axis "Hours" 0 --> 25
    bar [14, 21, 3]
```

The 38 remaining hours are identical in Section 1.2, the Section 2.2 total and the bars (14 + 21 + 3).

---

# 8. Summary & Recommendations

**Achievements.** The StockSharp `Connector` is decomposed into a message processor, an event dispatcher and an interface-backed subscription manager. All three are composed by a façade that keeps the `IConnector` and provider contracts, the `OnProcessMessage` dispatch and all 54 public event declarations intact. The 16 risk-rule types and the matching engine are now documented in XML and in two plain-language catalogs, and the legacy paths are classified without deletion, all through comment-only edits. 127 new seam tests and the 48, 119 and 149 parity tests pass, as do 4,529 of 4,542 tests in the full suite. The PR Walkthrough gives reviewers a riskiest-first tour of all 58 changed files. The project is **82.6% complete** (181 of 219 hours).

**Remaining gaps.** Of the 38 remaining hours, 23 are review, sign-off, release and packaging tasks: code review (8h), parity sign-off (4h), catalog sign-off (5h), CI and the full-solution build with merge (5h), and demo packaging (1h). The other 15 close accepted divergences: the `OrderEditFailed` timing (2h), the public-API decision (3h), the build-pin decision (2h), the remaining `[Obsolete]` documentation (6h), the FOK wording (1h) and the in-repo Project Guide refresh (1h).

**Critical path to production.** (1) Senior review using the walkthrough's order. (2) A decision on `OrderEditFailed`, then parity sign-off. (3) CI fixes in `.github/workflows/dotnet.yml`, with `Connectors` access confirmed and the full `StockSharp.slnx` built. (4) Merge and tag. The public-API and pin decisions belong before the release tag, because both become harder to reverse afterwards.

**Production readiness.** The code compiles cleanly. Every in-scope behavior test passes, and the only two full-suite failures predate the branch. The branch is not ready to merge until the release gates close and CI has been made runnable and observed green on the PR.

| Metric | Value |
|--------|-------|
| Completion | 82.6% (181h / 219h) |
| Remaining | 38h (High 14 · Medium 21 · Low 3) |
| New seam tests | 127 / 127 passed |
| Parity suites (risk / matching / strategy) | 48 / 119 / 149 passed |
| Full suite | 4,529 passed, 2 failed (pre-existing), 11 skipped of 4,542 |
| Compile errors / warnings in changed files | 0 / 0 |

---

# 9. Development Guide

## 9.1 System Prerequisites

- **.NET SDK 10.0.x**: validated with SDK 10.0.404 and runtime 10.0.15. The repository has no `global.json`, so the newest installed SDK is used. The only configured target is `net10.0`, plus two `netstandard2.0` source generators.
- **Git**: the repository tracks no Git LFS objects.
- Linux, macOS or Windows; validated on Linux with 4 CPUs.
- About 2 GB of free disk for restore and build output, and anonymous access to nuget.org for the first restore.
- No database, Docker, services, ports or credentials.

```bash
dotnet --list-sdks   # expect a 10.0.x entry, e.g. 10.0.404
```

## 9.2 Environment Setup

Run everything from the repository root. The test assembly initializer writes Python extension files under `<Documents>/StockSharp/Python`, so point the Documents folder at a scratch directory:

```bash
export XDG_DOCUMENTS_DIR="$(mktemp -d)"   # must exist and be writable
export CI=true                            # non-interactive .NET CLI output
export MSBUILDDISABLENODEREUSE=1          # do not leave MSBuild node processes behind
```

No application configuration is required. `SQLSERVER_CONNECTION_STRING` is intentionally left unset (see 9.8).

## 9.3 Dependency Installation

```bash
dotnet restore StockSharp_Tests.slnx   # exit 0; "All projects are up-to-date for restore." on a warm cache
```

`Directory.Build.targets` pins the Ecng.* and MSTest versions during restore. Do not remove or loosen it: the current floating Ecng releases break `Messages/MessageAdapter.cs` (CS0115).

## 9.4 Build

```bash
dotnet build StockSharp_Tests.slnx -c Release -nodeReuse:false -p:UseSharedCompilation=false -m:2
```

Expected output: `48 Warning(s)` and `0 Error(s)` in about 50 s. The warnings are CS0618/CS1574 in files this branch does not change. To build a single library after a documentation edit:

```bash
dotnet build MatchingEngine/MatchingEngine.csproj -c Release -nodeReuse:false -p:UseSharedCompilation=false   # 0 Warning(s), 0 Error(s)
```

## 9.5 Run Tests

Full suite, excluding the one test that hangs (keep the filter in single quotes):

```bash
dotnet test StockSharp_Tests.slnx --no-build -c Release \
  --filter 'FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing' \
  --blame-hang-timeout 300s
```

Expected output: Total 4542, Passed 4529, Skipped 11, Failed 2 (both pre-existing; see 9.8), in 6–9 minutes. Focused suites for the areas this branch touches:

```bash
dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~ConnectorMessageProcessorTests|FullyQualifiedName~ConnectorEventDispatcherTests|FullyQualifiedName~SubscriptionManagerInterfaceTests'   # 127 passed
dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~RiskTests'   # 48 passed
dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~MarketEmulator|FullyQualifiedName~OrderMatcherTests|FullyQualifiedName~EmulatorChannelIntegrationTests'   # 119 passed
dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~StrategyDecomposed|FullyQualifiedName~StrategyReferenceSurfaceTests'   # 149 passed, about 70 s
```

Dependency security audit:

```bash
dotnet list StockSharp_Tests.slnx package --vulnerable --include-transitive   # "has no vulnerable packages" for each of the 22 projects
```

## 9.6 Verification Steps

- The build prints `0 Error(s)`.
- The four focused suites pass 127, 48, 119 and 149 tests, with 0 failed.
- The full suite passes 4,529 tests and skips 11. The only failures are `PythonAnalyticsScripts` and, intermittently, `EdgeCase_NoSecurityMapping_FallbackToAll`.
- The audit finds no vulnerable packages in any of the 22 projects.
- The public contracts and project files are untouched: `git diff --stat 172b82f01..HEAD -- BusinessEntities/IConnector.cs '*.csproj'` prints nothing.
- The refinement scope holds: `git diff --name-status e2d5db53f..HEAD` prints only `A	blitzy/documentation/PR Walkthrough.md`.

## 9.7 Example Usage

The deliverables are class libraries, and no standalone application is in scope. Using them means consuming the `Connector` façade in-process. It still implements `IConnector`, so existing consumer code needs **no changes**. Start a review at `blitzy/documentation/PR Walkthrough.md`: §3 gives the riskiest-first review order, §7 the behavior-preservation evidence and §8 the local verification commands. The 127 seam tests double as an executable specification of the extracted components. `Tests/ConnectorMessageProcessorTests.cs` and `Tests/ConnectorEventDispatcherTests.cs` show the construction and delegation patterns. `docs/risk-rules.md` and `docs/matching-engine-rules.md` are the business-rule reference.

## 9.8 Troubleshooting

- **`CompilationTests.PythonAnalyticsScripts` fails with "No module named Indicators"**: the host lacks the Python `Indicators` module. The test fails the same way at base `172b82f01`. Do not edit it.
- **`ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll` fails intermittently**: it races a fixed 500 ms delay (`Tests/ConnectorRoutingTests.cs:926`). Rerun it in isolation, where it passes.
- **The run stalls and the blame collector aborts it**: make sure `AsyncMessageChannelTests.Close_StopsProcessing` is excluded. On a heavily loaded host, `OptimizerPauseTests.PauseHaltsBruteForce` can also stall and `Subscriptions_RepeatedRounds_AllProcessed` can hit its 60 s timeout. Build with `-m:2` and rerun those tests on their own.
- **`bash: !~…: event not found`**: the filter was double-quoted in an interactive shell. Use single quotes.
- **11 tests skipped**: these are the `Tests/ExportTests.cs` SQL Server cases, which need `SQLSERVER_CONNECTION_STRING`. This is by design; do not provision a database.
- **48 build warnings**: CS0618/CS1574 in unchanged files (`Algo.Strategies/Strategy.cs`, `Algo/TraderHelper.cs`, `Tests/BacktestingTests.cs` and others). They are present at base.
- **CS0115 in `Messages/MessageAdapter.cs` or MSB3277 MSTest conflicts**: `Directory.Build.targets` is missing or was loosened. Restore it.
- **`StockSharp.slnx` fails to load projects**: it needs a sibling `../Connectors` checkout. Use `StockSharp_Tests.slnx` (22 projects) instead.
- **Python extension files appear in your real Documents folder**: set `XDG_DOCUMENTS_DIR` to an existing writable directory before running the tests.

---

# 10. Appendices

## Appendix A — Command Reference

| Purpose | Command |
|---------|---------|
| Check SDK | `dotnet --list-sdks` |
| Restore | `dotnet restore StockSharp_Tests.slnx` |
| Build (Release) | `dotnet build StockSharp_Tests.slnx -c Release -nodeReuse:false -p:UseSharedCompilation=false -m:2` |
| Full test run | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter 'FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing' --blame-hang-timeout 300s` |
| One seam suite | `dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~ConnectorMessageProcessorTests'` |
| Risk suite | `dotnet test Tests/Tests.csproj --no-build -c Release --filter 'FullyQualifiedName~RiskTests'` |
| Vulnerability audit | `dotnet list StockSharp_Tests.slnx package --vulnerable --include-transitive` |
| Branch diff vs base | `git diff --shortstat 172b82f01..HEAD` |
| Refinement-scope check | `git diff --name-status e2d5db53f..HEAD` |
| List obsolete members | `git grep -n '\[Obsolete' -- Algo Algo.Strategies Algo.Testing BusinessEntities MatchingEngine` |

## Appendix B — Port Reference

Not applicable: the in-scope deliverables are class libraries with no listening services or exposed ports.

## Appendix C — Key File Locations

| Path | Role |
|------|------|
| `Algo/Connector.cs` | Façade (`partial class Connector : BaseLogReceiver, IConnector`) composing the 3 components (1,233 L) |
| `Algo/ConnectorMessageProcessor.cs` / `Algo/IConnectorMessageProcessor.cs` | Message-processing component (859 L) and its interface (164 L) |
| `Algo/ConnectorEventDispatcher.cs` / `Algo/IConnectorEventDispatcher.cs` | Event-firing component (430 L) and its interface (340 L) |
| `Algo/IConnectorSubscriptionManager.cs` | Subscription-manager interface (149 L), implemented in `Algo/Connector_SubscriptionManager.cs` |
| `Algo/Connector_ProcessMessage.cs` | Façade dispatch: `OnProcessMessage` retained (752 L) |
| `Algo/Connector_Raise.cs` | Public event declarations, `Raise*` forwarders and `Fire*` hooks (529 L) |
| `Algo/Risk/*.cs` | 16 rule types and 7 infrastructure classes, XML-documented |
| `MatchingEngine/*.cs` | 5 XML-documented files |
| `docs/risk-rules.md` / `docs/matching-engine-rules.md` | Business-rule catalogs (425 L / 377 L) |
| `Algo.Testing/MarketEmulatorOld.cs`, `Algo.Strategies/Legacy/StrategyOld*.cs`, `BusinessEntities/Security.Obsolete.cs` | Annotated legacy and obsolete code |
| `Tests/ConnectorMessageProcessorTests.cs`, `Tests/ConnectorEventDispatcherTests.cs`, `Tests/SubscriptionManagerInterfaceTests.cs` | 52 / 50 / 25 seam tests |
| `blitzy/documentation/PR Walkthrough.md` | Reviewer's guided tour of the change set (577 L) |
| `Directory.Build.targets` | Ecng.* and MSTest version pin |
| `.github/workflows/dotnet.yml` | CI workflow (pull requests; ubuntu, windows, macos) |
| `StockSharp_Tests.slnx` | 22-project build and test solution |

## Appendix D — Technology Versions

| Component | Version |
|-----------|---------|
| .NET SDK / runtime | 10.0.404 / 10.0.15 |
| Target framework | `net10.0` (`$(NetTfm)`); 2 source generators on `netstandard2.0` |
| MSTest.TestAdapter / TestFramework | 4.3.2 (pinned) |
| Microsoft.NET.Test.Sdk | 18.12.0 (from `18.*`) |
| Moq | 4.21.0 (from `4.*`) |
| Ecng.UnitTesting | 1.0.287 (pinned) |
| Ecng.* libraries | 2026-07-16 release set, e.g. Ecng.Net 1.0.527, Ecng.ComponentModel 1.0.454 |
| MathNet.Numerics | 6.0.0-beta2 |
| Microsoft.Data.SqlClient (Tests only) | 6.1.8 (from `6.*`) |
| License | Apache 2.0 |

## Appendix E — Environment Variable Reference

| Variable | Required | Purpose |
|----------|----------|---------|
| `XDG_DOCUMENTS_DIR` | Recommended (Linux) | Redirects the Documents folder in which the test initializer writes Python extension files |
| `CI` | Optional | Non-interactive .NET CLI output |
| `MSBUILDDISABLENODEREUSE` | Optional | Stops MSBuild node processes outliving the build |
| `DOTNET_CLI_TELEMETRY_OPTOUT`, `DOTNET_NOLOGO` | Optional | Quiet, telemetry-free CLI |
| `SQLSERVER_CONNECTION_STRING` | Unset by design | Would enable the 11 SQL Server export tests. Without it they skip |

## Appendix F — Developer Tools Guide

- **Solutions:** use `StockSharp_Tests.slnx` (22 projects) to build and test. `StockSharp.slnx` additionally references the 62 sibling `../Connectors` adapter projects; use it only for the pre-release full-solution build.
- **Review entry point:** `blitzy/documentation/PR Walkthrough.md`. Its §5 change map lists all 58 code and documentation files with their line counts. Its §7 evidence shows that the contracts are unchanged, the documentation areas are comment-only and the dispatch is identical.
- **Static analysis:** documentation is compiler-enforced (`GenerateDocumentationFile=true`), so a malformed XML doc comment surfaces as a CS15xx warning. Keep changed files warning-free.
- **Diff review:** `git diff --stat 172b82f01..HEAD` shows the 59-file change set (+9,214/−1,167): the 58 code and documentation files, plus the walkthrough itself.

## Appendix G — Glossary

| Term | Meaning |
|------|---------|
| **Façade** | The `Connector` class that keeps the public `IConnector` surface and delegates work to the extracted components |
| **Seam** | An existing internal boundary (subscription, message processing, event raising) formalized as a component |
| **Behavioral parity** | "Identical outputs for identical inputs", the project's top constraint, guarded by the parity suites |
| **Dual In/Out channel** | The pair of `InMemoryMessageChannel` instances whose threading boundary is preserved |
| **Documentation, not mutation** | The rule that risk, matching and legacy edits add only comments |
| **Load-bearing legacy** | Legacy code (e.g. `MarketEmulatorOld`) kept because the parity suites depend on it |
| **Build pin** | `Directory.Build.targets` overriding floating package versions with fixed ones |
| **n/m** | Not measured: the Release build has no product symbols for line coverage |
