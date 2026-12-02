# High-Performance Event-Driven Trading Simulator

A Python project for building and measuring a deterministic simulated electronic exchange. The exchange is centered on a multi-instrument central limit order book (CLOB): it validates orders, matches buys and sells using price-time priority, records executions, and emits events that can be replayed.

> **Project status:** This repository currently contains the project specification only. The architecture and capabilities below describe the intended system; they are not claims that the matching engine, tests, or benchmarks have already been implemented.

The primary goal is a correct, measurable matching engine with clear component boundaries—not a GUI, production exchange, or trading strategy.

## Goals

- Implement limit and market orders with price-time priority and partial fills.
- Support order lifecycle operations, multiple instruments, and deterministic sequencing.
- Separate order ingestion, exchange processing, matching, market data, and replay.
- Test behavior and invariants before optimizing.
- Compare data structures using repeatable workloads and report honest performance measurements.

## Architecture

```mermaid
flowchart LR
    Sources[Order sources<br/>Clients, historical data, synthetic workloads]
    Gateway[Order gateway<br/>Parsing, validation, IDs]
    Ingestion[Async ingestion<br/>Queue and backpressure]
    Processor[Event processor<br/>Deterministic sequence]
    Engine[Matching engine]
    Books[Per-instrument order books]
    Events[Trades, order updates<br/>and market data]
    Log[Persistent event log]
    Replay[Replay and snapshots]
    Analytics[Analytics and benchmarks]

    Sources --> Gateway --> Ingestion --> Processor
    Processor --> Engine <--> Books
    Engine --> Events
    Processor --> Log
    Events --> Log
    Log --> Replay --> Books
    Events --> Analytics
    Books --> Analytics
```

The matching engine should not depend on how orders arrived or how results are presented. A single deterministic processor owns state-changing event order; asynchronous ingestion can queue work without introducing concurrent mutations to an order book.

| Component | Responsibility |
|---|---|
| Order gateway | Parse and validate requests; assign order IDs and exchange sequence numbers. |
| Event processor | Apply accepted input events in a deterministic order and dispatch them. |
| Matching engine | Enforce matching rules, update order quantities, and create executions. |
| Order book | Maintain bids, asks, price levels, FIFO queues, and order lookup. |
| Event and market-data layer | Publish order updates, trades, book snapshots, and other exchange events. |
| Replay and analytics | Rebuild sessions from recorded events and measure exchange behavior. |

## Matching rules

Each instrument has a bid book and an ask book. The best bid is the highest bid price; the best ask is the lowest ask price. Orders at a given price level are matched in arrival-sequence order.

- A buy limit order may execute at or below its limit price; a sell limit order may execute at or above its limit price.
- An incoming order matches the best eligible resting price first, then the oldest order at that price.
- A match executes the smaller of the incoming and resting remaining quantities. Matching continues until the incoming order is filled or no eligible liquidity remains.
- Any unfilled limit-order quantity rests on its side of the book.
- A market order consumes available opposing liquidity without a price limit. Any unfilled remainder is cancelled when liquidity runs out.
- Prices use integer ticks (for example, cents), not binary floating-point values.
- Every accepted input receives a monotonically increasing sequence number. Sequence—not wall-clock timestamps or thread scheduling—determines time priority.

For example, if asks are `50.00 x 40`, `50.10 x 60`, and `50.20 x 100`, a buy limit for 150 at `50.10` executes 40 at `50.00` and 60 at `50.10`. The remaining 50 cannot trade at `50.20` and rests as a bid at `50.10`.

### Orders and lifecycle

Orders should be represented by typed Python objects, with fields for order ID, trader ID, symbol, side, type, limit price when applicable, original/remaining/executed quantity, sequence number, and status. An order progresses through defined states such as `NEW`, `ACCEPTED`, `PARTIALLY_FILLED`, `FILLED`, `CANCELLED`, or `REJECTED`.

Cancellation is valid only for an active order. A cancellation removes it from its price-level queue, updates an empty level if necessary, and emits an order update. Cancelling an unknown or inactive order is rejected.

Modification policy should be explicit: a price change or increase in remaining quantity loses priority and receives a new sequence number; a decrease in remaining quantity retains priority. These are the simulator's chosen rules and can be changed only as a documented exchange-policy decision.

## Data structures

The initial implementation should favor clarity, then benchmark alternatives against representative workloads.

| Data structure | Intended use |
|---|---|
| Dictionary | Average O(1) order-ID lookup for cancellation and updates. |
| FIFO queue per price | Preserve time priority among orders at the same price. |
| Ordered price levels or heap-based index | Retrieve best prices without repeatedly sorting all levels. |
| Integer counters | Assign deterministic order, event, and trade identifiers. |
| Append-only event log | Preserve the input history needed for deterministic replay. |

Heaps can make best-price access efficient, but arbitrary cancellation and stale entries need careful handling. Sorted maps, heaps, dictionaries, and linked FIFO queues are candidate approaches; complexity should be justified by measurements rather than assumed.

## Event processing and replay

Meaningful exchange actions should be represented as events, including new, cancel, and modify requests; accepted or rejected orders; executions; order-state updates; and market-data updates.

The processor validates each input, assigns its sequence, applies it to the matching engine, and emits resulting events. Reprocessing the same ordered input stream from the same initial state must produce the same trades and final book.

The event log is intended to support serialization, session replay, and replay verification. JSON Lines is a possible initial format. Snapshots may be added later to speed up replay. The project should describe this as event logging and replay unless the log is implemented as the authoritative source from which all state is reconstructed.

Asynchronous ingestion may read historical CSV/JSONL data or accept synthetic client events through an `asyncio.Queue`. It should handle backpressure and feed the single ordered processor. Async ingestion is for decoupling input from processing; it is not, by itself, a claim of faster matching.

## Market data and analytics

The market-data layer is intended to expose:

- Best bid/ask prices and quantities, plus spread.
- Aggregated bid/ask depth by price level.
- Trade records containing trade ID, buyer and seller order IDs, execution price and quantity, sequence number, and timestamp.
- Optional statistics such as total volume, VWAP, average trade size, spread history, and order-book imbalance.

For bid-side quantity \(Q_b\) and ask-side quantity \(Q_a\), one possible imbalance measure is \((Q_b - Q_a) / (Q_b + Q_a)\). Its behavior when both sides have zero quantity must be defined by the implementation.

## Correctness and testing

Correctness comes before performance. The planned test suite should cover:

- Validation of symbols, prices, quantities, sides, and order types.
- Bid/ask ordering, FIFO priority, and removal of empty levels.
- Crossing and non-crossing orders, multi-level execution, partial fills, and insufficient market-order liquidity.
- Cancellation and modification, including time-priority rules and inactive/unknown IDs.
- Multiple instruments, deterministic event sequencing, and replay equivalence.

Useful invariants include:

- `executed quantity + remaining quantity = original quantity`, and neither quantity is negative.
- A filled order is not resting in the book; an active order is not present on both sides.
- Each trade has a valid buyer and seller, positive quantity, and matching quantity accounting.
- Aggregated level quantity equals the sum of its resting orders.
- After matching completes, the book contains no executable crossed market.

Property-based tests with Hypothesis can generate event sequences to exercise edge cases. A simple reference matcher can also be compared with optimized implementations through differential tests.

## Performance engineering

Performance results should be published only after running the benchmark suite. No throughput or latency figures are claimed yet.

Planned workloads include balanced order flow, cancellation-heavy flow, market-order-heavy flow, and deep books. The benchmark should vary resting-order count and instrument count, use deterministic datasets and recorded random seeds, warm up where appropriate, and run multiple trials.

Report orders/events per second, p50/p90/p95/p99 and maximum latency, peak memory, workload composition, and correctness-check results. Use `time.perf_counter_ns()` for timing; use tools such as `cProfile` and `tracemalloc` to investigate CPU and allocation costs. Record the Python version, hardware, workload, and methodology so results can be reproduced.

Optimization experiments may compare price-level indexes, FIFO queue representations, cancellation lookup, and allocation strategies. Compare implementations on the same workloads and retain correctness checks; do not present illustrative calculations or targets as measured results.

## Development roadmap

1. **Core order book:** typed order model, validation, bid/ask levels, price-time matching, limit/market orders, partial fills, focused tests.
2. **Exchange operations:** IDs and sequence numbers, cancellation and modification, trade records, lifecycle management, multiple instruments.
3. **Event processing:** event types, central deterministic processor, event logging, asynchronous ingestion.
4. **Replay and market data:** historical input, session replay, snapshots, trade/book updates, replay equivalence tests.
5. **Performance engineering:** repeatable workloads, throughput and tail-latency measurement, CPU/memory profiling, data-structure comparisons.
6. **Documentation and polish:** runnable examples, architecture documentation, benchmark methodology and measured results, known limitations.

## Getting started

There are no install, test, simulation, or benchmark commands yet because this repository currently contains only this specification. Add those commands here when the corresponding code and project configuration exist; do not treat proposed paths or commands as implemented.

## Scope and limitations

This is an educational exchange simulator, not a production exchange, broker, or trading system. Exchange policies differ, so any behavior not specified here—such as self-trade prevention, auctions, time-in-force variants, or market-order protection—must be documented before it is claimed as supported. The project makes no claims about exchange-grade latency or trading profitability.

## Intended technology

- **Language and models:** Python, `dataclasses`, and type annotations.
- **Ingestion:** `asyncio` where useful; a single ordered processor owns matching state.
- **Testing:** `pytest`, with Hypothesis for property-based tests.
- **Measurement:** `time.perf_counter_ns()`, `cProfile`, and `tracemalloc`; optional visualization with Matplotlib.
- **Quality:** Ruff and mypy or Pyright.

Keep the stack focused. Add infrastructure or frameworks only when they solve a concrete project need.

## Project structure

The eventual repository may grow into modules for exchange core, ingestion, replay, analytics, benchmarks, tests, scripts, and sample data. This is a direction, not a statement of the current file layout; introduce directories as implementation needs them.

## Project principle

**Correctness first. Measurement second. Optimization third.**

Describe the project on a résumé or in benchmark reports using only completed, tested, and measured capabilities. Replace any performance placeholders with reproducible results and their test environment.
