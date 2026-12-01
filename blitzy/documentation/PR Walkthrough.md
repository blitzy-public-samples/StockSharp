# PR Walkthrough — Connector Decomposition and Business-Rule Documentation

## 1. Summary

This pull request restructures the StockSharp trading-platform core, with unchanged behavior as its goal. At the base, the `Connector` god object is a four-file family of 4,252 lines: three files of `partial class Connector` (3,400 lines) and the already standalone `ConnectorSubscriptionManager`. The PR extracts two collaborators, a message processor and an event dispatcher, and puts the existing subscription manager behind a third interface. The `Connector` façade now composes those three interface-backed components and still implements `IConnector`, which is unchanged. The PR also writes down the implicit business rules of the pre-trade risk engine and the matching engine in plain language, as XML doc comments in the code and as two Markdown catalogs under `docs/`. It classifies the legacy `MarketEmulatorOld`, `StrategyOld*` and `Security.Obsolete` code as legacy-but-preserve, adding documentation only. Finally, it adds 127 unit tests that exercise the extracted seams directly. No behavior change is intended. The static comparisons in [§7](#7-behavior-preservation-evidence) hold, and the focused seam and parity suites pass at the head; together they support parity for what they cover. [§8](#8-how-to-verify-locally) gives the full-suite results, and [§9](#9-review-hotspots-and-risks) records one known event-timing difference (`OrderEditFailed`).

| | |
|---|---|
| **Base** | `172b82f01d93a1b2b76dc0b5f13635eb69867a6f` |
| **Head** | `e2d5db53ffa238a6f19ef7ee01e132c4f63c2b31` |
| **Diff** | 58 files changed, 8,637 insertions(+), 1,167 deletions(−): 12 added, 46 modified, none deleted or renamed |
| **Commits** | 16 ([§12](#12-commit-history)) |
| **Specification** | Agent Action Plan (AAP). It names three repositories: this StockSharp repository, a fork and the only one in scope; its upstream, `StockSharp/StockSharp` (Apache License 2.0); and the separate `stocksharp-storedprocedures` sibling, which holds any database or stored-procedure work and is out of scope. The plan came with no attachments and no Figma design assets. |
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
| 1 | [`Algo/Connector_ProcessMessage.cs`](../../Algo/Connector_ProcessMessage.cs) + [`Algo/ConnectorMessageProcessor.cs`](../../Algo/ConnectorMessageProcessor.cs) | **Dispatch order.** `OnProcessMessage` keeps its preamble (verbose log, `ProcessTimeInterval`, `await RaiseNewMessage`) ahead of `switch (message.Type)`. The 20 `case` labels and the `default` branch (`CandleMessage`, then any `ISubscriptionIdMessage`) are in base order, and each calls the same-named method on `_messageProcessor`, awaited exactly where the base awaited ([§7](#7-behavior-preservation-evidence) check 3). Exceptions thrown by the switch and its handlers are still caught and routed to `RaiseError`. The preamble runs before that `try` at both revisions, so an exception there, for example from a `NewMessage` or `NewOutMessageAsync` subscriber, is outside the catch. Confirm that each handler body in `ConnectorMessageProcessor` matches the private `Process*Message` method removed from the partial, with façade state now reached through `_connector`. |
| 2 | [`Algo/Connector_Raise.cs`](../../Algo/Connector_Raise.cs) + [`Algo/ConnectorEventDispatcher.cs`](../../Algo/ConnectorEventDispatcher.cs) | **Event sequence.** All 54 `public event` declarations remain on the façade, unchanged. Of the base's 46 `Raise*` helpers, 41 are now one-line forwards to `_eventDispatcher` (36 `internal`, 5 `private`), and `RaiseOrderFailed`, `RaiseSubscriptionOnline` and `RaiseSubscriptionStopped` exist only on the dispatcher. The other two keep their bodies on the façade: `protected RaiseError` (not virtual) still does `ErrorCount++`, `Error?.Invoke` and `LogError`, and `protected virtual RaiseSubscriptionFailed` still invokes `SubscriptionFailed` itself. The components reach them through the `internal` `RaiseErrorCore` and `RaiseSubscriptionFailedCore` bridges. The dispatcher fires the other façade events through `internal` `Fire*` hooks (`Event?.Invoke(...)`), but `RaiseReceived` invokes the typed per-subscription delegate it is handed (such as `OrderBookReceivedEvent`) directly. Confirm that every dispatcher method fires, logs and updates `ConnectionState` in the same order as the removed body, and note the `OrderEditFailed` timing difference ([§9](#9-review-hotspots-and-risks) hotspot 2). |
| 3 | [`Algo/Connector.cs`](../../Algo/Connector.cs), [`Algo/IConnectorSubscriptionManager.cs`](../../Algo/IConnectorSubscriptionManager.cs), [`Algo/Connector_SubscriptionManager.cs`](../../Algo/Connector_SubscriptionManager.cs), the two other interfaces | **Wiring.** The constructor builds `_messageProcessor` and `_eventDispatcher` right after `_subscriptionManager`, so every injected dependency already exists. `_subscriptionManager` is retyped to the interface (same instance). Six private helpers in `Connector.cs` and `Connector_ProcessMessage.cs` are widened to `internal` ([§4](#4-architecture-before-and-after)), and no public or protected signature changes. The `InMemoryMessageChannel` In/Out lines are untouched. `ConnectorSubscriptionManager` only gains `: IConnectorSubscriptionManager`, which, with the five new public types, adds to the public API ([§6.1](#61-connector-decomposition)). Confirm that the widened members are acceptable as assembly-internal surface. |
| 4 | The three new `Tests/*.cs` files | **Seam coverage.** The tests call the components directly and also drive the real façade to assert dispatch and event order. The processor and dispatcher suites dispose every façade they create in `[TestCleanup]`. Confirm that the assertions pin the ordering you care about ([§6.5](#65-tests)). |
| 5 | `Algo/Risk/*.cs`, `MatchingEngine/*.cs`, `Algo.Testing/MarketEmulatorOld.cs`, `Algo.Strategies/Legacy/StrategyOld*.cs`, `BusinessEntities/Security.Obsolete.cs` | **Comments only.** Run the command in [§7](#7-behavior-preservation-evidence), which prints nothing when only comment and blank lines changed. Then spot-check that the doc comments describe the code beside them. |
| 6 | [`docs/risk-rules.md`](../../docs/risk-rules.md), [`docs/matching-engine-rules.md`](../../docs/matching-engine-rules.md) | **Business accuracy.** The catalogs are reverse-engineered from the source. Check each stated condition and action against the code, and route the wording to a domain owner for sign-off. |
| 7 | [`Directory.Build.targets`](../../Directory.Build.targets), [`Project Guide`](Project%20Guide.md) | **Build pin and status report.** Both files predate this walkthrough and stay as delivered. The pin, added in commit `e2d5db53f`, is existing build configuration that departs from the AAP's build and dependency scope, a historical difference recorded in [§6.6](#66-build-pin-directorybuildtargets). Confirm that it only fixes the versions of packages the projects already reference. Read the Project Guide for status, knowing that some of its diff figures are superseded here ([§6.7](#67-project-guide)). |

## 4. Architecture before and after

**Before.** The `Connector` family spanned four files. Three of them, `Connector.cs`, `Connector_ProcessMessage.cs` and `Connector_Raise.cs`, held the one `partial class Connector : BaseLogReceiver, IConnector`; the fourth, `Connector_SubscriptionManager.cs`, held the separate `ConnectorSubscriptionManager` class. Message handling (`OnProcessMessage` plus 27 private `Process*Message` methods: 22 dispatched by the switch and 5 execution sub-handlers) and event firing (the public events plus 46 `Raise*` bodies) lived directly in the partial class. Two collaborators were already composed as private fields: `_entityCache` (`EntityCache`) and `_subscriptionManager`, an instance of that standalone public `ConnectorSubscriptionManager` class.

**After.** `Connector` remains the façade and keeps its direct `IConnector` declaration; derived connectors such as `Algo.Testing`'s `BaseEmulationConnector`, `HistoryEmulationConnector` and `RealTimeEmulationTrader` still inherit it. The façade holds the four collaborators in private fields, `_entityCache`, `_subscriptionManager`, `_messageProcessor` and `_eventDispatcher`, the last three typed as the new interfaces, and delegates to them.

```mermaid
flowchart TB
    subgraph Before["Before: Connector family in four files, 4,252 lines (three partials plus the standalone manager)"]
        B0["Connector.cs<br/>partial class Connector : BaseLogReceiver, IConnector"]
        B1["Connector_ProcessMessage.cs<br/>OnProcessMessage switch + private Process*Message bodies"]
        B2["Connector_Raise.cs<br/>public events + Raise* bodies"]
        B3["Connector_SubscriptionManager.cs<br/>standalone public class ConnectorSubscriptionManager"]
        B4["EntityCache"]
        B0 ---|"same partial class"| B1
        B0 ---|"same partial class"| B2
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
        E -.->|"calls Fire* hooks and internal helpers"| F
    end
    Before ==>|"composition and delegation, behavior parity as the goal"| After
```

**Message path.** The channel wiring is unchanged. With the default `initChannels = true`, the constructor creates an In and an Out `InMemoryMessageChannel`; derived connectors can pass `false` and set their own, as `HistoryEmulationConnector` does with `PassThroughMessageChannel`. Commands the façade sends, and adapter messages flagged `IsBack()`, travel through the In channel to the adapter. Ordinary adapter output travels through the Out channel to `OnProcessMessage`, which runs the preamble and selects the case. The `_messageProcessor.Process*Message` handler then works in the order its base body did, and that order differs by handler. `ProcessSecurityMessage` resolves the security and the lookup response before it calls `RaiseReceived`. `ProcessQuotesMessage` and `ProcessLevel1ChangeMessage` notify subscribers first and may return before they update the order-book snapshot or the security values. Handlers notify in three ways:

- through a façade `Raise*` forwarder to `_eventDispatcher.Raise*`, which logs and updates state where the base body did and calls a `Fire*` hook that invokes the public event;
- through `RaiseReceived`, which invokes the typed callback the handler passes, usually an event delegate read through a `*Event` accessor such as `OrderBookReceivedEvent`, and then raises `SubscriptionReceived`, once per subscription;
- directly: `ProcessCandleMessage` invokes the `CandleReceived` delegate itself, and `ProcessSecurityRemoveMessage` calls `FireSecuritiesRemoved`.

From the components, errors and subscription failures go through `RaiseErrorCore` and `RaiseSubscriptionFailedCore` to the bodies that stay on the façade.

| Stays on the façade | Moves to a component |
|---------------------|----------------------|
| The `IConnector` and provider-interface implementation and every public member signature | Handler bodies → `ConnectorMessageProcessor` (22 public methods on `IConnectorMessageProcessor`, plus the 5 execution sub-handlers as private methods) |
| The 54 public event declarations (C# events can only be raised by their declaring type) | Event-firing orchestration (logging, `ConnectionState` transitions, subscription fan-out) → `ConnectorEventDispatcher` (44 methods on `IConnectorEventDispatcher`: 41 behind the façade forwarders, plus `RaiseOrderFailed`, `RaiseSubscriptionOnline` and `RaiseSubscriptionStopped`, which only the dispatcher has) |
| `OnProcessMessage`, its preamble and its `switch` | — |
| The `InMemoryMessageChannel` In/Out threading boundary (created when `initChannels` is `true`) | — |
| `protected RaiseError` (not virtual; it still increments `ErrorCount`, invokes `Error` and logs) and `protected virtual RaiseSubscriptionFailed` (it still invokes `SubscriptionFailed`), with their bodies. Derived classes can call both and override the second | — |
| `ConnectorSubscriptionManager` keeps its code | It now implements `IConnectorSubscriptionManager` (20 members) |

The components reach back into the façade through `internal` members and its existing public API. The `internal` members are:

- 36 `Raise*` forwarders (the other 5 forwarders are `private`);
- 38 `Fire*` invoker hooks: 37 in `Connector_Raise.cs`, plus `FireSecuritiesRemoved` in `Connector.cs`;
- 16 `*Event` delegate accessors;
- the `RaiseErrorCore` and `RaiseSubscriptionFailedCore` bridges;
- `ApplySubscriptionManagerActionsAsync`;
- six helpers widened from `private`: the `ConnectionState` setter, `GetPosition`, `EnsureGetSecurityAsync`, `GetSecurityAsync`, `ProcessSubscriptionResult` and `GetPortfolio`.

**Design rules.** The Agent Action Plan (AAP) sets seven transformation rules (§0.2.2). This is where each one shows in the diff:

| Rule | Where it shows |
|------|----------------|
| Façade preservation | `Connector` still implements `IConnector`, and its public and protected signatures and event declarations are unchanged ([§7](#7-behavior-preservation-evidence) checks 1 and 4). The rule allows only private and internal wiring, and the AAP describes the components as internal (§0.1.2). As delivered, the five new types are `public` and the public `ConnectorSubscriptionManager` gains a public interface. That additive public surface is a historical difference from the plan, and this round leaves it as delivered ([§6.1](#61-connector-decomposition)). |
| Composition over inheritance | The components are private fields that the façade delegates to, like the existing `_entityCache` and `_subscriptionManager`. `ConnectorMessageProcessor` and `ConnectorEventDispatcher` implement only their own interfaces and derive from no base class, and no inheritance chain is introduced. |
| Interface segregation | Each component has one focused interface, mirroring the matching engine's existing `IOrderMatcher`, `IOrderBook`, `IMarginController`, `IStopOrderManager`, `IPortfolioManager` and `IOrderLifecycleManager`. |
| Order preservation | The whole `OnProcessMessage` method, including its case and handler sequence, is identical to the base apart from the `_messageProcessor.` call targets ([§7](#7-behavior-preservation-evidence) check 3). Each dispatcher method must keep the order of the `Raise*` body it replaced. That is review step 2 in [§3](#3-recommended-review-order), and the dispatcher tests assert the firing order of the multi-event helpers. The order of logging and firing is kept, but `OrderEditFailed` now reads its subscribers after the error is logged rather than before ([§9](#9-review-hotspots-and-risks) hotspot 2). |
| Documentation, not mutation | The risk, matching-engine and legacy files change by comment lines only ([§7](#7-behavior-preservation-evidence) check 2). |
| Strategy pattern preserved | `IRiskRule.ProcessMessage(Message)` is unchanged: `Algo/Risk` gains comment lines only ([§7](#7-behavior-preservation-evidence) check 2, [§6.2](#62-risk-engine)). |
| Namespace stability | Every new production type is in `StockSharp.Algo`, and the new tests are in `StockSharp.Tests` ([§7](#7-behavior-preservation-evidence) check 5). |

**Other plan constraints.** The AAP names the existing code and `StockSharp.DotSettings` as the style reference: file-scoped namespaces, tab indentation and `///` XML doc comments (§0.3.1, §0.5.1, §0.8.2). The five new `Algo/` files and the three new test files follow it: each declares a file-scoped namespace, indents with tabs only and carries `///` docs, and `StockSharp.DotSettings` is not in the diff. The plan's scope patterns use trailing wildcards only, such as `Algo/Risk/**/*.cs` and `Algo.Strategies/Legacy/StrategyOld*.cs` (§0.3, §0.5.3). The user supplied no machine-enforced implementation rules, so that rule set is empty and the plan draws its constraints from the request itself (§0.3, §0.8). The work stays in this repository, with no migration and no performance or scalability target beyond behavioral parity (§0.1.1, §0.8.3).

## 5. Change map

Every file in the diff appears exactly once below. **St** is the `--name-status` code (A = added, M = modified), and **+** / **−** come from `git diff --numstat 172b82f01..e2d5db53f`.

### 5.1 Connector decomposition — 9 files, +2,218 / −1,162

| File | St | + | − | Purpose |
|------|:--:|--:|--:|---------|
| [`Algo/Connector.cs`](../../Algo/Connector.cs) | M | 41 | 6 | Façade wiring. Declares `_messageProcessor` and `_eventDispatcher`, retypes `_subscriptionManager` to `IConnectorSubscriptionManager`, constructs the components and adds `FireSecuritiesRemoved`. Widens the `ConnectionState` setter, `GetPosition`, `EnsureGetSecurityAsync` and `GetSecurityAsync` from `private` to `internal`. |
| [`Algo/Connector_ProcessMessage.cs`](../../Algo/Connector_ProcessMessage.cs) | M | 25 | 830 | Keeps `OnProcessMessage` and its switch, with every case now calling `_messageProcessor`. The handler bodies are removed. `ProcessSubscriptionResult` and `GetPortfolio(name, changePortfolio, out isNew)` are widened to `internal`. |
| [`Algo/Connector_Raise.cs`](../../Algo/Connector_Raise.cs) | M | 209 | 325 | Keeps all 54 public events. 41 `Raise*` helpers become one-line forwards to `_eventDispatcher`, `RaiseError` and `RaiseSubscriptionFailed` keep their bodies, and `RaiseOrderFailed`, `RaiseSubscriptionOnline` and `RaiseSubscriptionStopped` move to the dispatcher. Adds the 16 `*Event` accessors, 37 `Fire*` hooks and the `RaiseErrorCore`/`RaiseSubscriptionFailedCore` bridges. |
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
| [`Algo/Risk/RiskOrderErrorRule.cs`](../../Algo/Risk/RiskOrderErrorRule.cs) | M | 40 | 0 | Docs: failed executions since the last reset or successful active-order execution, against `Count`. |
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
| [`BusinessEntities/Security.Obsolete.cs`](../../BusinessEntities/Security.Obsolete.cs) | M | 222 | 0 | `<remarks>` for each of the 37 `[Obsolete]` members, giving what it held and where that now arrives in a `Level1ChangeMessage`: for the timestamps `LocalTime` and `LastChangeTime`, the message's own timestamp; for 32 scalar members, the `Level1Fields` value of the same name; for `LastTick`, `BestBid` and `BestAsk`, several fields each. |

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
| Event firing | 46 `Raise*` bodies in `Connector_Raise.cs`: 44 `private`, plus `protected RaiseError` and `protected virtual RaiseSubscriptionFailed` | 44 bodies moved to `ConnectorEventDispatcher`. The façade keeps 41 one-line `Raise*` forwarders and the `RaiseError` and `RaiseSubscriptionFailed` bodies. The dispatcher fires façade events through `internal Fire*` hooks, apart from the typed callbacks that `RaiseReceived` invokes directly. |
| Event declarations | 54 `public event` lines in `Connector_Raise.cs` | The same 54 lines, unchanged. |
| Subscription management | `ConnectorSubscriptionManager` class, held as `_subscriptionManager` | The same class, now implementing `IConnectorSubscriptionManager`. The field is typed as the interface. |

**Delegation from the façade.** The `Connector` constructor creates the components in dependency order, right after the subscription manager:

```csharp
_subscriptionManager = new ConnectorSubscriptionManager(this, transactionIdGenerator, UnsubscribeOnDisconnect);
_messageProcessor = new ConnectorMessageProcessor(this, _entityCache, _subscriptionManager);
_eventDispatcher = new ConnectorEventDispatcher(this, _subscriptionManager);
```

The components receive the entity cache and the subscription manager as constructor arguments, so the façade does not expose them as internal fields. Both components also take the concrete `Connector`, and they reach its state through `internal` members, which is why several private façade helpers became `internal`. No member that was `public` or `protected` at the base changed its signature or accessibility.

**Dispatch order preserved.** `OnProcessMessage` still logs non-time, non-quote messages, calls `ProcessTimeInterval` and awaits `RaiseNewMessage` before the `try` that wraps the switch. Once the `_messageProcessor.` prefixes are removed, the whole method at the head is textually identical to the base: the preamble, 20 active `case` labels plus a `default` branch that routes `CandleMessage` first and then any `ISubscriptionIdMessage`, the same `await`s and the same `catch` ([§7](#7-behavior-preservation-evidence) check 3).

**Events stay on the façade.** C# allows an event to be raised only by its declaring type, so all 54 declarations, including the `[Obsolete]` ones such as `NewMyTrade`, `NewOrder` and `OrderChanged`, remain in `Connector_Raise.cs`. The dispatcher fires them through the façade's `Fire*` hooks. Each hook is a single `Event?.Invoke(...)`, the same null-conditional pattern the base used. Not every event goes through a dispatcher `Fire*` call: `RaiseReceived` invokes the typed callback it is handed, the processor invokes `CandleReceivedEvent` itself and calls the `FireSecuritiesRemoved` hook in `Connector.cs` directly, and `RaiseError` and `RaiseSubscriptionFailed` still invoke `Error` and `SubscriptionFailed` on the façade. For the message processor, which must hand an event's current delegate to `RaiseReceived`, the façade exposes 16 read-only `*Event` accessors such as `OrderReceivedEvent => OrderReceived`.

**Threading boundary untouched.** The dual `InMemoryMessageChannel` construction (`Connector In (…)` and `Connector Out (…)`) in `Connector.cs`, which runs when `initChannels` is `true` (the default), is not part of the diff. Nor is the routing in `Connector_ProcessMessage.cs`: ordinary adapter output still goes through the Out channel to `OnProcessMessage`, while commands and back messages still go through the In channel to the adapter. The component handlers are called directly from `OnProcessMessage`, awaited where the base awaited, on the same call path the private handlers used, and each keeps its base order of state updates and notifications. That order is not always state first: `ProcessQuotesMessage` delivers the order book to subscribers before it updates the snapshot, and may return without updating it.

**Interface surfaces** (all public, all in `StockSharp.Algo`):

| Interface | Members | Shape |
|-----------|--------:|-------|
| `IConnectorMessageProcessor` | 22 | One method per dispatched message kind, declared in dispatch order. The nine handlers the base awaited return `ValueTask` and take a `CancellationToken`. |
| `IConnectorEventDispatcher` | 44 | One method for each of the base's 46 `Raise*` helpers except `RaiseError` and `RaiseSubscriptionFailed`, which stay on the façade. This includes four `RaiseReceived<TEntity>` overloads and `ValueTask RaiseNewMessage`. |
| `IConnectorSubscriptionManager` | 20 | 6 properties (`TransactionIdGenerator`, `SendUnsubscribeWhenDisconnected`, `ConnectionState`, `IsRestoreSubscriptionOnNormalReconnect`, `SubscriptionsOnConnect`, `Subscriptions`) and 14 methods (`Subscribe`, `UnSubscribe`, `UnSubscribeAll`, both `HandleConnected` overloads, `ProcessResponse`, `TryGetSubscription`, `GetSubscriptions`, `GetSubscribers`, `ProcessLookupResponse<T>`, `ProcessSubscriptionFinishedMessage`, `ProcessSubscriptionOnlineMessage`, `UpdateCandles`, `ClearCache`). |

**Size.** Measured with `wc -l`, the three façade partials shrink from 3,400 lines at the base to 2,514 at the head: `Connector.cs` 1,198 → 1,233, `Connector_ProcessMessage.cs` 1,558 → 752 and `Connector_Raise.cs` 644 → 529. `Connector_SubscriptionManager.cs` stays at 852 lines. The four-file `Connector` family therefore goes from 4,252 lines, the baseline the AAP cites (§0.1.2), to 3,366; that total includes the subscription manager, so it is not the size of the façade alone. The five new files total 1,942 lines. `Connector.cs` itself grows by a net 35 lines of fields, wiring and comments, so the slimming happens in the two partials whose bodies moved out.

**New public types.** `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and the three interfaces are `public`, and the existing public `ConnectorSubscriptionManager` now also implements the public `IConnectorSubscriptionManager`. That is an additive change to the public API of the `Algo` assembly, on top of the assembly-internal widening described in [§4](#4-architecture-before-and-after). The existing signatures of `Connector`, `IConnector` and the seven provider interfaces, and the members of `ConnectorSubscriptionManager`, are unchanged. The AAP describes the components as internal (§0.1.2) and limits the façade's new wiring to private and internal members (§0.2.2). The public surface is therefore a historical difference from the plan, delivered before this walkthrough, and this round leaves it as delivered.

### 6.2 Risk engine

The 23 `Algo/Risk/*.cs` files change only by added XML doc comments (+856 / −0), and [`docs/risk-rules.md`](../../docs/risk-rules.md) restates the same rules for business readers.

**The pattern.** Every rule implements one hook, `bool ProcessMessage(Message message)`, which returns `true` when the rule activates. The rule's `Action` then decides the response. The Agent Action Plan (AAP) summarizes the shape as: filter on message type → extract the monitored value → a zero threshold disables the rule → the sign of the threshold selects the direction → the boolean trigger drives the action. The catalog (§1) and the doc comments on `RiskRule` and `IRiskRule` qualify this. The zero-disables and sign-selects steps hold only for the signed-threshold rules (commission, PnL, position size, slippage). The price and volume rules stay active at a threshold of `0`. The error and frequency rules use counts, and the position-time rule uses a duration.

**The three actions** (`RiskActions`, enforced by `RiskMessageAdapter`):

| Action | Effect |
|--------|--------|
| `ClosePositions` | Builds an `OrderGroupCancelMessage` with `Mode = ClosePositions`: a close instruction delegated to the inner adapter, not a guaranteed venue outcome. On the send-in path it replaces the evaluated message, which is then not forwarded. On the inner-adapter output path it is looped back and raised first, and the original message is passed on after it. Several close triggers in one evaluation still yield one message. |
| `StopTrading` | Blocks trading. While blocked, sent-in `OrderRegister` and `OrderReplace` messages are answered with a failed execution and return before any rule evaluation; the message that set the block still passes on unless a `ClosePositions` trigger replaced it. Trading unblocks automatically when a later evaluated message triggers no rule, so the rejected orders themselves can never unblock it. |
| `CancelOrders` | Loops back an `OrderGroupCancelMessage` that cancels the active orders. |

`RiskManager` evaluates every configured rule in list order and returns all rules that activate, so one message can fire several actions. When the manager evaluates a `Reset` message, it clears every rule's state and reports none. `RiskMessageAdapter` evaluates a `Reset` that is sent in, so it also unblocks trading. A `Reset` arriving from the inner adapter is passed on without evaluation, so it neither resets the rules nor unblocks trading.

**The 16 rule classes, one line each.** These are 15 concrete rules plus the abstract base `RiskTransactionCommissionRule`. Comparisons are inclusive unless marked strict.

**Frequency window** (`RiskOrderFreqRule`, `RiskTradeFreqRule`). A qualifying message with an unset `LocalTime` is ignored. The first qualifying message opens a window that ends at its `LocalTime + Interval` and sets the count to 1 without firing. A later qualifying message timestamped strictly before that end increments the count, and the rule fires when the count is `>=` `Count` (default 10, minimum 1), so `Count` `1` still needs a second message. Firing closes the window, so the next qualifying message opens a new one. A message at or after the end also opens a new window, and neither of these messages fires. The end does not move as messages arrive, and only the end is checked, so an earlier timestamp still counts. An `Interval` of `0` cannot fire while timestamps never go backwards. The AAP (§0.7.2) describes the order count as a "sliding `Interval`"; the code, whose logic this PR does not change, uses this fixed window.

**Commission total** (`RiskTransactionCommissionRule`, the base of `RiskOrderCommissionRule` and `RiskTradeCommissionRule`). Each matching transaction `Execution` that carries a `Commission` adds it to a running total, even when the limit is `0`. The rule fires when the total is `>=` a positive `Commission` limit or `<=` a negative one, and fires again on each later such execution while the total stays past the limit. A `0` limit never fires. Only a reset clears the total.

| Rule | Fires when |
|------|-----------|
| `RiskCommissionRule` | On a money `PositionChange`, the currently reported commission reaches a positive limit (`>=`) or a negative limit (`<=`). `0` disables it. |
| `RiskErrorRule` | Each `Error` message increments a cumulative count before the comparison, and the rule fires when the count is `>=` `Count`, so `Count` `0` (the default) or `1` fires on the first error. Success never clears the count; only a reset does. |
| `RiskOrderCommissionRule` | The commission total above, counting executions with order info. |
| `RiskOrderErrorRule` | Any `Execution` that carries an error increments a failure count, and the rule fires when the count is `>=` `Count`, so `Count` `0` or `1` fires on the first failure. Only a reset or an error-free execution with order info in the `Active` state clears the count; other successes leave it unchanged. |
| `RiskOrderFreqRule` | `OrderRegister` and `OrderReplace` messages, counted in the frequency window above, reach `Count` (default 10). |
| `RiskOrderPriceRule` | On an `OrderRegister` or `OrderReplace` message, the order's price is `>=` the `Price` threshold. A replacement must also have a positive price. |
| `RiskOrderVolumeRule` | On an `OrderRegister` or `OrderReplace` message, the order's volume is `>=` the `Volume` threshold. A replacement must also have a positive volume. |
| `RiskPnLRule` | Reads `CurrentValue` from a money `PositionChange`. The first such value only seeds a baseline and never fires. After that, an `Absolute` `PnL` threshold is compared with the current value directly, and any other `Unit` type is first added to the baseline (`baseline + PnL`). A positive setting fires when the current value is `>=` that target, a negative one when it is `<=` that limit. `0` never fires. |
| `RiskPositionSizeRule` | `PositionChange.CurrentValue`, read from any `PositionChange` that carries it (no money filter), reaches a positive long cap (`>=` `Position`) or a negative short cap (`<=` `Position`). `0` disables it. |
| `RiskPositionTimeRule` | Tracks positions per security and portfolio from any `PositionChange` that carries `CurrentValue` (no money filter); messages without it are ignored. The first nonzero value records the message's `LocalTime` without firing, and a `0` value stops tracking without firing. A later nonzero update fires when that position's age (`LocalTime` minus the recorded time) is `>=` `Time`, and a `Time` message checks every tracked position the same way. Firing removes each expired entry, so the next nonzero update starts tracking again. Even with `Time` `0`, the first observation cannot fire. |
| `RiskSlippageRule` | On an `Execution` message, `ExecutionMessage.Slippage`, when present, is **strictly** above a positive `Slippage` limit (`>`) or strictly below a negative one (`<`). `0` disables it. |
| `RiskTradeCommissionRule` | The commission total above, counting executions with trade info (own trades). |
| `RiskTradeFreqRule` | Transaction `Execution` messages with trade info (own trades), counted in the frequency window above, reach `Count` (default 10). |
| `RiskTradePriceRule` | On a transaction `Execution` with trade info (own trade), the trade price is `>=` `Price`. A trade without a price never fires. |
| `RiskTradeVolumeRule` | On a transaction `Execution` with trade info (own trade), the trade volume is `>=` `Volume`. A trade without a volume never fires. |
| `RiskTransactionCommissionRule` | Abstract base that implements the commission total above. Each subclass decides which executions count by overriding `IsMatch`. |

The AAP calls these "16 concrete rule classes". The code declares `RiskTransactionCommissionRule` as `abstract`, and the catalog, after commit `a06ab0b6d`, describes them as 16 rule types: 15 concrete plus one abstract base. The existing `RiskTests.ProviderDefaultRules` test asserts that the default provider registers 15 rule types.

**The 7 infrastructure files:** `IRiskManager`, `IRiskRule`, `IRiskRuleProvider`, `RiskActions`, `RiskManager`, `RiskMessageAdapter` and `RiskRule`. Their docs cover the evaluation contract, the action enforcement and the shared persistence behavior. Every rule exposes its configuration as `[Display]`-attributed properties: the shared `Action` plus its own limits (thresholds, counts, windows or durations). `Title`, hidden from property grids, is refreshed from the rule's `GetTitle()` label whenever one of those limits changes. `Save` and `Load` persist the `Action` and the limits. `Reset` clears only runtime state (counters, windows, baselines and tracked positions) and leaves the configuration unchanged.

For worked examples and the configuration, persistence and reset behavior, see [`docs/risk-rules.md`](../../docs/risk-rules.md).

### 6.3 Matching engine

The 5 `MatchingEngine/*.cs` files change only by XML doc comments (+390 / −4). [`docs/matching-engine-rules.md`](../../docs/matching-engine-rules.md) catalogs:

- **Order matching** (`OrderMatcher`, `OrderBook`). A post-only order that would cross the book is rejected (flagged as rejected, reason "Post-only order would cross the book"). Market orders take the opposite side at any price, ignore time-in-force, never rest in the book and end `Done`; any unfilled balance is dropped. Every other order takes the limit path and fills at its price or better for its side: a buy against asks at or below its price, a sell against bids at or above it. Time-in-force applies only on that limit path. `MatchOrCancel` → FOK pre-scans the book: the order fills in full, or ends `Done` with no trades and its full balance remaining, a result that is not flagged as rejected. `CancelBalance` → IOC fills what it can and cancels the rest. `PutInQueue` or unset → GTC rests the remainder in the book. Bids are ordered best-first, highest price first; asks lowest price first.
- **Margin and forced liquidation** (`MarginController`). Required margin = `price × volume ÷ leverage`, with leverage read from `PositionInfo.Leverage` (1 when there is no position) and floored at 1. An order is rejected when `AvailableMoney` is below the required margin; the error message starts with "Insufficient funds" and gives both amounts (`$"Insufficient funds: need {needMoney}, available {portfolio.AvailableMoney}"`). Margin level = `(CurrentMoney + unrealizedPnL) ÷ BlockedMoney` when `BlockedMoney` is positive; when `BlockedMoney ≤ 0` the controller returns the sentinel `decimal.MaxValue`, an effectively infinite level. A margin call is reported when the level is `≤ MarginCallLevel`, and a stop-out (if `EnableStopOut` is set) when it is `≤ StopOutLevel`. The controller only reports these conditions and does not liquidate.
- **Stop-order triggering** (`StopOrderManager`). Stops are indexed per security. On each price tick for a security (the adapter passes Level1 last-trade prices and tick-trade prices), `CheckPrice(securityId, price, time)` evaluates only that security's stops against the tick price itself, so no earlier tick or crossing is required. A stop-loss buy triggers at or above its stop price and a stop-loss sell at or below it; the take-profit mode reverses both, and a trailing stop first resets its stop price to its offset from the best price seen so far. `CheckPrice` returns the newly triggered stops, each with the limit or market order to submit, and removes them so each fires once. A single reentrant lock serializes `Register`, `Cancel` and `Replace` against `CheckPrice`, and the docs mark this as an invariant to preserve.
- **Emulated bookkeeping** (`EmulatedPortfolioManager`). Portfolios and positions are held in memory only. The docs cover the money identities, trade application, blocked money and on-demand unrealized PnL.

The five deleted lines in this area and the legacy area are one-line XML `<summary>`/`<remarks>` texts replaced by longer ones: `/// Order book level containing orders.`, `/// Order book implementation.` and `/// Create a new order book.` in `OrderBook.cs`, `/// Order matcher implementation.` in `OrderMatcher.cs`, and `/// Emulator.` in `MarketEmulatorOld.cs`.

### 6.4 Legacy and obsolete code

All 14 files gain comments only. Nothing is deleted, moved or re-annotated: the `[Obsolete]` attributes were already present at the base. The verdict for every item is **legacy-but-preserve**. The AAP (§0.7.3) treats a legacy type as load-bearing, to be preserved and documented rather than deleted, when any of three criteria holds: **(a)** active tests still reference it; **(b)** its `[Obsolete]` message retains it for reference or equivalence; **(c)** the specification's future-phase note names it as coexisting with its replacement. The last column names the criteria each item meets.

| Item | What it is | Why it is legacy | Superseded by | Why it stays |
|------|------------|------------------|---------------|--------------|
| `MarketEmulatorOld` (`Algo.Testing/MarketEmulatorOld.cs`, 3,760 lines at the base, 3,790 at the head) | The first-generation (V1) in-memory exchange and paper-trading emulator: matching, order books, own trades and portfolio bookkeeping in one class | A large monolith, already marked `[Obsolete("Use MarketEmulator instead.")]` | `StockSharp.Algo.Testing.Emulation.MarketEmulator` (V2), built on the MatchingEngine components | **(a)** and **(c)**; its `[Obsolete]` message names only the replacement, so (b) does not apply. `MarketEmulatorComparisonTests` (24 tests) and `MarketEmulatorFeatureTests` (21) feed V1 and V2 the same inputs in scripted scenarios and compare the output messages pair by pair, on the fields their comparers check, not for every input or payload field ([§7](#7-behavior-preservation-evidence) check 7). |
| `StrategyOld` and its 11 partial fragments (`Algo.Strategies/Legacy/StrategyOld*.cs`) | The original monolithic strategy engine: lifecycle, orders, trades, positions, PnL, subscriptions, rules and trading helpers in one type | Marked `[Obsolete("Use Strategy instead. …")]`, and kept only for reference and equivalence testing | The modern `Strategy` engine, with its `StrategyEngine`, `OrderPipeline`, `TradePipeline`, `PositionPipeline` and `SubscriptionRegistry` collaborators | **(a)**, **(b)** (its message says it is "kept only for reference and equivalence testing") and **(c)**. The strategy suites construct it: `StrategyDecomposedFullEquivalenceTests` compares both engines' normalized event streams in its backtest scenarios, `StrategyReferenceSurfaceTests` applies the same surface checks to each engine, and some parity cases compare single behaviors; the other strategy tests mostly exercise the modern engine alone ([§7](#7-behavior-preservation-evidence) check 7). `StrategyOld_Obsolete.cs` carries the migration map in its `[Obsolete]` messages, for example `OrderRegistered` → `OrderReceived`, `NewMyTrade` → `OwnTradeReceived` and `PnLReceived` → `PnLReceived2`. |
| `Security.Obsolete.cs` (`BusinessEntities/`) | A `partial class Security` fragment with 37 `[Obsolete("Use Level1ChangeMessage.")]` market-state and change-time properties, such as `LocalTime`, `StepPrice`, `LastTick`, `BestBid`, `OpenPrice` and `HighPrice` | Live market state is now delivered as timestamped `Level1ChangeMessage` updates instead of mutable entity properties | `Level1ChangeMessage`, though not always one field per member. The timestamps `LocalTime` and `LastChangeTime` correspond to the message's own `LocalTime` and `ServerTime`. Scalar members such as `StepPrice`, `OpenPrice` and `HighPrice` map to the `Level1Fields` value of the same name (32 members). Compound members map to several fields: `LastTick` to `LastTradePrice`, `LastTradeVolume` and `LastTradeTime`; `BestBid` to `BestBidPrice` and `BestBidVolume`; `BestAsk` to `BestAskPrice` and `BestAskVolume`. Their remarks also name the aggregate `Level1Fields.LastTrade`, `BestBid` and `BestAsk`, which are themselves `[Obsolete]` | Backward compatibility for existing consumers. **(a)**: active tests still read some members; for example, `ConnectorMarketDataProtectionTests` asserts that `Security.LastTick`, `BestBid` and `BestAsk` stay unset. The message names only the replacement, so (b) does not apply, and the future-phase note (c) concerns the two engines. |

**`ChildStrategies`.** The AAP's fourth `StrategyOld` migration example (§0.7.3) describes `ChildStrategies` as "marked removed". The member is not removed. Child strategies are an unsupported feature, and the property remains on both engines, hidden by `[Browsable(false)]` and marked `[Obsolete("Child strategies no longer supported.")]`: on `StrategyOld` in `StrategyOld_Obsolete.cs` and on the modern `Strategy` in `Strategy_HighLevelMisc.cs`, unchanged from the base. `StrategyDecomposedEquivalenceTests.ChildStrategies_IsHiddenAndObsoleteOnBothEngines` asserts this.

**Coverage of other `[Obsolete]` members.** The AAP (§0.1.2, §0.3.1) also scopes `[Obsolete]`-tagged members repo-wide within the in-scope directories. In the five projects that hold this PR's in-scope files, `git grep -hE '^\s*\[Obsolete' e2d5db53f -- Algo Algo.Testing Algo.Strategies BusinessEntities MatchingEngine | wc -l` counts 185 attribute lines in 44 files, the same 185 as at `172b82f01`. The three areas above hold 52 of them (`MarketEmulatorOld.cs` 1, `StrategyOld*.cs` 14, `Security.Obsolete.cs` 37), and the diff adds purpose and replacement docs to 51; `StrategyOld.OnStarted(DateTimeOffset)` keeps only its existing summary and its "Use OnStarted2 instead." message. The other 133, in 39 files, gain no new docs. Examples are `SendInMessage` and `SendOutMessage` in `Algo/Connector_ProcessMessage.cs` ("Use SendInMessageAsync instead." and "Use SendOutMessageAsync instead."), 14 events in `Algo/Connector_Raise.cs`, and 45 attributes under `Algo/Storages`, persistence code that the AAP excludes (§0.3.2). This gap predates this refine round and stays as delivered.

None of these items is marked safe to remove. Retiring them is left to a future phase, once equivalence is fully established.

### 6.5 Tests

All three files are new MSTest classes deriving from `BaseTestClass`. MSTest, Moq and `Ecng.UnitTesting` come from `common_target_tests.props`, which `Tests/Tests.csproj` imports, so no package is added. Only the dispatcher suite uses Moq: it mocks `IConnectorSubscriptionManager` and `IMessageAdapter`. The processor suite uses a hand-written `MessageAdapter` double (`ConnectDisconnectAdapter`) that echoes connect and disconnect, and the subscription suite drives the real `ConnectorSubscriptionManager` over a `TestReceiver` log source. Counts come from `[TestMethod]` attributes in the source (no `[DataRow]` cases are used) and match the 127 tests executed in [§8](#8-how-to-verify-locally). No existing test file is modified.

| File | Tests | Coverage |
|------|------:|----------|
| `ConnectorMessageProcessorTests` | 52 | **31 handler tests** call each `IConnectorMessageProcessor` method on a processor built over a live façade and assert the observable effect. They cover connect (with and without an error) and disconnect for own and foreign adapters, connection lost and restored, quotes, Level1, news, boards and board states, securities, data types, six execution cases (including an unsupported data type that throws), portfolios, positions, subscription response, finished and online, candles, generic subscription messages, the error message, security removal and password change. **2 order tests** drive the real `OnProcessMessage` and assert that the preamble runs before the handler and that connect and disconnect dispatch order is preserved. **19 `OnProcessMessage_Route_*` tests** assert that 17 of the 20 cases and both `default` branches route to the right handler. Of the other three cases, Connect and Disconnect are routed in the real-adapter order test, and Error has a direct handler test only. 38 tests carry `[Timeout(10000, CooperativeCancellation = true)]`. |
| `ConnectorEventDispatcherTests` | 50 | Every `IConnectorEventDispatcher` method is called, including all four `RaiseReceived` overloads. Most tests assert that the right façade event fires with the same arguments. Some assert other effects instead or as well: `RaiseOrderFailed_InvokesSuppliedFailedCallback` checks only the callback the test supplies; the four `RaiseReceived` overload tests check that callback and `SubscriptionReceived`; the `RaiseConnected`, `RaiseDisconnected` and no-subscriber tests check `ConnectionState`; two `RaiseReceived` tests check the returned or `out` online flag; one verifies the call to the mocked manager; and four check `ArgumentNullException` guards. The tests cover connection-state transitions, the obsolete legacy events, `RaiseMassOrderCanceled`/`…CancelFailed` and the lookup results firing both event variants in order, `RaiseSequence_FiresEventsInExactOrder`, `RaiseReceived` firing the typed callback before `SubscriptionReceived` and resolving subscriptions through the manager, and no-subscriber safety. |
| `SubscriptionManagerInterfaceTests` | 25 | `ConnectorSubscriptionManager` used only through `IConnectorSubscriptionManager`: property defaults and setters, `Subscribe` (including order-status actions), `UnSubscribe` (connected and disconnected), `UnSubscribeAll`, both `HandleConnected` overloads (first connect, reconnect with restore disabled, filter, null guards), `ProcessLookupResponse`, `UpdateCandles`, `ProcessResponse` (unexpected-cancel detection), a full active → online → finished lifecycle, and the query and cache members. |

### 6.6 Build pin (`Directory.Build.targets`)

[`Directory.Build.targets`](../../Directory.Build.targets) is build configuration, added in the last commit (`e2d5db53f`) after the Project Guide was written. MSBuild imports it automatically after each project file, and it uses `PackageReference Update` items, so it changes the version of a package only where a project already references that package. No `.csproj` or `.props` file is edited.

- It pins the 19 Ecng.* packages that `$(EcngVer)` = `1.0.*` would float to the nuget.org release set of 2026-07-16, for example `Ecng.Net` 1.0.527, `Ecng.ComponentModel` 1.0.454 and `Ecng.UnitTesting` 1.0.287. According to the file and its commit message, later Ecng releases changed the `SettingsStorage` persistence API, so `1.0.*` no longer compiles `Messages/MessageAdapter.cs` (CS0115).
- For `$(NetTfm)` (`net10.0`), it pins `MSTest.TestAdapter` and `MSTest.TestFramework` to 4.3.2, the version `Ecng.UnitTesting` 1.0.287 is built against, instead of the floating `4.*`. That avoids conflicting MSTest assemblies (MSB3277).

**Declared versus effective dependencies.** The table lists the dependencies the AAP inventories (§0.6.1, §0.6.2). **Declared** is what the project and props files request, unchanged by this PR. **Effective** is what `dotnet list StockSharp_Tests.slnx package` reports for the restored `net10.0` projects at `e2d5db53f`: a pinned package shows the pin, and a floating range shows the version that restore resolved from the feed for this walkthrough, which a later restore may resolve differently.

| Where | Declared (source) | Effective |
|-------|-------------------|-----------|
| `Algo` | `Ecng.Net`, `Ecng.IO.Compression`, `Ecng.StringSearch`, `Ecng.Compilation`, `Ecng.Linq` at `$(EcngVer)` = `1.0.*` (`Algo/Algo.csproj:7–12`, `common_versions.props:30`) | Pinned: 1.0.527, 1.0.40, 1.0.255, 1.0.319, 1.0.177 |
| `Algo` | `MathNet.Numerics` at `$(MathNumVer)` = `6.0.0-beta2` (`Algo/Algo.csproj:11`, `common_versions.props:33`) | 6.0.0-beta2, not pinned |
| `BusinessEntities` | `Ecng.Configuration`, `Ecng.Drawing` at `$(EcngVer)` (`BusinessEntities/BusinessEntities.csproj:7–8`) | Pinned: 1.0.267, 1.0.180 |
| `Algo.Strategies` | `Ecng.GeneticSharp` at `$(EcngVer)` (`Algo.Strategies/Algo.Strategies.csproj:4`) | Pinned: 1.0.3 |
| `MatchingEngine` | No package. `Messages.csproj` is its only project reference (`MatchingEngine/MatchingEngine.csproj:4`). | No package |
| Test harness (`common_target_tests.props:10–14`, imported by `Tests/Tests.csproj:2`) | `Moq` at `$(MoqVer)` = `4.*`, `Ecng.UnitTesting` at `$(EcngVer)`, `Microsoft.NET.Test.Sdk` at `$(MsTestSdkVer)` = `18.*`, `MSTest.TestAdapter` and `MSTest.TestFramework` at `$(MsTestVer)` = `4.*` (`common_versions.props:24–25, 47`) | `Moq` 4.21.0 (resolved), `Ecng.UnitTesting` 1.0.287 (pinned), `Microsoft.NET.Test.Sdk` 18.12.0 (resolved), MSTest 4.3.2 (pinned) |
| Test-only database packages (`Tests/Tests.csproj:9–11`) | `Ecng.Data.Ado` and `Ecng.Data.SqlServer` at `$(EcngVer)`, `Microsoft.Data.SqlClient` at `$(MsSqlClientVer)` = `6.*` (`common_versions.props:51`) | Pinned: 1.0.73, 1.0.42; `Microsoft.Data.SqlClient` 6.1.8 (resolved) |
| XML documentation | `GenerateDocumentationFile` is `true` for libraries (`common_target_net.props:7`) and `false` for tests (`common_target_tests.props:4`) | Unchanged |

The `net6.0` values the AAP also lists, `Microsoft.NET.Test.Sdk` 17.13.0 and MSTest 3.11.1 (`common_versions.props:14–15`), are inactive because no `net6.0` target is built ([§9](#9-review-hotspots-and-risks) hotspot 9). The new tests inherit MSTest, Moq and `Ecng.UnitTesting` from `common_target_tests.props` and add no package. The pin's other eight Ecng entries fix versions for references that other projects declare, for example `Ecng.ComponentModel` in `Localization`, `Ecng.Logging` in `Messages`, `Ecng.Data` in `Algo.Export`, and `Ecng.Compilation.Roslyn` and `Ecng.Interop` in `Samples/` projects outside `StockSharp_Tests.slnx`. Wherever it applies, the pin changes which version resolves, never which package IDs are declared.

The AAP puts build configuration out of scope (§0.3.2) and states that no packages are added, updated or removed (§0.6.2). The pin adds no package and changes no declared package ID, but it does fix the versions that the floating references resolve to. It was added in commit `e2d5db53f` to keep the tree buildable against today's feed. This is a historical, informational difference from the AAP: like the Project Guide ([§6.7](#67-project-guide)), the pin lies outside the AAP's exhaustive file layout (§0.3.1, §0.4.1), and it stays as delivered in this round. Adopting newer Ecng releases, or moving the pin into a separate change, is possible future maintenance, not a decision for this review.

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

**Scope.** The Guide, like the build pin ([§6.6](#66-build-pin-directorybuildtargets)), is a path outside the AAP's exhaustive file layout (§0.3.1, §0.4.1: "Files not listed are unchanged"). It is a historical, informational difference that stays as delivered in this round, and this walkthrough does not edit it. Its hours, sign-off items and next steps stand as written.

**How this walkthrough relates to the Guide's walkthrough item.** The Guide lists "Package the sales-demo walkthrough using the clean reviewable diff and the reverse-engineered catalogs as proof points" as next step 5 (Low) in its §1.6, and "Sales-demo walkthrough packaging" (2 hours, Low) in its §2.2 remaining work. This document is a different artifact: a code-review tour of the diff. It does not package the sales demo and does not complete any of the Guide's sign-off items (code review, parity sign-off, business sign-off, full-solution build). Those items remain open as the Guide lists them.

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

Within the four `Connector` files (the three façade partials and `Connector_SubscriptionManager.cs`), the only removed lines that mention `public` or `protected` are `RaiseError` and `RaiseSubscriptionFailed`, which were moved and re-added with identical signatures, and the `ConnectorSubscriptionManager` declaration, which was re-added with `: IConnectorSubscriptionManager` appended.

**2. The Risk, MatchingEngine and legacy changes are comments only.** The command below prints nothing and exits 0. It reads only hunk bodies, skipping each file's `diff --git`, `index`, `---` and `+++` header lines, and prints every added or removed line whose content is neither blank nor starts with `//` (which covers `///`). So every added or removed line in those 42 files is a `///` or `//` comment or a blank line. It added 1,661 lines (1,584 `///`, 74 `//`, 3 blank) and deleted 5, all `///` ([§6.3](#63-matching-engine)).

```bash
git diff 172b82f01..e2d5db53f -U0 -- Algo/Risk MatchingEngine Algo.Testing/MarketEmulatorOld.cs \
  Algo.Strategies/Legacy BusinessEntities/Security.Obsolete.cs \
  | awk '/^diff --git /{h=1; next} /^@@/{h=0; next} !h && /^[+-]/ && substr($0,2) !~ /^[[:space:]]*(\/\/.*)?$/'
```

**3. The dispatch method is identical apart from its call targets.** The command below prints nothing. It extracts the whole `OnProcessMessage` method (114 lines at both revisions), removes only the `_messageProcessor.` prefixes from the head copy and compares the two texts. The empty diff therefore covers the preamble, the 20 active `case` labels in order (the commented-out `//case MessageTypes.Time:` is compared as text), the `CandleMessage` and `ISubscriptionIdMessage` type tests in `default`, the 22 handler calls and their arguments, all ten `await`s (`RaiseNewMessage` and nine handlers) and the `try`/`catch` that routes to `RaiseError`. It does not compare the handler bodies, which review step 1 in [§3](#3-recommended-review-order) covers.

```bash
m() { git show "$1":Algo/Connector_ProcessMessage.cs \
  | awk '/protected virtual async ValueTask OnProcessMessage/,/^\t}$/'; }
diff <(m 172b82f01) <(m e2d5db53f | sed 's/_messageProcessor\.//g')
```

**4. The event declarations are identical.** The command below prints nothing, and the head still declares 54 public events.

```bash
diff <(git show 172b82f01:Algo/Connector_Raise.cs | grep -E '^\s*public event ') \
     <(git show e2d5db53f:Algo/Connector_Raise.cs | grep -E '^\s*public event ')
```

**5. Namespaces are preserved.** `git diff 172b82f01..e2d5db53f -U0 | grep -E '^[+-]\s*namespace '` shows only additions: `namespace StockSharp.Algo;` in the five new `Algo/` files and `namespace StockSharp.Tests;` in the three new test files. No existing namespace line is changed or removed.

**6. Existing tests are untouched.** `git diff --name-status 172b82f01..e2d5db53f -- Tests` lists only the three added test files.

**7. Parity and equivalence suites.** The focused filters for these suites passed at the head ([§8](#8-how-to-verify-locally) gives the observed results). A pass in a focused run is not a pass in every full-suite run (see the strategy row). Each row states what its guard checks; none of them establishes equivalence for every input:

| Guard | What it proves |
|-------|----------------|
| `MarketEmulatorComparisonTests` (24) together with the other `MarketEmulator*`, `OrderMatcherTests` and `EmulatorChannelIntegrationTests` (119 in total) | 45 of the 119 feed V1 `MarketEmulatorOld` and V2 `MarketEmulator` the same inputs in scripted scenarios (limit, IOC, FOK, market and post-only orders; cancel, replace, expiry, order status, group cancel and close-positions; PnL and blocked money; tick, candle, Level1 and order-log input) and compare the outputs. `MarketEmulatorComparisonTests` (24) asserts equal message counts and runs `Helper.CheckEqual` on each message pair in order; `CheckEqual` checks a per-type set of fields, and for `PositionChangeMessage` it requires every V1 change key in V2 but does not reject extra V2 keys. `MarketEmulatorFeatureTests` (21) requires zero differences from its own comparer. That comparer checks the message count and the type at each index; on `ExecutionMessage`, a selected set of fields (security, portfolio, client, broker and depository codes; both transaction ids and the string and board order ids; order flags, price, volumes, side, balance, type, status, state, time in force and expiry; trade string id, price, volume, status, origin side and open interest; comments, system and up-tick flags, commission, slippage, latency and `UserOrderId`; the error text; and the condition's type only); and on `PositionChangeMessage`, its identifying fields and every change key and value in both directions. It skips the generated `OrderId` and `TradeId`, leaves out `ExecutionMessage` fields such as `PnL`, `Position` and `StrategyId`, compares no `ServerTime` or `LocalTime` timestamps, and compares other message types by type only. The other 74 exercise V2 or the matching engine alone: `MarketEmulatorTests` (40), `OrderMatcherTests` (25), `EmulatorChannelIntegrationTests` (8) and `BacktestingTests.MarketEmulator_OrderRegistration_ProducesExecutionMessage`. They show V1/V2 agreement and unchanged matching behavior in these scenarios and on these fields, not for every input or payload field. |
| `StrategyDecomposedFullEquivalenceTests` (11), `StrategyDecomposedParityTests` (2), `StrategyDecomposedEquivalenceTests` (61, including the `Parity_Risk_*` cases), `StrategyDecomposedTests` (67), `StrategyReferenceSurfaceTests` (8), 149 in total | The suites check different things. `StrategyDecomposedFullEquivalenceTests` (11) runs both engines through the same deterministic backtest scenarios and compares their normalized event streams (ids replaced by ordinals; local times and latency values excluded). `StrategyReferenceSurfaceTests` (8) applies the same must-fire event and property checks to each engine separately. `StrategyDecomposedParityTests` (2) and 9 of the 29 `Parity_*` cases in `StrategyDecomposedEquivalenceTests` (61) compare single behaviors side by side, and 4 of its cases compare the two types' property sets and `[Browsable]`/`[Obsolete]` attributes; its other 48 (20 `Parity_*`, 17 `Gap_*`, 10 pipeline, `StrategyEngine` and SMA tests, and one attribute check) exercise the modern engine alone. `StrategyDecomposedTests` (67) are predominantly component tests of the modern engine and its collaborators (64); its other three, all `IndicatorSource` cases, are one `StrategyOld`-only case and two side-by-side cases. `StrategyOld` is therefore a valid oracle for those scenarios and observables only. `StrategyDecomposedEquivalenceTests.Parity_IsFormed_NativeTransitionAndCanTradeGate` has failed intermittently in full-suite runs at both base and head (and `Parity_WaitAllTrades_WiresCancelOnStopRuleOnRegistration` once at base), although the focused filter passed ([§8](#8-how-to-verify-locally)). |
| `RiskTests` (48) | The existing, unchanged suite passes over the comment-only Risk changes (check 2), so the rule behavior it exercises is unchanged. It includes `ProviderDefaultRules`, which asserts that `InMemoryRiskRuleProvider` registers 15 rule types, one each. |
| The 127 new seam tests | They pin the extracted components' dispatch routing, event order and subscription behavior in the scenarios they construct. They run against the head only and make no comparison with the base, and none changes subscribers while an event is being raised ([§9](#9-review-hotspots-and-risks) hotspot 2). |
| The whole suite | It includes the existing, unchanged `Connector*` and `SubscriptionManager*` suites and `BacktestingTests`, which drive the `Connector` pipeline end to end, including through `HistoryEmulationConnector`. It is not fully green: [§8](#8-how-to-verify-locally) gives its results, and [§11](#11-known-pre-existing-issues) the known failures. |

## 8. How to verify locally

Run the commands below from the repository root with a .NET 10 SDK. The build, full suite and package audit use `StockSharp_Tests.slnx` (22 projects), because the full `StockSharp.slnx` also needs the external `../Connectors` checkout. The focused runs use its only test project, `Tests/Tests.csproj`. No database, service or credential is needed.

**Linux setup.** Before running tests on Linux, point the Documents folder at a fresh writable directory. The test assembly's `[AssemblyInitialize]` (`Tests/AsmInit.cs`) calls `CompilationExtensions.Init`, which creates `<Documents>/StockSharp/Python` (`Paths.PythonUtilsPath` in `Configuration/Paths.cs`) and writes Python extension files there. .NET on Linux takes `<Documents>` from `XDG_DOCUMENTS_DIR` when it holds an absolute path. Without the override, the run writes into your own Documents folder, and concurrent runs on one machine write the same files. In the shell that runs the tests:

```bash
export XDG_DOCUMENTS_DIR="$(mktemp -d)"
```

**Recorded runs.** Apart from the earlier gate baseline noted below the head results, every result in this section and in [§11](#11-known-pre-existing-issues) comes from runs on 2026-12-01 (UTC) on one Linux host with .NET SDK 10.0.404, building `net10.0` in Release. The head runs used a checkout whose code is identical to `e2d5db53f`; the only later change is this walkthrough. The test runs were made one at a time. Each set the Documents override above and `CI=true` (no test in `Tests/` reads it), and passed `--results-directory` outside the checkout and `--logger trx`. The build also passed `-nodeReuse:false -p:UseSharedCompilation=false -m:2`, which control only build-server reuse and parallelism. Each test run wrote a TRX result log, the two full runs also wrote a Cobertura coverage report, and each build wrote a build log. Those result files are not part of this PR, whose only change after `e2d5db53f` is this walkthrough, and no CI run exists for either revision. The counts, outcomes, durations, warning comparison and audit result below and in [§11](#11-known-pre-existing-issues) are therefore reported observations of those runs, each identified by revision, command and UTC time window, and can be checked by re-running the commands shown. A test run's window is the start and finish time in its TRX log, so it includes start-up and is slightly longer than the duration `dotnet test` reported; a build is identified by the finish time and duration in its log. The host was shared with other builds and test runs and heavily loaded (a load average of about 11 on 4 cores when sampled), so durations are indicative only, and timing-sensitive tests may behave differently on an idle machine.

| Step | Command | Observed at the head |
|------|---------|----------------------|
| Build | `dotnet build StockSharp_Tests.slnx -c Release` | Exit 0, **0 errors**, 48 warnings (46 CS0618, 2 CS1574) in 10 files, none of which this PR changes ([§11](#11-known-pre-existing-issues)). Finished at 00:26 UTC after 48 s. |
| Connector seams | `dotnet test Tests/Tests.csproj --no-build -c Release --blame-hang-timeout 300s --filter 'FullyQualifiedName~ConnectorMessageProcessorTests\|FullyQualifiedName~ConnectorEventDispatcherTests\|FullyQualifiedName~SubscriptionManagerInterfaceTests'` | **127/127 passed** (52 + 50 + 25), 10 s |
| Risk engine | `dotnet test Tests/Tests.csproj --no-build -c Release --blame-hang-timeout 300s --filter 'FullyQualifiedName~RiskTests'` | **48/48 passed**, 1 s |
| Matching engine and emulator parity | `dotnet test Tests/Tests.csproj --no-build -c Release --blame-hang-timeout 300s --filter 'FullyQualifiedName~MarketEmulator\|FullyQualifiedName~OrderMatcherTests\|FullyQualifiedName~EmulatorChannelIntegrationTests'` | **119/119 passed**, 3 s |
| Strategy and legacy parity | `dotnet test Tests/Tests.csproj --no-build -c Release --blame-hang-timeout 300s --filter 'FullyQualifiedName~StrategyDecomposed\|FullyQualifiedName~StrategyReferenceSurfaceTests'` | **149/149 passed**, 1 min 15 s |
| Full suite, with coverage (excludes the hanging test, [§11](#11-known-pre-existing-issues)) | `dotnet test StockSharp_Tests.slnx --no-build -c Release --filter 'FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing' --blame-hang-timeout 300s --collect "Code Coverage;Format=cobertura"` | TRX window 00:26:31–00:34:37 UTC. Wrote a Cobertura coverage report. 4,542 total: **4,527 passed, 11 skipped, 4 failed** (4,531 executed in the TRX log), 7 min 40 s. Failed: `CompilationTests.PythonAnalyticsScripts`, `StrategyDecomposedEquivalenceTests.Parity_IsFormed_NativeTransitionAndCanTradeGate`, `ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll` and `MessageChannelTests.InMemoryChannel_MessageByLocalTimeQueue_OutOfOrderTimes_SortsCorrectly`. The 11 skips are the `ExportTests` SQL Server cases. [§11](#11-known-pre-existing-issues) classifies each failure against the base run below and the isolated re-runs. |
| Vulnerable packages | `dotnet list StockSharp_Tests.slnx package --vulnerable --include-transitive` | All 22 projects report that they have no vulnerable packages given the current sources (nuget.org). Run at about 00:35 UTC. |

**Earlier gate baseline.** An earlier whole-package gate run, recorded for the head code in the same verification environment before the recorded runs (code identical to `e2d5db53f`, `net10.0` in Release, .NET SDK 10.0.404 on Linux), used the full-suite command in the table, with the hang exclusion, `--blame-hang-timeout 300s` and `--collect "Code Coverage;Format=cobertura"`. It reported 4,542 total: **4,529 passed, 11 skipped (the `ExportTests` SQL Server cases), 2 failed**: `ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll` and `CompilationTests.PythonAnalyticsScripts`. Its result files were not kept, so these figures are cited as reported, not re-verified, and are kept separate from the recorded runs. Both of its failures are among the four failures of the recorded head run. `StrategyDecomposedEquivalenceTests.Parity_IsFormed_NativeTransitionAndCanTradeGate` and `MessageChannelTests.InMemoryChannel_MessageByLocalTimeQueue_OutOfOrderTimes_SortsCorrectly`, which failed in the recorded head run, are not among its failures, so they passed in it. That is consistent with the intermittent behavior [§11](#11-known-pre-existing-issues) describes.

**Base comparison.** The base `172b82f01` was extracted as a plain tree (no `.git`) into a fresh directory, with the head's build pin (`Directory.Build.targets` from `e2d5db53f`) added so that both revisions resolve the same package versions, and the same build and full-suite commands were run from that directory. To repeat it, paste the block below into the shell from the repository root, where `git archive` reads the whole tree. It creates a new temporary directory with `mktemp -d` on every run, so it never writes into an existing directory, and it stops with a non-zero exit status if creating the directory, archiving, extracting or writing the pin fails. When it succeeds, the shell is in the extracted base. Run the Build and Full suite commands from the head table there, in the same shell so that the Documents override from the Linux setup still applies, then return with `cd -`. Afterwards, `rm -rf -- "${base_dir:?}"` deletes the directory.

```bash
base_dir="$(mktemp -d)" &&
  (set -o pipefail; git archive 172b82f01 | tar -x -C "$base_dir") &&
  git show e2d5db53f:Directory.Build.targets > "$base_dir/Directory.Build.targets" &&
  cd "$base_dir"
```

| Step | Observed at the base (`172b82f01` with the pin) |
|------|-------------------------------------------------|
| Build | Exit 0, **0 errors**, 48 warnings. Finished at 00:35:54 UTC after 1 min 0 s. The file, line, code and message of every warning match the head's exactly, compared between the two build logs. |
| Full suite | TRX window 00:35:55–00:43:05 UTC. 4,415 total, because the 127 seam tests do not exist at the base: **4,401 passed, 11 skipped (the same `ExportTests` cases), 3 failed** (4,404 executed in the TRX log), 6 min 43 s. Failed: `CompilationTests.PythonAnalyticsScripts`, `StrategyDecomposedEquivalenceTests.Parity_IsFormed_NativeTransitionAndCanTradeGate` and `StrategyDecomposedEquivalenceTests.Parity_WaitAllTrades_WiresCancelOnStopRuleOnRegistration`. |

**Isolated re-runs.** Each test that failed in either full run, plus `CompilationTests.PythonAnalyticsScriptsParallel` and `MarketDataGeneratorTests.TradeGenerator_LargeNumberOfTrades_NoMemoryLeak`, was then run alone at the head and at the base, alternating between them, with the focused-run options above and `--filter 'FullyQualifiedName=StockSharp.Tests.<Class>.<Method>'`: three times at each revision for the Python tests and twice for the others. The hanging test was run alone at each revision with `--blame-hang-timeout 60s`. Together with the four focused runs in the head table, these 32 re-runs and two hang runs make 38 runs, each with its own TRX log, made between 00:49:57 and 00:59:48 UTC. [§11](#11-known-pre-existing-issues) gives the outcomes.

In the filters, `|` is MSTest's OR operator. Type it as a plain `|`; it is escaped in the Markdown source only so the table renders. Keep the filters in single quotes: interactive Bash applies history expansion to `!` inside double quotes, so a double-quoted `!~` filter fails with `event not found` before `dotnet` starts.

To repeat the diff-level checks, use the commands in [§7](#7-behavior-preservation-evidence) and `git diff --shortstat 172b82f01..e2d5db53f`.

## 9. Review hotspots and risks

The risk levels for the three seams follow the AAP's ranking (§0.7.1).

| # | Hotspot | Why it matters | Risk | What guards it |
|--:|---------|----------------|------|----------------|
| 1 | **Dispatch order** in `OnProcessMessage` and the moved handler bodies | The handler order determines the order of downstream events, which strategies depend on. Any handler body copied with a reordered side effect would change behavior. | Medium–high | [§7](#7-behavior-preservation-evidence) check 3 for the dispatch method (the handler bodies are compared in review step 1), and the 52 processor tests and the strategy and emulator parity suites for the scenarios they exercise |
| 2 | **Event sequence** in `ConnectorEventDispatcher` | Each dispatcher method must keep the order of its base body. For example, `RaiseMassOrderCanceled` fires `MassOrderCanceled` and then `MassOrderCanceled2`; the lookup results fire the legacy event and then its `…2` variant; `RaiseConnected` sets `ConnectionState` and then fires its one event, `Connected`, without logging; `RaiseConnectionError` sets `Failed`, fires `ConnectionError` and then logs; `RaiseNewMyTrade` logs and then fires. One known timing difference exists. The base passed the current `OrderEditFailed` delegate to `RaiseOrderFailed`, so the recipients were fixed before the error was logged. The head passes the `FireOrderEditFailed` method, which reads the event when it is invoked, after logging. A subscribe or unsubscribe between those two points can therefore change who receives the notification. Logging still precedes the callback, and the register- and cancel-failure variants read their events after logging at both revisions. | Medium | `RaiseSequence_FiresEventsInExactOrder`, the other 49 dispatcher tests, and strategy equivalence, for the scenarios they exercise. No test changes subscribers during `RaiseOrderEditFailed`. |
| 3 | **Threading boundary** (dual In/Out `InMemoryMessageChannel`, created when `initChannels` is `true`, the default) | Ordinary adapter output reaches `OnProcessMessage` through the Out channel, and commands and back messages reach the adapter through the In channel. Strategies rely on handlers running on the Out channel's processing path. | Low: the channel construction and routing code are not in the diff, and the handlers are still called from `OnProcessMessage` | The diff itself, and the whole suite ([§8](#8-how-to-verify-locally)) |
| 4 | **Subscription-manager abstraction** | Retyping `_subscriptionManager` to the interface changes only how the call is dispatched; the instance is the same. | Lowest | 25 interface tests, and the existing `SubscriptionManagerTests`, `SubscriptionManagerMockTests` and `SubscriptionManagerConnectorTests` |
| 5 | **`internal` widening and coupling** | The components take the concrete `Connector`. The three façade partials now declare 99 `internal` members, where the base had none: 36 `Raise*` forwarders, 38 `Fire*` hooks, 16 `*Event` accessors, the two `*Core` bridges, `ApplySubscriptionManagerActionsAsync` and the widened helpers. The seams are formalized, but the components are not independent of the façade. | Low (assembly-internal surface only; the public additions are hotspot 6); a maintainability trade-off | Review judgment |
| 6 | **New public types** | `ConnectorMessageProcessor`, `ConnectorEventDispatcher` and the three interfaces become part of the `Algo` assembly's public API, including constructors that take `Connector` and `EntityCache`, and the existing public `ConnectorSubscriptionManager` gains a public implemented interface. This is an additive public-API change; existing façade and provider signatures are unchanged. The AAP planned internal components with private and internal wiring (§0.1.2, §0.2.2), so the public surface is a historical difference that this round leaves as delivered ([§6.1](#61-connector-decomposition)). | Low; an additive public-API change, informational | Review judgment |
| 7 | **Reverse-engineered catalogs** | `docs/risk-rules.md`, `docs/matching-engine-rules.md` and the XML docs state business intent inferred from code. Each catalog says the source is authoritative where they differ. The catalog also refines the AAP's "universal" risk pattern, and it counts 15 concrete rules plus one abstract base where the AAP says 16 concrete. | A documentation risk, not a behavior risk | Business or domain sign-off (an open item in the [Project Guide](Project%20Guide.md)) |
| 8 | **Build pin** (`Directory.Build.targets`) | It fixes 19 Ecng.* packages and MSTest at set versions. According to its commit message, without it today's `1.0.*` resolution fails to compile `Messages/MessageAdapter.cs`. That claim was not re-tested for this walkthrough. It is existing build configuration from commit `e2d5db53f` and stays as delivered; it departs from AAP §0.3.2 and §0.6.2, a historical difference ([§6.6](#66-build-pin-directorybuildtargets)). Adopting newer Ecng APIs would mean revisiting it as future maintenance. | Low for behavior; a historical scope difference, informational | The build and test runs in [§8](#8-how-to-verify-locally) |
| 9 | **Target frameworks** | The delivered build configures only `net10.0`. Libraries take `StockSharpTargets`, which defaults to `$(NetTfm)` = `net10.0` (`common_target_net.props:4–5`), and the test project sets `TargetFrameworks` to `$(NetTfm)` (`common_target_tests.props:5`). `NetOldVer`/`NetOldTfm` (`common_versions.props:5–6`) only feed the condition at line 9, whose older package versions (lines 10–16) apply when a `net6.0` or `netstandard` target is built, and no project configures a `net6.0` target; apart from the two `netstandard2.0` source generators, every project in `StockSharp_Tests.slnx` targets `net10.0` only. The AAP names `net6.0` as a supported older framework (§0.1.1, §0.6.1). That is a historical difference: no `.props` file is in the diff, and this round changes no target. | None for behavior; a historical difference from the AAP, informational | `common_target_net.props` and `common_target_tests.props`, unchanged in the diff ([§7](#7-behavior-preservation-evidence) check 1) |
| 10 | **Full solution** | `StockSharp.slnx` also needs the external `../Connectors` checkout and was not built. `IConnector` and the existing `Connector` signatures are unchanged, but that alone does not show that the external adapter projects still build against the head: their build compatibility is unverified. | Low | Not covered; build it before release |

## 10. What did not change

- **Public contracts.** `IConnector`, the seven provider interfaces and every pre-existing `public`/`protected` member of `Connector` are unchanged ([§7](#7-behavior-preservation-evidence)).
- **Namespaces.** Every existing type keeps its namespace, and the new types are in `StockSharp.Algo` (tests in `StockSharp.Tests`). No consumer needs a new `using` directive.
- **Project and solution structure.** No `.csproj`, `.props`, `.sln` or `.slnx` file changes, and no project is added or removed. `Directory.Build.targets` is the only build file added ([§6.6](#66-build-pin-directorybuildtargets)).
- **Behavior of the documented engines.** The risk engine, the matching engine, `MarketEmulatorOld`, `StrategyOld*` and `Security.Obsolete` change by comments only.
- **Modern engines.** The modern `Strategy` engine (`Algo.Strategies/Strategy*.cs`) and the modern `MarketEmulator` (`Algo.Testing/Emulation/`) are not in the diff.
- **Existing tests.** No existing test file is modified ([§7](#7-behavior-preservation-evidence) check 6).
- **Declared dependencies.** No project or props file adds, removes or re-versions a package reference. The pin changes only which versions resolve ([§6.6](#66-build-pin-directorybuildtargets) lists declared and effective values).
- **Style reference and plan constraints.** `StockSharp.DotSettings`, the style reference, is not in the diff. The work is a same-repository refactor with no migration and no performance or scalability target beyond behavioral parity (AAP §0.1.1, §0.8.3), and no machine-enforced user rules apply ([§4](#4-architecture-before-and-after)).
- **Out of scope and untouched.** Persistence and serialization code; the external exchange-connector adapters (`../Connectors`); WPF UI, `Samples/` and the desktop apps; the Web front end; the Ecng.* base libraries (consumed as NuGet packages, whose versions are pinned by [§6.6](#66-build-pin-directorybuildtargets)); CI workflows (`.github/`) and the READMEs; and the sibling projects `Algo.Analytics*`, `Algo.Gpu`, `Algo.Export`, `Algo.Import`, `Algo.Indicators`, `Algo.Compilation`, `Diagram.Core`, `Reporting`, `Configuration`, `Messages`, `Localization*`, `Media*`, `Charting.Interfaces` and `Alerts.Interfaces`.
- **No data tier.** The PR introduces no database, SQL, ORM or stored-procedure layer, and the AAP's hard guardrail rejects any proposal to add one here. The in-scope production libraries declare no SQL or database package. `Microsoft.Data.SqlClient` (`$(MsSqlClientVer)` = `6.*`), `Ecng.Data.SqlServer` and `Ecng.Data.Ado` appear only in the unchanged `Tests` project (`Tests/Tests.csproj:9–11`), and `Ecng.Data` only in the unchanged `Algo.Export` project ([§6.6](#66-build-pin-directorybuildtargets)). The build pin lists `Ecng.Data`, `Ecng.Data.Ado` and `Ecng.Data.SqlServer` only to fix the versions of those existing references, because an `Update` item never adds a reference.
- **Other repositories and inputs.** Of the three repositories the AAP names (§0.9.1), only this StockSharp fork changes. Its upstream, `StockSharp/StockSharp` (Apache License 2.0), and the `stocksharp-storedprocedures` sibling, which is where any data-tier work belongs, are outside this PR. The plan lists no file attachments (PDFs, images or Markdown) and no Figma design assets (§0.9, §0.9.2), and no user interface is in scope.

## 11. Known pre-existing issues

No test or warning below is in a file this PR changes; where a test drives code the PR changes, its row says so. The Observed column comes from the recorded runs in [§8](#8-how-to-verify-locally), which identifies each by revision, command and UTC time window: one build, one full run and the isolated re-runs at each revision. Its notes on the earlier gate baseline, a head run also described in §8, are cited as reported and change no classification. **Pre-existing** means the problem also occurred at the base `172b82f01` (built with the same pin). **Unclassified** means it occurred only at the head in these runs, which are too few to call it either pre-existing or a regression. Several failures are intermittent, so another full run can fail a different subset.

| Issue | Description | Observed |
|-------|-------------|----------|
| `ConnectorRoutingTests.EdgeCase_NoSecurityMapping_FallbackToAll` | Timing-sensitive. After subscribing, the test waits a fixed `Task.Delay(500)` and then expects each of its two adapters to have received one subscription (`Tests/ConnectorRoutingTests.cs`). It drives the `Connector` that this PR decomposes. | **Unclassified.** Failed in the head full run (`expected: 1 actual: 0`). Passed in the base full run and in every isolated re-run (head 2/2, base 2/2). The earlier gate baseline also lists it as failed. The Project Guide reports it failing intermittently at both the base and the head. |
| `CompilationTests.PythonAnalyticsScripts` (and `…Parallel`) | Fails with `No module named Indicators` when running the Python analytics script `indicator_script` on hosts where that Python module does not resolve. | **Pre-existing.** The serial test failed in both full runs and in every isolated re-run (head 3/3, base 3/3). The earlier gate baseline also lists it as failed. The parallel variant passed in both full runs but failed in every isolated re-run (head 3/3, base 3/3). Every failure had the same error. |
| `StrategyDecomposedEquivalenceTests.Parity_IsFormed_NativeTransitionAndCanTradeGate` | Feeds the same candles to a moving average on `StrategyOld` and on the modern engine and compares when each becomes formed and allows trading. The `StrategyOld` side, which this PR changes by comments only, runs on a real `Connector`; the modern side uses a mock. | **Pre-existing, intermittent.** Failed in both full runs with the same assertion (`Monolith CanTrade must eventually allow trading`). Passed in every isolated re-run (head 2/2, base 2/2) and in the earlier gate baseline. |
| `StrategyDecomposedEquivalenceTests.Parity_WaitAllTrades_WiresCancelOnStopRuleOnRegistration` | Checks that `StrategyOld`, on a `Connector`, wires an order-scoped cancel-on-stop rule when it registers an order under `WaitAllTrades`. | **Pre-existing, intermittent.** Failed in the base full run (`Monolith must wire an order-scoped cancel-on-stop rule on registration`). Passed in the head full run and in every isolated re-run (head 2/2, base 2/2). |
| `MessageChannelTests.InMemoryChannel_MessageByLocalTimeQueue_OutOfOrderTimes_SortsCorrectly` | Sends 50 messages with shuffled times through an `InMemoryMessageChannel` with a `MessageByLocalTimeQueue` and expects them in time order. Its comment says the times are a second apart to avoid a race between enqueue and dequeue. The channel code is in `Messages/`, which this PR does not change. | **Unclassified.** Failed in the head full run (`Time order violation at index 1`). Passed in the base full run, in every isolated re-run (head 2/2, base 2/2) and in the earlier gate baseline. |
| `AsyncMessageChannelTests.Close_StopsProcessing` | Hangs. It is excluded from full runs with `--filter 'FullyQualifiedName!~AsyncMessageChannelTests.Close_StopsProcessing'`. | **Pre-existing.** Run alone with `--blame-hang-timeout 60s` at the head and at the base, the test run was aborted each time after 60 s of inactivity. |
| 11 `ExportTests` SQL Server cases | Skipped by design: `ExportTests` reads the secret `SQLSERVER_CONNECTION_STRING`, and the test helper ends the test with `Assert.Inconclusive` when it is not set. Providing a database would conflict with the AAP's no-database guardrail. | **Pre-existing.** The same 11 were skipped in both full runs: `Ticks`, `Depths`, `OrderLog`, `Positions`, `News`, `Level1`, `Candles`, `Indicator`, `Board`, `BoardState` and `Security`. |
| 48 compiler warnings | CS0618 (use of `[Obsolete]` members) and CS1574 (unresolved XML `cref`), spread over `Tests/BacktestingTests.cs` (25), `Tests/StrategyDecomposedFullEquivalenceTests.cs` (8), `Tests/StrategyReferenceSurfaceTests.cs` (6), `Tests/UnitTests.cs` (2), `Algo.Strategies/Optimization/BaseOptimizer.cs` (2), and one each in `Algo.Strategies/IStrategy.cs`, `Algo.Strategies/Strategy.cs`, `Algo.Strategies/Strategy_HighLevelMisc.cs`, `Algo/Storages/Csv/CsvEntityList.cs` and `Algo/TraderHelper.cs`. | **Pre-existing.** 48 in the head build. The base build, with the same pin, also has 48, and its set of file, line, warning code and message entries is identical. None is in a file this PR changes. |

`MarketDataGeneratorTests.TradeGenerator_LargeNumberOfTrades_NoMemoryLeak`, which asserts that growth of the process-wide `GC.GetTotalMemory` stays under 10 MB, passed in both full runs and in every isolated re-run (head 2/2, base 2/2), so it is not listed.

## 12. Commit history

All 16 commits from oldest to newest, derived from `git log --reverse --format='%h %ad %s' --date=short 172b82f01..e2d5db53f`. Subjects are given as Git records them, except that subject wording is summarized where needed (commit 15). The history is linear, with no merge commits. The file and line counts come from `git show --shortstat` for each commit.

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
| 15 | `a55783530` | 2026-07-18 | Add Project Guide: Project Status and Human Tasks Remaining | 1 | 431 | 0 |
| 16 | `e2d5db53f` | 2026-11-30 | Pin Ecng.* and MSTest package versions to the release set this tree builds against | 1 | 41 | 0 |

Commit 4 (`7ec75d86a`) records no file changes. The per-commit counts add up to more than the net diff, because later commits revise lines that earlier commits added.
