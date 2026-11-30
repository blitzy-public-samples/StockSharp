# PR Walkthrough — Connector Decomposition and Business-Rule Documentation

## 1. Summary

This pull request restructures the StockSharp trading-platform core without changing what it does. It breaks the `Connector` god object — one `partial class` spread over four files totalling 4,252 lines at the base — into three interface-backed components for message processing, event dispatch and subscription management. The existing `Connector` façade composes those components and still implements `IConnector` unchanged. The PR also writes down the implicit business rules of the pre-trade risk engine and the matching engine in plain language, as XML doc comments in the code and as two Markdown catalogs under `docs/`. It classifies the legacy `MarketEmulatorOld`, `StrategyOld*` and `Security.Obsolete` code as legacy-but-preserve, adding documentation only. Finally, it adds 127 unit tests that exercise the extracted seams directly. No behavior change is intended, and the parity suites that guard behavior pass.

| | |
|---|---|
| **Base** | `172b82f01d93a1b2b76dc0b5f13635eb69867a6f` |
| **Head** | `e2d5db53ffa238a6f19ef7ee01e132c4f63c2b31` |
| **Diff** | 58 files changed, 8,637 insertions(+), 1,167 deletions(−): 12 added, 46 modified, none deleted or renamed |
| **Commits** | 16 ([§12](#12-commit-history)) |
| **Specification** | Agent Action Plan (AAP) |
| **Companion document** | [Project Guide](Project%20Guide.md) (status, hours and human tasks) |

> Every figure in this walkthrough comes from `git diff 172b82f01..e2d5db53f` (with `--shortstat`, `--numstat` or `--name-status`), from commands run on the head commit, or from the test runs reported in [§8](#8-how-to-verify-locally). The figures describe the PR before this walkthrough was added.

## Contents

1. [Summary](#1-summary)
2. [At a glance](#2-at-a-glance)
3. [Recommended review order](#3-recommended-review-order)
4. [Architecture before and after](#4-architecture-before-and-after)
5. [Change map](#5-change-map)
6. [Area walkthroughs](#6-area-walkthroughs)
7. [Behavior-preservation evidence](#7-behavior-preservation-evidence)
8. [How to verify locally](#8-how-to-verify-locally)
9. [Review hotspots and risks](#9-review-hotspots-and-risks)
10. [What did not change](#10-what-did-not-change)
11. [Known pre-existing issues](#11-known-pre-existing-issues)
12. [Commit history](#12-commit-history)

## 2. At a glance

| Area | Files | Added | Modified | + | − | Nature of change |
|------|------:|------:|---------:|--:|--:|------------------|
| [Connector decomposition](#61-connector-decomposition) | 9 | 5 | 4 | 2,218 | 1,162 | Structural code change |
| [Risk engine](#62-risk-engine) (23 `Algo/Risk/*.cs` + `docs/risk-rules.md`) | 24 | 1 | 23 | 1,281 | 0 | Documentation only |
| [Matching engine](#63-matching-engine) (5 `MatchingEngine/*.cs` + `docs/matching-engine-rules.md`) | 6 | 1 | 5 | 767 | 4 | Documentation only |
| [Legacy and obsolete code](#64-legacy-and-obsolete-code) | 14 | 0 | 14 | 415 | 1 | Documentation only |
| [Tests](#65-tests) | 3 | 3 | 0 | 3,484 | 0 | New unit tests |
| [Build](#66-build-pin-directorybuildtargets) (`Directory.Build.targets`) | 1 | 1 | 0 | 41 | 0 | Package-version pin |
| [PR documentation](#67-project-guide) (`blitzy/documentation/Project Guide.md`) | 1 | 1 | 0 | 431 | 0 | Status report |
| **Total** | **58** | **12** | **46** | **8,637** | **1,167** | |

Within the documentation-only areas, the code files account for +856/−0 (Risk), +390/−4 (MatchingEngine) and +415/−1 (legacy); the two catalogs add 425 and 377 lines. Every deleted line in those areas is an XML doc-comment line that was rewritten ([§7](#7-behavior-preservation-evidence)).

## 3. Recommended review order

Review the riskiest changes first. Steps 1–3 contain every change to production code. In the table, plain statements were verified for this walkthrough, and "Confirm" marks what the reviewer should check.

| Step | Files | What to check |
|-----:|-------|---------------|
| 1 | [`Algo/Connector_ProcessMessage.cs`](../../Algo/Connector_ProcessMessage.cs) + [`Algo/ConnectorMessageProcessor.cs`](../../Algo/ConnectorMessageProcessor.cs) | **Dispatch order.** `OnProcessMessage` keeps its preamble (verbose log, `ProcessTimeInterval`, `await RaiseNewMessage`) ahead of `switch (message.Type)`. The 20 `case` labels and the `default` branch (`CandleMessage`, then any `ISubscriptionIdMessage`) are in base order, and each calls the same-named method on `_messageProcessor`, awaited exactly where the base awaited. Exceptions are still caught and routed to `RaiseError`. Confirm that each handler body in `ConnectorMessageProcessor` matches the private `Process*Message` method removed from the partial, with façade state now reached through `_connector`. |
| 2 | [`Algo/Connector_Raise.cs`](../../Algo/Connector_Raise.cs) + [`Algo/ConnectorEventDispatcher.cs`](../../Algo/ConnectorEventDispatcher.cs) | **Event sequence.** All 54 `public event` declarations remain on the façade, unchanged. Each `Raise*` helper is now a one-line forward to `_eventDispatcher`, and the dispatcher fires the events through the façade's internal `Fire*` hooks (`Event?.Invoke(...)`). `RaiseError` is still `protected`, and `RaiseSubscriptionFailed` is still `protected virtual`. Confirm that every dispatcher method fires, logs and updates `ConnectionState` and counters in the same order as the removed body. |
| 3 | [`Algo/Connector.cs`](../../Algo/Connector.cs), [`Algo/IConnectorSubscriptionManager.cs`](../../Algo/IConnectorSubscriptionManager.cs), [`Algo/Connector_SubscriptionManager.cs`](../../Algo/Connector_SubscriptionManager.cs), the two other interfaces | **Wiring.** The constructor builds `_messageProcessor` and `_eventDispatcher` right after `_subscriptionManager`, so every injected dependency already exists. `_subscriptionManager` is retyped to the interface (same instance). Six private helpers in `Connector.cs` and `Connector_ProcessMessage.cs` are widened to `internal` ([§4](#4-architecture-before-and-after)), and no public or protected signature changes. The `InMemoryMessageChannel` In/Out lines are untouched. `ConnectorSubscriptionManager` only gains `: IConnectorSubscriptionManager`. Confirm that the widened members are acceptable as assembly-internal surface. |
| 4 | The three new `Tests/*.cs` files | **Seam coverage.** The tests call the components directly and also drive the real façade to assert dispatch and event order. The processor and dispatcher suites dispose every façade they create in `[TestCleanup]`. Confirm that the assertions pin the ordering you care about ([§6.5](#65-tests)). |
| 5 | `Algo/Risk/*.cs`, `MatchingEngine/*.cs`, `Algo.Testing/MarketEmulatorOld.cs`, `Algo.Strategies/Legacy/StrategyOld*.cs`, `BusinessEntities/Security.Obsolete.cs` | **Comments only.** Run the command in [§7](#7-behavior-preservation-evidence), which prints nothing when only comment and blank lines changed. Then spot-check that the doc comments describe the code beside them. |
| 6 | [`docs/risk-rules.md`](../../docs/risk-rules.md), [`docs/matching-engine-rules.md`](../../docs/matching-engine-rules.md) | **Business accuracy.** The catalogs are reverse-engineered from the source. Check each stated condition and action against the code, and route the wording to a domain owner for sign-off. |
| 7 | [`Directory.Build.targets`](../../Directory.Build.targets), [`Project Guide`](Project%20Guide.md) | **Build pin and status report.** Decide whether the package-version pin belongs in this PR ([§6.6](#66-build-pin-directorybuildtargets)). Read the Project Guide for status, knowing that some of its diff figures are superseded here ([§6.7](#67-project-guide)). |

## 4. Architecture before and after

**Before.** `Connector` was one `partial class Connector : BaseLogReceiver, IConnector` spread over four files. Message handling (`OnProcessMessage` plus 27 private `Process*Message` methods: 22 dispatched by the switch and 5 execution sub-handlers) and event firing (the public events plus private `Raise*` bodies) lived directly in the class. Two collaborators were already composed as private fields: `_entityCache` (`EntityCache`) and `_subscriptionManager` (`ConnectorSubscriptionManager`, a standalone public class in `Connector_SubscriptionManager.cs`).

**After.** `Connector` remains the façade and the only `IConnector` implementation. It holds four private fields, `_entityCache`, `_subscriptionManager`, `_messageProcessor` and `_eventDispatcher`, the last three typed as the new interfaces, and delegates to them.

```mermaid
flowchart TB
    subgraph Before["Before: one partial class in four files, 4,252 lines"]
        B0["Connector.cs<br/>partial class Connector : BaseLogReceiver, IConnector"]
        B1["Connector_ProcessMessage.cs<br/>OnProcessMessage switch + private Process*Message bodies"]
        B2["Connector_Raise.cs<br/>public events + private Raise* bodies"]
        B3["Connector_SubscriptionManager.cs<br/>class ConnectorSubscriptionManager"]
        B4["EntityCache"]
        B0 --- B1
        B0 --- B2
        B0 -->|"_subscriptionManager"| B3
        B0 -->|"_entityCache"| B4
    end
    subgraph After["After: Connector facade composing three interface-backed components"]
        F["Connector facade<br/>IConnector members, 54 public events,<br/>OnProcessMessage switch, Raise* forwarders, Fire* hooks"]
        M["ConnectorMessageProcessor<br/>: IConnectorMessageProcessor"]
        E["ConnectorEventDispatcher<br/>: IConnectorEventDispatcher"]
        S["ConnectorSubscriptionManager<br/>: IConnectorSubscriptionManager"]
        C["EntityCache"]
        F -->|"_messageProcessor"| M
        F -->|"_eventDispatcher"| E
        F -->|"_subscriptionManager"| S
        F -->|"_entityCache"| C
        M -.->|"injected"| C
        M -.->|"injected"| S
        E -.->|"injected"| S
        M -.->|"calls Raise* and internal helpers"| F
        E -.->|"calls Fire* hooks"| F
    end
    Before ==>|"composition and delegation, behavior preserved"| After
```

An inbound message now takes this path. The façade's `OnProcessMessage` runs the preamble and selects the case. `_messageProcessor.Process*Message` updates the entity cache and the subscription manager as the message requires, then calls a façade `Raise*` helper. That helper forwards to `_eventDispatcher.Raise*`, which logs and updates state as before and calls the façade's `Fire*` hook, which invokes the public event.

| Stays on the façade | Moves to a component |
|---------------------|----------------------|
| The `IConnector` and provider-interface implementation and every public member signature | Handler bodies → `ConnectorMessageProcessor` (22 public methods on `IConnectorMessageProcessor`, plus the 5 execution sub-handlers as private methods) |
| The 54 public event declarations (C# events can only be raised by their declaring type) | Event-firing orchestration (logging, state transitions, counters, subscription fan-out) → `ConnectorEventDispatcher` (44 methods on `IConnectorEventDispatcher`) |
| `OnProcessMessage`, its preamble and its `switch` | — |
| The `InMemoryMessageChannel` In/Out threading boundary | — |
| `protected RaiseError` and `protected virtual RaiseSubscriptionFailed`, the override points for derived classes | — |
| `ConnectorSubscriptionManager` keeps its code | It now implements `IConnectorSubscriptionManager` (20 members) |

The components reach back into the façade through `internal` members and its existing public API. The `internal` members are:

- 36 `Raise*` forwarders;
- 38 `Fire*` invoker hooks: 37 in `Connector_Raise.cs`, plus `FireSecuritiesRemoved` in `Connector.cs`;
- 16 `*Event` delegate accessors;
- the `RaiseErrorCore` and `RaiseSubscriptionFailedCore` bridges;
- `ApplySubscriptionManagerActionsAsync`;
- six helpers widened from `private`: the `ConnectionState` setter, `GetPosition`, `EnsureGetSecurityAsync`, `GetSecurityAsync`, `ProcessSubscriptionResult` and `GetPortfolio`.

**Design rules.** The Agent Action Plan (AAP) sets seven transformation rules (§0.2.2). This is where each one shows in the diff:

| Rule | Where it shows |
|------|----------------|
| Façade preservation | `Connector` still implements `IConnector`, and its public and protected signatures and event declarations are unchanged ([§7](#7-behavior-preservation-evidence) checks 1 and 4). |
| Composition over inheritance | The components are private fields that the façade delegates to, like the existing `_entityCache` and `_subscriptionManager`. `ConnectorMessageProcessor` and `ConnectorEventDispatcher` derive only from their own interfaces, and no base class is introduced. |
| Interface segregation | Each component has one focused interface, mirroring the matching engine's existing `IOrderMatcher`, `IOrderBook`, `IMarginController`, `IStopOrderManager`, `IPortfolioManager` and `IOrderLifecycleManager`. |
| Order preservation | The `OnProcessMessage` case and handler sequence is identical to the base ([§7](#7-behavior-preservation-evidence) check 3). Each dispatcher method must keep the order of the `Raise*` body it replaced. That is review step 2 in [§3](#3-recommended-review-order), and the dispatcher tests assert the firing order of the multi-event helpers. |
| Documentation, not mutation | The risk, matching-engine and legacy files change by comment lines only ([§7](#7-behavior-preservation-evidence) check 2). |
| Strategy pattern preserved | `IRiskRule.ProcessMessage(Message)` is unchanged: `Algo/Risk` gains comment lines only ([§7](#7-behavior-preservation-evidence) check 2, [§6.2](#62-risk-engine)). |
| Namespace stability | Every new production type is in `StockSharp.Algo`, and the new tests are in `StockSharp.Tests` ([§7](#7-behavior-preservation-evidence) check 5). |

## 5. Change map

Every file in the diff appears exactly once below. **St** is the `--name-status` code (A = added, M = modified), and **+** / **−** come from `git diff --numstat 172b82f01..e2d5db53f`.

### 5.1 Connector decomposition — 9 files, +2,218 / −1,162

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Algo/Connector.cs`](../../Algo/Connector.cs) | M | 41 | 6 | Façade wiring. Declares `_messageProcessor` and `_eventDispatcher`, retypes `_subscriptionManager` to `IConnectorSubscriptionManager`, constructs the components and adds `FireSecuritiesRemoved`. Widens the `ConnectionState` setter, `GetPosition`, `EnsureGetSecurityAsync` and `GetSecurityAsync` from `private` to `internal`. |
| [`Algo/Connector_ProcessMessage.cs`](../../Algo/Connector_ProcessMessage.cs) | M | 25 | 830 | Keeps `OnProcessMessage` and its switch, with every case now calling `_messageProcessor`. The handler bodies are removed. `ProcessSubscriptionResult` and `GetPortfolio(name, changePortfolio, out isNew)` are widened to `internal`. |
| [`Algo/Connector_Raise.cs`](../../Algo/Connector_Raise.cs) | M | 209 | 325 | Keeps all 54 public events. The `Raise*` bodies become forwards to `_eventDispatcher`. Adds the 16 `*Event` accessors, 37 `Fire*` hooks and the `RaiseErrorCore`/`RaiseSubscriptionFailedCore` bridges. |
| [`Algo/Connector_SubscriptionManager.cs`](../../Algo/Connector_SubscriptionManager.cs) | M | 1 | 1 | `ConnectorSubscriptionManager` now declares `: IConnectorSubscriptionManager`. Nothing else changes. |
| [`Algo/ConnectorMessageProcessor.cs`](../../Algo/ConnectorMessageProcessor.cs) | A | 859 | 0 | New component holding the inbound handler bodies moved out of `Connector_ProcessMessage.cs`. |
| [`Algo/IConnectorMessageProcessor.cs`](../../Algo/IConnectorMessageProcessor.cs) | A | 164 | 0 | New interface with 22 handler methods, declared in dispatch order. |
| [`Algo/ConnectorEventDispatcher.cs`](../../Algo/ConnectorEventDispatcher.cs) | A | 430 | 0 | New component holding the event-firing logic moved out of `Connector_Raise.cs`. |
| [`Algo/IConnectorEventDispatcher.cs`](../../Algo/IConnectorEventDispatcher.cs) | A | 340 | 0 | New interface with 44 `Raise*` methods. |
| [`Algo/IConnectorSubscriptionManager.cs`](../../Algo/IConnectorSubscriptionManager.cs) | A | 149 | 0 | New interface extracted from the existing public surface of `ConnectorSubscriptionManager`: 6 properties and 14 methods. |

### 5.2 Risk engine — 24 files, +1,281 / −0

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Algo/Risk/IRiskManager.cs`](../../Algo/Risk/IRiskManager.cs) | M | 27 | 0 | Docs: the manager contract, which evaluates the configured rules per message and returns those that activate. |
| [`Algo/Risk/IRiskRule.cs`](../../Algo/Risk/IRiskRule.cs) | M | 29 | 0 | Docs: the `ProcessMessage(Message)` strategy hook, `Action`, `Reset` and persistence. |
| [`Algo/Risk/IRiskRuleProvider.cs`](../../Algo/Risk/IRiskRuleProvider.cs) | M | 19 | 0 | Docs: the marker provider that lists the available rule types. |
| [`Algo/Risk/RiskActions.cs`](../../Algo/Risk/RiskActions.cs) | M | 21 | 0 | Docs: the three actions and how each is enforced. |
| [`Algo/Risk/RiskManager.cs`](../../Algo/Risk/RiskManager.cs) | M | 40 | 0 | Docs: rules are evaluated in list order, every activated rule is returned, and a `Reset` message clears state. |
| [`Algo/Risk/RiskMessageAdapter.cs`](../../Algo/Risk/RiskMessageAdapter.cs) | M | 86 | 0 | Docs: how actions are enforced on the message flow (trading block and auto-unblock, cancel and close-positions messages). |
| [`Algo/Risk/RiskRule.cs`](../../Algo/Risk/RiskRule.cs) | M | 51 | 0 | Docs: the shared base, covering `Action`, `Title`, save/load and change notification. |
| [`Algo/Risk/RiskCommissionRule.cs`](../../Algo/Risk/RiskCommissionRule.cs) | M | 42 | 0 | Docs: the currently reported commission against a signed limit. |
| [`Algo/Risk/RiskErrorRule.cs`](../../Algo/Risk/RiskErrorRule.cs) | M | 35 | 0 | Docs: a cumulative error count against `Count`. |
| [`Algo/Risk/RiskOrderCommissionRule.cs`](../../Algo/Risk/RiskOrderCommissionRule.cs) | M | 14 | 0 | Docs: accumulated order-execution commission. |
| [`Algo/Risk/RiskOrderErrorRule.cs`](../../Algo/Risk/RiskOrderErrorRule.cs) | M | 40 | 0 | Docs: consecutive order failures against `Count`. |
| [`Algo/Risk/RiskOrderFreqRule.cs`](../../Algo/Risk/RiskOrderFreqRule.cs) | M | 55 | 0 | Docs: order count inside a fixed `Interval` window. |
| [`Algo/Risk/RiskOrderPriceRule.cs`](../../Algo/Risk/RiskOrderPriceRule.cs) | M | 30 | 0 | Docs: order price against a threshold, inclusive. |
| [`Algo/Risk/RiskOrderVolumeRule.cs`](../../Algo/Risk/RiskOrderVolumeRule.cs) | M | 34 | 0 | Docs: order volume against a threshold, inclusive. |
| [`Algo/Risk/RiskPnLRule.cs`](../../Algo/Risk/RiskPnLRule.cs) | M | 45 | 0 | Docs: PnL against a signed target or limit, with a seeded baseline. |
| [`Algo/Risk/RiskPositionSizeRule.cs`](../../Algo/Risk/RiskPositionSizeRule.cs) | M | 40 | 0 | Docs: position size against a signed long or short cap. |
| [`Algo/Risk/RiskPositionTimeRule.cs`](../../Algo/Risk/RiskPositionTimeRule.cs) | M | 41 | 0 | Docs: how long a position has been open, against `Time`. |
| [`Algo/Risk/RiskSlippageRule.cs`](../../Algo/Risk/RiskSlippageRule.cs) | M | 40 | 0 | Docs: execution slippage against a signed limit, strict comparison. |
| [`Algo/Risk/RiskTradeCommissionRule.cs`](../../Algo/Risk/RiskTradeCommissionRule.cs) | M | 15 | 0 | Docs: accumulated own-trade commission. |
| [`Algo/Risk/RiskTradeFreqRule.cs`](../../Algo/Risk/RiskTradeFreqRule.cs) | M | 46 | 0 | Docs: own-trade count inside a fixed `Interval` window. |
| [`Algo/Risk/RiskTradePriceRule.cs`](../../Algo/Risk/RiskTradePriceRule.cs) | M | 28 | 0 | Docs: own-trade price against a threshold, inclusive. |
| [`Algo/Risk/RiskTradeVolumeRule.cs`](../../Algo/Risk/RiskTradeVolumeRule.cs) | M | 31 | 0 | Docs: own-trade volume against a threshold, inclusive. |
| [`Algo/Risk/RiskTransactionCommissionRule.cs`](../../Algo/Risk/RiskTransactionCommissionRule.cs) | M | 47 | 0 | Docs: the abstract base that accumulates a commission total for the two rules above it. |
| [`docs/risk-rules.md`](../../docs/risk-rules.md) | A | 425 | 0 | New plain-language risk-rule catalog. |

### 5.3 Matching engine — 6 files, +767 / −4

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`MatchingEngine/EmulatedPortfolioManager.cs`](../../MatchingEngine/EmulatedPortfolioManager.cs) | M | 69 | 0 | Docs: in-memory emulated portfolios and positions, money identities, trade application, blocked money and unrealized PnL. |
| [`MatchingEngine/MarginController.cs`](../../MatchingEngine/MarginController.cs) | M | 62 | 0 | Docs: required margin, the "Insufficient funds" rejection, margin level, margin call and stop-out. |
| [`MatchingEngine/OrderBook.cs`](../../MatchingEngine/OrderBook.cs) | M | 107 | 3 | Docs: price levels that mix synthesized depth with user orders, and the bid/ask ordering. Three summary/remarks lines are rewritten. |
| [`MatchingEngine/OrderMatcher.cs`](../../MatchingEngine/OrderMatcher.cs) | M | 101 | 1 | Docs: the post-only rejection, market and limit matching, the fill-or-kill pre-scan and the time-in-force handling. One summary line is rewritten. |
| [`MatchingEngine/StopOrderManager.cs`](../../MatchingEngine/StopOrderManager.cs) | M | 51 | 0 | Docs: the per-security index, `CheckPrice` triggering and the single-lock concurrency invariant. |
| [`docs/matching-engine-rules.md`](../../docs/matching-engine-rules.md) | A | 377 | 0 | New plain-language matching-engine catalog. |

### 5.4 Legacy and obsolete code — 14 files, +415 / −1

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Algo.Testing/MarketEmulatorOld.cs`](../../Algo.Testing/MarketEmulatorOld.cs) | M | 31 | 1 | Class doc for the V1 emulator: what it does, why it is legacy and why it is retained. One summary line is rewritten. |
| [`Algo.Strategies/Legacy/StrategyOld.cs`](../../Algo.Strategies/Legacy/StrategyOld.cs) | M | 37 | 0 | Class remarks: what the monolith did, which modern collaborators supersede it and which parity suites keep it load-bearing. Also adds summaries on its nested helper types. |
| [`Algo.Strategies/Legacy/StrategyOld_Extensions.cs`](../../Algo.Strategies/Legacy/StrategyOld_Extensions.cs) | M | 6 | 0 | Fragment header comment: order-creation and convenience helpers. |
| [`Algo.Strategies/Legacy/StrategyOld_HighLevel.cs`](../../Algo.Strategies/Legacy/StrategyOld_HighLevel.cs) | M | 6 | 0 | Fragment header comment: the high-level trading API. |
| [`Algo.Strategies/Legacy/StrategyOld_MarketDataProvider.cs`](../../Algo.Strategies/Legacy/StrategyOld_MarketDataProvider.cs) | M | 7 | 0 | Fragment header comment: the explicit `IMarketDataProvider` surface, made of no-op members. |
| [`Algo.Strategies/Legacy/StrategyOld_Obsolete.cs`](../../Algo.Strategies/Legacy/StrategyOld_Obsolete.cs) | M | 48 | 0 | Fragment header plus per-member remarks that restate the old-to-new migration map carried in the `[Obsolete]` messages. |
| [`Algo.Strategies/Legacy/StrategyOld_Positions.cs`](../../Algo.Strategies/Legacy/StrategyOld_Positions.cs) | M | 17 | 0 | Fragment comments and docs: position and portfolio tracking. |
| [`Algo.Strategies/Legacy/StrategyOld_SecurityProvider.cs`](../../Algo.Strategies/Legacy/StrategyOld_SecurityProvider.cs) | M | 4 | 0 | Fragment header comment: the `ISecurityProvider` surface. |
| [`Algo.Strategies/Legacy/StrategyOld_SubscriptionProvider.cs`](../../Algo.Strategies/Legacy/StrategyOld_SubscriptionProvider.cs) | M | 13 | 0 | Fragment comments: the `ISubscriptionProvider` surface. |
| [`Algo.Strategies/Legacy/StrategyOld_TargetPosition.cs`](../../Algo.Strategies/Legacy/StrategyOld_TargetPosition.cs) | M | 4 | 0 | Fragment header comment: target-position management. |
| [`Algo.Strategies/Legacy/StrategyOld_TimeProvider.cs`](../../Algo.Strategies/Legacy/StrategyOld_TimeProvider.cs) | M | 4 | 0 | Fragment header comment: the `ITimeProvider` surface. |
| [`Algo.Strategies/Legacy/StrategyOld_TransactionProvider.cs`](../../Algo.Strategies/Legacy/StrategyOld_TransactionProvider.cs) | M | 6 | 0 | Fragment header comment: the `ITransactionProvider` surface. |
| [`Algo.Strategies/Legacy/StrategyOld_TypeDescriptor.cs`](../../Algo.Strategies/Legacy/StrategyOld_TypeDescriptor.cs) | M | 10 | 0 | Fragment comments: the `ICustomTypeDescriptor` surface. |
| [`BusinessEntities/Security.Obsolete.cs`](../../BusinessEntities/Security.Obsolete.cs) | M | 222 | 0 | `<remarks>` for each of the 37 `[Obsolete]` members, giving what it held and its replacement, `Level1ChangeMessage` and the matching `Level1Fields`. |

### 5.5 Tests — 3 files, +3,484 / −0

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Tests/ConnectorMessageProcessorTests.cs`](../../Tests/ConnectorMessageProcessorTests.cs) | A | 1,620 | 0 | 52 tests: handlers invoked directly, plus façade-driven dispatch-order and routing checks. |
| [`Tests/ConnectorEventDispatcherTests.cs`](../../Tests/ConnectorEventDispatcherTests.cs) | A | 1,295 | 0 | 50 tests: each `Raise*` path, firing order, the fan-out to subscriptions and the null-argument guards. |
| [`Tests/SubscriptionManagerInterfaceTests.cs`](../../Tests/SubscriptionManagerInterfaceTests.cs) | A | 569 | 0 | 25 tests: `ConnectorSubscriptionManager` driven only through `IConnectorSubscriptionManager`. |

### 5.6 Build — 1 file, +41 / −0

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Directory.Build.targets`](../../Directory.Build.targets) | A | 41 | 0 | Pins the floating Ecng.* package references to a fixed release set and MSTest to 4.3.2 for `net10.0`, so the tree restores and compiles. |

### 5.7 PR documentation — 1 file, +431 / −0

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`blitzy/documentation/Project Guide.md`](Project%20Guide.md) | A | 431 | 0 | Project status report: completion hours, test results, risks and human tasks remaining. |

**Totals:** 9 + 24 + 6 + 14 + 3 + 1 + 1 = 58 files (12 A, 46 M), +8,637 / −1,167, matching `git diff --shortstat 172b82f01..e2d5db53f`.

> **Self-entry note.** This walkthrough, `blitzy/documentation/PR Walkthrough.md`, is added by a later refine round. It is not one of the 58 files above and is the only file that round adds. Every other file is left byte-identical to `e2d5db53f`.

## 6. Area walkthroughs

### 6.1 Connector decomposition

**What moved where.**

| Concern | Before (base) | After (head) |
|---------|---------------|--------------|
| Inbound message handling | 27 private `Process*Message` methods in `Connector_ProcessMessage.cs` | The 22 dispatched handlers are public methods of `ConnectorMessageProcessor`. The 5 execution sub-handlers (`ProcessOrderLogMessage`, `ProcessTradeMessage`, `ProcessOrderMessage`, `ProcessOwnTradeMessage`, `ProcessTransactionMessage`) are private methods there. None remain in the partial. |
| Dispatch | `OnProcessMessage` in `Connector_ProcessMessage.cs` | Unchanged location and order. Only the call targets change, to `_messageProcessor.*`. |
| Event firing | Private `Raise*` bodies in `Connector_Raise.cs` | Bodies moved to `ConnectorEventDispatcher`. The façade keeps one-line `Raise*` forwarders and fires each event through an `internal Fire*` hook. |
| Event declarations | 54 `public event` lines in `Connector_Raise.cs` | The same 54 lines, unchanged. |
| Subscription management | `ConnectorSubscriptionManager` class, held as `_subscriptionManager` | The same class, now implementing `IConnectorSubscriptionManager`. The field is typed as the interface. |

**Delegation from the façade.** The `Connector` constructor creates the components in dependency order, right after the subscription manager:

```csharp
_subscriptionManager = new ConnectorSubscriptionManager(this, transactionIdGenerator, UnsubscribeOnDisconnect);
_messageProcessor = new ConnectorMessageProcessor(this, _entityCache, _subscriptionManager);
_eventDispatcher = new ConnectorEventDispatcher(this, _subscriptionManager);
```

The components receive the entity cache and the subscription manager as constructor arguments, so the façade does not expose them as internal fields. Both components also take the concrete `Connector`, and they reach its state through `internal` members, which is why several private façade helpers became `internal`. No member that was `public` or `protected` at the base changed its signature or accessibility.

**Dispatch order preserved.** `OnProcessMessage` still logs non-time, non-quote messages, calls `ProcessTimeInterval` and awaits `RaiseNewMessage` before the switch. If you extract the `case` labels and handler names from `OnProcessMessage` at the base and at the head, the two sequences are identical: 20 `case` labels plus a `default` branch that routes `CandleMessage` first and then any `ISubscriptionIdMessage` ([§7](#7-behavior-preservation-evidence)).

**Events stay on the façade.** C# allows an event to be raised only by its declaring type, so all 54 declarations, including the `[Obsolete]` ones such as `NewMyTrade`, `NewOrder` and `OrderChanged`, remain in `Connector_Raise.cs`. The dispatcher calls the façade's `Fire*` hooks. Each hook is a single `Event?.Invoke(...)`, the same null-conditional pattern the base used. For the message processor, which must hand an event's current delegate to `RaiseReceived`, the façade exposes 16 read-only `*Event` accessors such as `OrderReceivedEvent => OrderReceived`.

**Threading boundary untouched.** The dual `InMemoryMessageChannel` construction (`Connector In (…)` and `Connector Out (…)`) in `Connector.cs` is not part of the diff, so messages still cross the same In/Out channel boundary. The component handlers are called directly from `OnProcessMessage`, awaited where the base awaited, on the same call path the private handlers used.

**Interface surfaces** (all public, all in `StockSharp.Algo`):

| Interface | Members | Shape |
|-----------|--------:|-------|
| `IConnectorMessageProcessor` | 22 | One method per dispatched message kind, declared in dispatch order. The nine handlers the base awaited return `ValueTask` and take a `CancellationToken`. |
| `IConnectorEventDispatcher` | 44 | One method for each of the base's 46 `Raise*` helpers except `RaiseError` and `RaiseSubscriptionFailed`, which stay on the façade. This includes four `RaiseReceived<TEntity>` overloads and `ValueTask RaiseNewMessage`. |
| `IConnectorSubscriptionManager` | 20 | 6 properties (`TransactionIdGenerator`, `SendUnsubscribeWhenDisconnected`, `ConnectionState`, `IsRestoreSubscriptionOnNormalReconnect`, `SubscriptionsOnConnect`, `Subscriptions`) and 14 methods (`Subscribe`, `UnSubscribe`, `UnSubscribeAll`, both `HandleConnected` overloads, `ProcessResponse`, `TryGetSubscription`, `GetSubscriptions`, `GetSubscribers`, `ProcessLookupResponse<T>`, `ProcessSubscriptionFinishedMessage`, `ProcessSubscriptionOnlineMessage`, `UpdateCandles`, `ClearCache`). |

**Size.** Measured with `wc -l`, the four `Connector` partials shrink from 4,252 lines at the base to 3,366 at the head (`Connector.cs` 1,233, `Connector_ProcessMessage.cs` 752, `Connector_Raise.cs` 529, `Connector_SubscriptionManager.cs` 852). The five new files total 1,942 lines. `Connector.cs` itself grows by a net 35 lines of fields, wiring and comments, so the slimming happens in the two partials whose bodies moved out.

**New public types.** `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and the three interfaces are `public`. This adds to the public surface of the `Algo` assembly without changing any existing type or member.

### 6.2 Risk engine

The 23 `Algo/Risk/*.cs` files change only by added XML doc comments (+856 / −0), and [`docs/risk-rules.md`](../../docs/risk-rules.md) restates the same rules for business readers.

**The pattern.** Every rule implements one hook, `bool ProcessMessage(Message message)`, which returns `true` when the rule activates. The rule's `Action` then decides the response. The Agent Action Plan (AAP) summarizes the shape as: filter on message type → extract the monitored value → a zero threshold disables the rule → the sign of the threshold selects the direction → the boolean trigger drives the action. The catalog (§1) and the doc comments on `RiskRule` and `IRiskRule` qualify this. The zero-disables and sign-selects steps hold only for the signed-threshold rules (commission, PnL, position size, slippage). The price and volume rules stay active at a threshold of `0`. The error and frequency rules use counts, and the position-time rule uses a duration.

**The three actions** (`RiskActions`, enforced by `RiskMessageAdapter`):

| Action | Effect |
|--------|--------|
| `ClosePositions` | Emits an `OrderGroupCancelMessage` in close-positions mode. |
| `StopTrading` | Blocks trading. New `OrderRegister` and `OrderReplace` messages are rejected with a failed execution until a later message triggers no rule, at which point trading unblocks automatically. |
| `CancelOrders` | Loops back an `OrderGroupCancelMessage` that cancels the active orders. |

`RiskManager` evaluates every configured rule in list order and returns all rules that activate, so one message can fire several actions. A `Reset` message clears every rule's state and reports none.

**The 16 rule classes, one line each.** These are 15 concrete rules plus the abstract base `RiskTransactionCommissionRule`. Comparisons are inclusive unless marked strict.

| Rule | Fires when |
|------|-----------|
| `RiskCommissionRule` | On a money `PositionChange`, the currently reported commission reaches a positive limit (`>=`) or a negative limit (`<=`). `0` disables it. |
| `RiskErrorRule` | The cumulative count of `Error` messages reaches `Count`. It never resets on success. |
| `RiskOrderCommissionRule` | The accumulated commission on order executions reaches the signed `Commission` limit. `0` disables it. |
| `RiskOrderErrorRule` | Consecutive failed order executions reach `Count`. A successful active-order execution resets the streak. |
| `RiskOrderFreqRule` | `OrderRegister`/`OrderReplace` messages within a fixed `Interval` window reach `Count` (default 10). |
| `RiskOrderPriceRule` | An order's price is `>=` the `Price` threshold. A replacement must also have a positive price. |
| `RiskOrderVolumeRule` | An order's volume is `>=` the `Volume` threshold. A replacement must also have a positive volume. |
| `RiskPnLRule` | On a money `PositionChange`, after a first observation seeds a baseline, PnL reaches a positive target or a negative limit. `0` never triggers. |
| `RiskPositionSizeRule` | Position size reaches a positive long cap (`>=`) or a negative short cap (`<=`). `0` disables it. |
| `RiskPositionTimeRule` | A position (per security and portfolio) has been open for at least `Time`, checked on `PositionChange` and `Time` messages. |
| `RiskSlippageRule` | Execution slippage is **strictly** above a positive limit or strictly below a negative one. `0` disables it. |
| `RiskTradeCommissionRule` | The accumulated commission on own trades reaches the signed `Commission` limit. `0` disables it. |
| `RiskTradeFreqRule` | Own trades within a fixed `Interval` window reach `Count` (default 10). |
| `RiskTradePriceRule` | An own trade's price is `>=` `Price`. |
| `RiskTradeVolumeRule` | An own trade's volume is `>=` `Volume`. |
| `RiskTransactionCommissionRule` | Abstract base: it accumulates a commission total and compares it with the signed limit. Subclasses decide which executions count. |

The AAP calls these "16 concrete rule classes". The code declares `RiskTransactionCommissionRule` as `abstract`, and the catalog, after commit `a06ab0b6d`, describes them as 16 rule types: 15 concrete plus one abstract base. The existing `RiskTests.ProviderDefaultRules` test asserts that the default provider registers 15 rule types.

**The 7 infrastructure files:** `IRiskManager`, `IRiskRule`, `IRiskRuleProvider`, `RiskActions`, `RiskManager`, `RiskMessageAdapter` and `RiskRule`. Their docs cover the evaluation contract, the action enforcement and the shared persistence behavior.

For worked examples and the configuration, persistence and reset behavior, see [`docs/risk-rules.md`](../../docs/risk-rules.md).

### 6.3 Matching engine

The 5 `MatchingEngine/*.cs` files change only by XML doc comments (+390 / −4). [`docs/matching-engine-rules.md`](../../docs/matching-engine-rules.md) catalogs:

- **Order matching** (`OrderMatcher`, `OrderBook`). A post-only order that would cross the book is rejected. Market orders match at any price, and limit orders match up to their limit. Time-in-force maps `MatchOrCancel` → FOK (fill entirely or reject, after a pre-scan), `CancelBalance` → IOC and `PutInQueue`/unset → GTC. Bids are ordered best-first, highest price first; asks lowest price first.
- **Margin and forced liquidation** (`MarginController`). Required margin = `price × volume ÷ leverage`, with leverage floored at 1. An order is rejected with "Insufficient funds" when available money is below the required margin. Margin level = `(CurrentMoney + unrealizedPnL) ÷ BlockedMoney`, and it is treated as infinite when nothing is blocked. A margin call is reported when the level is `≤ MarginCallLevel`, and a stop-out (if enabled) when it is `≤ StopOutLevel`. The controller only reports these conditions and does not liquidate.
- **Stop-order triggering** (`StopOrderManager`). Stops are indexed per security. `CheckPrice(securityId, price, time)` returns the stops that newly trigger. A single reentrant lock serializes `Register`, `Cancel` and `Replace` against `CheckPrice`, and the docs mark this as an invariant to preserve.
- **Emulated bookkeeping** (`EmulatedPortfolioManager`). Portfolios and positions are held in memory only. The docs cover the money identities, trade application, blocked money and on-demand unrealized PnL.

The five deleted lines in this area and the legacy area are one-line XML `<summary>`/`<remarks>` texts replaced by longer ones: `/// Order book level containing orders.`, `/// Order book implementation.` and `/// Create a new order book.` in `OrderBook.cs`, `/// Order matcher implementation.` in `OrderMatcher.cs`, and `/// Emulator.` in `MarketEmulatorOld.cs`.

### 6.4 Legacy and obsolete code

All 14 files gain comments only. Nothing is deleted, moved or re-annotated: the `[Obsolete]` attributes were already present at the base. The verdict for every item is **legacy-but-preserve**.

| Item | What it is | Why it is legacy | Superseded by | Why it stays |
|------|------------|------------------|---------------|--------------|
| `MarketEmulatorOld` (`Algo.Testing/MarketEmulatorOld.cs`) | The first-generation (V1) in-memory exchange and paper-trading emulator: matching, order books, own trades and portfolio bookkeeping in one class | A large monolith, already marked `[Obsolete("Use MarketEmulator instead.")]` | `StockSharp.Algo.Testing.Emulation.MarketEmulator` (V2), built on the MatchingEngine components | `MarketEmulatorComparisonTests` (24 tests) runs V1 and V2 side by side and compares their outputs message by message. |
| `StrategyOld` and its 11 partial fragments (`Algo.Strategies/Legacy/StrategyOld*.cs`) | The original monolithic strategy engine: lifecycle, orders, trades, positions, PnL, subscriptions, rules and trading helpers in one type | Marked `[Obsolete("Use Strategy instead. …")]`, and kept only for reference and equivalence testing | The modern `Strategy` engine, with its `StrategyEngine`, `OrderPipeline`, `TradePipeline`, `PositionPipeline` and `SubscriptionRegistry` collaborators | `StrategyDecomposed*Tests` and `StrategyReferenceSurfaceTests` compare the two engines. `StrategyOld_Obsolete.cs` carries the migration map in its `[Obsolete]` messages, for example `OrderRegistered` → `OrderReceived`, `NewMyTrade` → `OwnTradeReceived` and `PnLReceived` → `PnLReceived2`. |
| `Security.Obsolete.cs` (`BusinessEntities/`) | A `partial class Security` fragment with 37 `[Obsolete("Use Level1ChangeMessage.")]` market-state properties, such as `LocalTime`, `StepPrice`, `LastTick`, `BestBid`, `OpenPrice` and `HighPrice` | Live market state is now delivered as timestamped `Level1ChangeMessage` updates instead of mutable entity properties | `Level1ChangeMessage` and the matching `Level1Fields` value | Backward compatibility for existing consumers |

None of these items is marked safe to remove. Retiring them is left to a future phase, once equivalence is fully established.

### 6.5 Tests

All three files are new MSTest classes deriving from `BaseTestClass` and use Moq, as `Tests/Tests.csproj` already provides. Counts come from `[TestMethod]` attributes in the source (no `[DataRow]` cases are used) and match the 127 tests executed in [§8](#8-how-to-verify-locally). No existing test file is modified.

| File | Tests | Coverage |
|------|------:|----------|
| `ConnectorMessageProcessorTests` | 52 | **31 handler tests** call each `IConnectorMessageProcessor` method on a processor built over a live façade and assert the observable effect. They cover connect (with and without an error) and disconnect for own and foreign adapters, connection lost and restored, quotes, Level1, news, boards and board states, securities, data types, six execution cases (including an unsupported data type that throws), portfolios, positions, subscription response, finished and online, candles, generic subscription messages, the error message, security removal and password change. **2 order tests** drive the real `OnProcessMessage` and assert that the preamble runs before the handler and that connect and disconnect dispatch order is preserved. **19 `OnProcessMessage_Route_*` tests** assert that 17 of the 20 cases and both `default` branches route to the right handler. Of the other three cases, Connect and Disconnect are routed in the real-adapter order test, and Error has a direct handler test only. 38 tests carry `[Timeout(10000, CooperativeCancellation = true)]`. |
| `ConnectorEventDispatcherTests` | 50 | Every `IConnectorEventDispatcher` method is called and asserted to fire the right façade event with the same arguments. The tests cover connection-state transitions, the obsolete legacy events, `RaiseMassOrderCanceled`/`…CancelFailed` and the lookup results firing both event variants in order, `RaiseSequence_FiresEventsInExactOrder`, `RaiseReceived` firing the typed callback before `SubscriptionReceived` and resolving subscriptions through the manager, no-subscriber safety, and four null-argument guards. |
| `SubscriptionManagerInterfaceTests` | 25 | `ConnectorSubscriptionManager` used only through `IConnectorSubscriptionManager`: property defaults and setters, `Subscribe` (including order-status actions), `UnSubscribe` (connected and disconnected), `UnSubscribeAll`, both `HandleConnected` overloads (first connect, reconnect with restore disabled, filter, null guards), `ProcessLookupResponse`, `UpdateCandles`, `ProcessResponse` (unexpected-cancel detection), a full active → online → finished lifecycle, and the query and cache members. |

### 6.6 Build pin (`Directory.Build.targets`)

[`Directory.Build.targets`](../../Directory.Build.targets) is build configuration, added in the last commit (`e2d5db53f`) after the Project Guide was written. MSBuild imports it automatically after each project file, and it uses `PackageReference Update` items, so it changes the version of a package only where a project already references that package. No `.csproj` or `.props` file is edited.

- It pins the 19 Ecng.* packages that `$(EcngVer)` = `1.0.*` would float to the nuget.org release set of 2026-07-16, for example `Ecng.Net` 1.0.527, `Ecng.ComponentModel` 1.0.454 and `Ecng.UnitTesting` 1.0.287. According to the file and its commit message, later Ecng releases changed the `SettingsStorage` persistence API, so `1.0.*` no longer compiles `Messages/MessageAdapter.cs` (CS0115).
- For `$(NetTfm)` (`net10.0`), it pins `MSTest.TestAdapter` and `MSTest.TestFramework` to 4.3.2, the version `Ecng.UnitTesting` 1.0.287 is built against, instead of the floating `4.*`. That avoids conflicting MSTest assemblies (MSB3277).

The AAP puts build configuration out of scope (§0.3.2) and states that no packages are added, updated or removed (§0.6.2). The pin adds no package, but it does fix the versions that the floating references resolve to. It was added to keep the tree buildable against today's feed. Reviewers should decide whether it belongs in this PR or in a separate change.

### 6.7 Project Guide

[`blitzy/documentation/Project Guide.md`](Project%20Guide.md) is the PR's status report: completion hours, test results, compliance, risks, a development guide and the human tasks that remain. It was written before the last commit, so this walkthrough supersedes it for diff statistics and environment details:

| Item | Project Guide | Actual (this walkthrough) |
|------|---------------|---------------------------|
| Files in the diff | 56 | 58. The Guide's count excludes its own file and `Directory.Build.targets`. |
| Insertions | +8,165 | +8,637. The difference is exactly the Guide's 431 lines plus the pin's 41. |
| Deletions | −1,167 | −1,167 |
| Commits | "14-commit history" | 16 |
| Manifest/build files in the diff | "0 manifest/build files" | 1 (`Directory.Build.targets`) |
| .NET SDK | 10.0.302 | Builds with the SDK on the verification host, 10.0.404. The repository has no `global.json`. |
| Full-suite result | 4,531 passed, 0 failed (its Run A) | See [§8](#8-how-to-verify-locally) for the run observed for this walkthrough. |

This walkthrough does not edit the Guide. Its hours, sign-off items and next steps stand as written.

## 7. Behavior-preservation evidence

Each check below can be reproduced from the repository root with the command shown. The outputs given are the ones observed at `e2d5db53f`.

**1. Public contracts and project structure are unchanged.** The command below prints nothing. That covers `IConnector`, the seven provider interfaces it aggregates, and every project, props and solution file (133 tracked `.csproj` files).

```bash
git diff --stat 172b82f01..e2d5db53f -- BusinessEntities/IConnector.cs \
  BusinessEntities/IMarketDataProvider.cs BusinessEntities/IPortfolioProvider.cs \
  BusinessEntities/IPositionProvider.cs BusinessEntities/ISecurityProvider.cs \
  BusinessEntities/ISubscriptionProvider.cs BusinessEntities/ITransactionProvider.cs \
  BusinessEntities/ITimeProvider.cs '*.csproj' '*.props' '*.sln' '*.slnx'
```

Within the four `Connector` partials, the only removed lines that mention `public` or `protected` are `RaiseError` and `RaiseSubscriptionFailed`, which were moved and re-added with identical signatures, and the `ConnectorSubscriptionManager` declaration, which was re-added with `: IConnectorSubscriptionManager` appended.

**2. The Risk, MatchingEngine and legacy changes are comments only.** The command below prints nothing: every added or removed line in those 42 files is a `///` or `//` comment or a blank line. It added 1,661 lines (1,584 `///`, 74 `//`, 3 blank) and deleted 5, all `///` ([§6.3](#63-matching-engine)).

```bash
git diff 172b82f01..e2d5db53f -U0 -- Algo/Risk MatchingEngine Algo.Testing/MarketEmulatorOld.cs \
  Algo.Strategies/Legacy BusinessEntities/Security.Obsolete.cs \
  | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' | grep -vE '^[+-]\s*(///|//|\*|/\*|$)'
```

**3. The dispatch order is identical.** The command below prints nothing. It compares the sequence of `case` labels and handler calls inside `OnProcessMessage`: 20 labels and 22 handler calls, two of them in `default`.

```bash
f() { git show "$1":Algo/Connector_ProcessMessage.cs \
  | awk '/protected virtual async ValueTask OnProcessMessage/,/^\t}$/' \
  | grep -oE 'case [A-Za-z.]+:|Process[A-Za-z0-9]+Message\('; }
diff <(f 172b82f01) <(f e2d5db53f)
```

**4. The event declarations are identical.** The command below prints nothing, and the head still declares 54 public events.

```bash
diff <(git show 172b82f01:Algo/Connector_Raise.cs | grep -E '^\s*public event ') \
     <(git show e2d5db53f:Algo/Connector_Raise.cs | grep -E '^\s*public event ')
```

**5. Namespaces are preserved.** `git diff 172b82f01..e2d5db53f -U0 | grep -E '^[+-]\s*namespace '` shows only additions: `namespace StockSharp.Algo;` in the five new `Algo/` files and `namespace StockSharp.Tests;` in the three new test files. No existing namespace line is changed or removed.

**6. Existing tests are untouched.** `git diff --name-status 172b82f01..e2d5db53f -- Tests` lists only the three added test files.

**7. Parity and equivalence suites pass at the head** (results in [§8](#8-how-to-verify-locally)):

| Guard | What it proves |
|-------|----------------|
| `MarketEmulatorComparisonTests` (24) together with the other `MarketEmulator*`, `OrderMatcherTests` and `EmulatorChannelIntegrationTests` (119 in total) | V1 `MarketEmulatorOld` and V2 `MarketEmulator` produce matching output message streams, and the documented matching engine behaves as before. |
| `StrategyDecomposedFullEquivalenceTests` (11), `StrategyDecomposedParityTests` (2), `StrategyDecomposedEquivalenceTests` (61, including the `Parity_Risk_*` cases), `StrategyDecomposedTests` (67), `StrategyReferenceSurfaceTests` (8), 149 in total | The modern `Strategy` engine still matches the `StrategyOld` reference, so the legacy code remains a valid oracle. |
| `RiskTests` (48) | The documented risk rules still behave as before, including `ProviderDefaultRules`, which asserts the 15 registered rule types. |
| The 127 new seam tests | They pin the extracted components' dispatch routing, event order and subscription behavior. |
| The whole suite | It includes the existing, unchanged `Connector*`, `SubscriptionManager*` and `BacktestingTests` suites, which drive the `Connector` pipeline end to end, including through `HistoryEmulationConnector`. |

## 8. How to verify locally

Run the commands below from the repository root with a .NET 10 SDK. They use `StockSharp_Tests.slnx` (22 projects), because the full `StockSharp.slnx` also needs the external `../Connectors` checkout. No database, service or credential is needed. On Linux the test run writes Python extension files under the user's Documents folder, and `XDG_DOCUMENTS_DIR` overrides that location. The results shown were observed at `e2d5db53f` on a Linux host with .NET SDK 10.0.404, building `net10.0`.

| Step | Command | Observed result |
|------|---------|-----------------|
| Build | `dotnet build StockSharp_Tests.slnx -c Release` | Exit 0, **0 errors**, 48 warnings (46 CS0618, 2 CS1574) in 10 files, none of which this PR changes ([§11](#11-known-pre-existing-issues)). |
| Connector seams | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter "FullyQualifiedName~ConnectorMessageProcessorTests\|FullyQualifiedName~ConnectorEventDispatcherTests\|FullyQualifiedName~SubscriptionManagerInterfaceTests"` | **127/127 passed** (52 + 50 + 25), about 10 s |
| Risk engine | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter "FullyQualifiedName~RiskTests"` | **48/48 passed** |
| Matching engine and emulator parity | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter "FullyQualifiedName~MarketEmulator\|FullyQualifiedName~OrderMatcherTests\|FullyQualifiedName~EmulatorChannelIntegrationTests"` | **119/119 passed** |
| Strategy and legacy parity | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter "FullyQualifiedName~StrategyDecomposed\|FullyQualifiedName~StrategyReferenceSurfaceTests"` | **149/149 passed**, about 70 s |
| Full suite | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter "FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing" --blame-hang-timeout 300s` | 4,542 total: **4,528 passed, 11 skipped, 3 failed**, 6 min 26 s. The three failures are pre-existing and outside this PR's files: `CompilationTests.PythonAnalyticsScripts`, `CompilationTests.PythonAnalyticsScriptsParallel` and `MarketDataGeneratorTests.TradeGenerator_LargeNumberOfTrades_NoMemoryLeak`. Each passed in an isolated re-run, although the serial Python test failed once more before passing ([§11](#11-known-pre-existing-issues)). |
| Vulnerable packages | `dotnet list StockSharp_Tests.slnx package --vulnerable --include-transitive` | All 22 projects report "no vulnerable packages". |

In the filters, `|` is MSTest's OR operator. Type it as a plain `|`; it is escaped in the Markdown source only so the table renders.

To repeat the diff-level checks, use the commands in [§7](#7-behavior-preservation-evidence) and `git diff --shortstat 172b82f01..e2d5db53f`.

## 9. Review hotspots and risks

The risk levels for the three seams follow the AAP's ranking (§0.7.1).

| # | Hotspot | Why it matters | Risk | What guards it |
|--:|---------|----------------|------|----------------|
| 1 | **Dispatch order** in `OnProcessMessage` and the moved handler bodies | The handler order determines the order of downstream events, which strategies depend on. Any handler body copied with a reordered side effect would change behavior. | Medium–high | [§7](#7-behavior-preservation-evidence) check 3, the 52 processor tests, and the strategy and emulator parity suites |
| 2 | **Event sequence** in `ConnectorEventDispatcher` | Multi-event helpers such as `RaiseMassOrderCanceled`, the lookup results and `RaiseConnected` must fire their events, log and update `ConnectionState` in the original order. | Medium | `RaiseSequence_FiresEventsInExactOrder`, the other 49 dispatcher tests, and strategy equivalence |
| 3 | **Threading boundary** (dual In/Out `InMemoryMessageChannel`) | Strategies rely on handlers running on the Out channel's processing path. | Low: the construction lines are not in the diff, and the handlers are still called from `OnProcessMessage` | The diff itself, and the whole suite |
| 4 | **Subscription-manager abstraction** | Retyping `_subscriptionManager` to the interface changes only how the call is dispatched; the instance is the same. | Lowest | 25 interface tests, and the existing `SubscriptionManagerTests`, `SubscriptionManagerMockTests` and `SubscriptionManagerConnectorTests` |
| 5 | **`internal` widening and coupling** | The components take the concrete `Connector`. The three façade partials now declare 99 `internal` members, where the base had none: 36 `Raise*` forwarders, 38 `Fire*` hooks, 16 `*Event` accessors, the two `*Core` bridges, `ApplySubscriptionManagerActionsAsync` and the widened helpers. The seams are formalized, but the components are not independent of the façade. | Low (no public API change); a maintainability trade-off | Review judgment |
| 6 | **New public types** | `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and the three interfaces become part of the `Algo` assembly's public API, including constructors that take `Connector` and `EntityCache`. | Low; an API-surface decision | Review judgment |
| 7 | **Reverse-engineered catalogs** | `docs/risk-rules.md`, `docs/matching-engine-rules.md` and the XML docs state business intent inferred from code. Each catalog says the source is authoritative where they differ. The catalog also refines the AAP's "universal" risk pattern, and it counts 15 concrete rules plus one abstract base where the AAP says 16 concrete. | A documentation risk, not a behavior risk | Business or domain sign-off (an open item in the [Project Guide](Project%20Guide.md)) |
| 8 | **Build pin** (`Directory.Build.targets`) | It freezes 19 Ecng.* packages and MSTest at fixed versions. According to its commit message, without it today's `1.0.*` resolution fails to compile `Messages/MessageAdapter.cs`. That claim was not re-tested for this walkthrough. It must be revisited when the tree adopts newer Ecng APIs. It is build configuration, which the AAP puts out of scope. | Low for behavior; a scope decision for the PR | The build and test runs in [§8](#8-how-to-verify-locally) |
| 9 | **Target frameworks** | `StockSharpTargets` defaults to `$(NetTfm)` = `net10.0` (unchanged by this PR). The AAP mentions `net6.0` as a supported older framework, but this PR was built and tested only for `net10.0`. | Low; unverified for `net6.0` | Not covered |
| 10 | **Full solution** | `StockSharp.slnx` also needs the external `../Connectors` checkout and was not built. `IConnector` is unchanged, so adapter projects should be unaffected. | Low | Not covered; build it before release |

## 10. What did not change

- **Public contracts.** `IConnector`, the seven provider interfaces and every pre-existing `public`/`protected` member of `Connector` are unchanged ([§7](#7-behavior-preservation-evidence)).
- **Namespaces.** Every existing type keeps its namespace, and the new types are in `StockSharp.Algo` (tests in `StockSharp.Tests`). No consumer needs a new `using` directive.
- **Project and solution structure.** No `.csproj`, `.props`, `.sln` or `.slnx` file changes, and no project is added or removed. `Directory.Build.targets` is the only build file added ([§6.6](#66-build-pin-directorybuildtargets)).
- **Behavior of the documented engines.** The risk engine, the matching engine, `MarketEmulatorOld`, `StrategyOld*` and `Security.Obsolete` change by comments only.
- **Modern engines.** The modern `Strategy` engine (`Algo.Strategies/Strategy*.cs`) and the modern `MarketEmulator` (`Algo.Testing/Emulation/`) are not in the diff.
- **Existing tests.** No existing test file is modified ([§7](#7-behavior-preservation-evidence) check 6).
- **Out of scope and untouched.** Persistence and serialization code; the external exchange-connector adapters (`../Connectors`); WPF UI, `Samples/` and the desktop apps; the Web front end; the Ecng.* base libraries (consumed as NuGet packages, whose versions are pinned by [§6.6](#66-build-pin-directorybuildtargets)); CI workflows (`.github/`) and the READMEs; and the sibling projects `Algo.Analytics*`, `Algo.Gpu`, `Algo.Export`, `Algo.Import`, `Algo.Indicators`, `Algo.Compilation`, `Diagram.Core`, `Reporting`, `Configuration`, `Messages`, `Localization*`, `Media*`, `Charting.Interfaces` and `Alerts.Interfaces`.
- **No data tier.** The PR introduces no database, SQL, ORM or stored-procedure layer, and the AAP's hard guardrail rejects any proposal to add one here. The existing SQL Server references belong to the unchanged `Tests` project, and `Ecng.Data` to the unchanged `Algo.Export` project. The build pin lists `Ecng.Data`, `Ecng.Data.Ado` and `Ecng.Data.SqlServer` only to fix the versions of those existing references, because an `Update` item never adds a reference.

## 11. Known pre-existing issues

None of these involves a file this PR changes. Each status below is what was observed for this walkthrough.

| Issue | Description | Observed |
|-------|-------------|----------|
| `ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll` | An intermittent timing flake. The test waits a fixed `Task.Delay(500)` for asynchronous propagation (`Tests/ConnectorRoutingTests.cs`). | Passed in the full run and in an isolated re-run. The Project Guide reports it failing intermittently at both the base and the head. |
| `CompilationTests.PythonAnalyticsScripts` (and `…Parallel`) | Fails with `No module named Indicators` when running the Python analytics script `indicator_script` on hosts where that Python module does not resolve. | Both failed in the full run. In isolation, the serial test failed once and then passed, and the parallel variant passed. At the base `172b82f01`, built with the same package pin, both failed with the same error. |
| `MarketDataGeneratorTests.TradeGenerator_LargeNumberOfTrades_NoMemoryLeak` | Asserts that growth of the process-wide `GC.GetTotalMemory` stays under 10 MB, so tests allocating in parallel can push it over the limit. | Failed in the full run. Passed in isolation at both the head and the base. |
| `AsyncMessageChannelTests.Close_StopsProcessing` | Hangs. It is excluded from full runs with `--filter "FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing"`. | Run alone with `--blame-hang-timeout 60s`, the test run was aborted after 60 s of inactivity. |
| 11 `ExportTests` SQL Server cases | Skipped by design through `Assert.Inconclusive` when `SQLSERVER_CONNECTION_STRING` is not set. Providing a database would conflict with the AAP's no-database guardrail. | 11 skipped: `Ticks`, `Depths`, `OrderLog`, `Positions`, `News`, `Level1`, `Candles`, `Indicator`, `Board`, `BoardState` and `Security`. |
| 48 compiler warnings | CS0618 (use of `[Obsolete]` members) and CS1574 (unresolved XML `cref`), spread over `Tests/BacktestingTests.cs` (25), `Tests/StrategyDecomposedFullEquivalenceTests.cs` (8), `Tests/StrategyReferenceSurfaceTests.cs` (6), `Tests/UnitTests.cs` (2), `Algo.Strategies/Optimization/BaseOptimizer.cs` (2), and one each in `Algo.Strategies/IStrategy.cs`, `Algo.Strategies/Strategy.cs`, `Algo.Strategies/Strategy_HighLevelMisc.cs`, `Algo/Storages/Csv/CsvEntityList.cs` and `Algo/TraderHelper.cs`. | 48 at the head. The base `172b82f01`, built with the same pin, also has 48, and its set of file, warning code and message entries is identical. None is in a file this PR changes. |

## 12. Commit history

All 16 commits from oldest to newest, as listed by `git log --reverse --format='%h %ad %s' --date=short 172b82f01..e2d5db53f`. The history is linear, with no merge commits. The file and line counts come from `git show --shortstat` for each commit.

| # | Commit | Date | Subject | Files | + | − |
|--:|--------|------|---------|------:|--:|--:|
| 1 | `1e4065823` | 2026-07-16 | Document risk, matching, and legacy engines; add Connector component interfaces | 23 | 1,466 | 5 |
| 2 | `82c0ab893` | 2026-07-16 | Implement IConnectorSubscriptionManager and add matching-engine rule catalog | 2 | 357 | 1 |
| 3 | `4ae587a13` | 2026-07-16 | docs: resolve code-review findings — correct documentation accuracy (F1–F8) | 5 | 112 | 76 |
| 4 | `7ec75d86a` | 2026-07-16 | Document risk, matching-engine, and legacy subsystems; add Connector decomposition interfaces | 0 | 0 | 0 |
| 5 | `3ca00093d` | 2026-07-17 | Decompose Connector into interface-backed message-processing and event-dispatch components | 8 | 1,968 | 1,201 |
| 6 | `fce944ac3` | 2026-07-17 | Tests: add direct IConnectorSubscriptionManager.UnSubscribe(Subscription) seam coverage | 1 | 63 | 0 |
| 7 | `533a6a5ae` | 2026-07-17 | Document the risk engine and depend on the subscription-manager abstraction in Connector | 4 | 103 | 2 |
| 8 | `f7e415092` | 2026-07-17 | Document trigger conditions and actions for the pre-trade risk rules | 16 | 637 | 0 |
| 9 | `e0632447d` | 2026-07-17 | Address code review findings F1-F10: Connector encapsulation, risk-doc accuracy, legacy docs, test determinism | 16 | 257 | 154 |
| 10 | `4d041e5bf` | 2026-07-17 | Document commission risk rules and add Connector component unit tests | 4 | 798 | 0 |
| 11 | `aa2974e42` | 2026-07-17 | test(connector): complete direct-seam unit tests for extracted Connector components | 3 | 2,310 | 79 |
| 12 | `e4aa8cc27` | 2026-07-17 | docs: add plain-language risk-engine rule catalog (docs/risk-rules.md) | 1 | 387 | 0 |
| 13 | `40e54d320` | 2026-07-17 | fix(review): resolve risk-rules catalog accuracy + seam-test cleanup findings (Q1-Q5) | 3 | 114 | 60 |
| 14 | `a06ab0b6d` | 2026-07-18 | fix(docs): correct risk-rules catalog rule-count classification (QA-10) | 1 | 6 | 2 |
| 15 | `a55783530` | 2026-07-18 | Adding Blitzy Project Guide: Project Status and Human Tasks Remaining | 1 | 431 | 0 |
| 16 | `e2d5db53f` | 2026-11-30 | Pin Ecng.* and MSTest package versions to the release set this tree builds against | 1 | 41 | 0 |

Commit 4 (`7ec75d86a`) records no file changes. The per-commit counts add up to more than the net diff, because later commits revise lines that earlier commits added.
