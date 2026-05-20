# Polymarket Latency Edge - Feasibility Study

![status](https://img.shields.io/badge/status-closed%20on%20paper-orange)
![scope](https://img.shields.io/badge/scope-research%20note-blue)
![license](https://img.shields.io/badge/license-MIT-green)

**A short feasibility study - companion to
[btc-polymarket-trading-bot](https://github.com/essspada/btc-polymarket-trading-bot).**

The main repository shows a built system. This note shows the discipline behind
it: how the next hypothesis is tested and closed on paper in a day, before weeks
are spent building.

- **Date:** 2026-05-20
- **Status:** complete - negative verdict
- **Method:** desk feasibility study, no live tick capture
- **Decision:** do not build the measurement tool

---

## Question

After the main BTC/Polymarket project was closed as non-tradable due to adverse
selection, one backup hypothesis remained: **latency edge**.

The idea was simple: enter during the first seconds of a 5-minute window, before
Polymarket quotes fully catch up with a fresh Binance BTC move, and trade against
the stale price.

The important question was not whether some latency gap exists at all. The
question was narrower and more practical:

**Can this generate enough profit to justify building and maintaining the
system?**

This note answers that question.

---

## Axis 1 - What the existing data already says

The project contains 3124 clean 5-minute windows from Apr 29 to May 18 with a
market snapshot. The limitation is important: the snapshot is taken once per
window, around second 245 of 300. There is no tick-by-tick data from the first
seconds, so this dataset cannot directly measure the early latency gap.

It does show one useful indirect fact. By second 245:

| Metric                                           | Value                 |
|--------------------------------------------------|-----------------------|
| Polymarket price accuracy (`market_p_up`)        | **80.1%**             |
| model accuracy (`model_p_up`)                    | 79.4%                 |
| median market-model price gap                    | **0.044** (4.4 cents) |
| market aligned with already-realized BTC move    | 87.3%                 |

**Axis 1 conclusion.** By second 245, Polymarket has already caught up with
reality. Its price is slightly more accurate than the model, and the market-model
gap is small. If a latency edge exists, it closes well before the end of the
window. The existing data cannot see the first-seconds gap, but it does show that
the late-window market is already efficient.

## Axis 2 - Polymarket / Polygon Reality

- **Polymarket is a CLOB with off-chain matching.** Orders are matched by a fast
  centralized engine; Polygon is used for settlement. Quote updates are therefore
  constrained by the API/WebSocket layer, not by block production.
- **Polygon block time is about 2s.** That matters for settlement, not for how
  quickly quotes can be cancelled and reposted.
- **The BTC 5-minute markets run 288 windows per day.** They are not primarily
  manual markets. The price is maintained by automated market makers that watch
  the same Binance feed and reprice from the same public signal.
- **The market makers are still there.** If the sequence "Binance moves ->
  Polymarket quote remains stale" created a large, stable edge, those makers
  would be systematically picked off and would stop quoting. Their continued
  presence is market evidence that the exploitable gap is narrow, likely in the
  hundreds-of-milliseconds range rather than seconds.

```mermaid
sequenceDiagram
    participant B as Binance BTC feed
    participant M as Market-making bots
    participant P as Polymarket CLOB
    participant W as 5m window

    Note over W: t=0s: new BTC Up/Down window opens
    B->>M: Fresh BTC move appears on public feed
    Note over B,P: Any stale-quote gap must live here
    M->>P: Quotes are cancelled and reposted via API/WebSocket
    P-->>M: Order book catches up before the window is mature
    Note over W,P: t~245s: observed price is already efficient
```

The exact gap cannot be measured from a desk study. But its practical upper
bound - "not large enough to destroy the existing market makers" - is already
enough for the economic conclusion below.

## Axis 3 - Economics, even if the gap exists

This is the decisive axis. Assume the gap exists and the bot can hit it. What is
the ceiling?

- **Liquidity ceiling.** Median top-3 order book depth on these 5-minute markets
  is only **~$430-480** (p25 about **$200**). To avoid moving the price with the
  entry, realistic position size is about **$50-90** per trade. This is a hard
  structural ceiling, independent of strategy quality.
- **Frequency.** Exploitable BTC moves do not happen every window. A realistic
  count is dozens of meaningful entries per day, not hundreds.
- **Profit per trade.** It depends on the size of the stale-price gap. Axis 2
  suggests that gap is narrow, so the captured difference is small.
- **Rough upper bound.** $50-90 position size x small profit per trade x limited
  frequency gives, in an ideal case, a few hundred dollars per month on a
  $1-5k bankroll. The strategy does not scale to a larger bankroll because the
  market depth is not there.

**This answers the main question.** Even if the latency gap exists, and even if
execution is excellent, the income ceiling is structurally capped by thin
liquidity. The strategy cannot produce enough profit to justify a multi-week or
multi-month build. Better measurement would refine the gap estimate, but it would
not remove the liquidity ceiling.

## Axis 4 - Verdict

| Question                                      | Answer                                           |
|-----------------------------------------------|--------------------------------------------------|
| Does a technical gap exist?                   | Possibly, in the first seconds, but narrow       |
| Can it be measured from this desk study?      | No, tick-by-tick capture would be required       |
| Would measurement change the main answer?     | **No**                                           |
| Can this make meaningful income?              | **No** - liquidity ceiling is ~$430-480/window   |

**Why the measurement tool is not being built.** A measurement tool would answer
"does the early gap exist?" The practical question is "can it make enough money
to justify the work?" That already has a negative answer from Axis 3. The
structural liquidity ceiling makes the measurement result irrelevant to the real
goal.

If the goal were purely psychological closure, a tick-capture tool would be
cheap to build. As a source of income that repays engineering time, Polymarket
BTC 5-minute latency is closed at the desk-study stage.

## What would change the conclusion

At least one of these would need to appear:

1. **Deep-liquidity markets.** A latency opportunity with tens of thousands of
   dollars of available depth would remove the Axis 3 ceiling.
2. **A proven large gap.** Independent tick capture would need to show a gap in
   seconds, not milliseconds, with several cents of exploitable movement.
3. **Non-retail infrastructure.** Direct access, specialized routing, and a
   dedicated latency stack would turn this from a portfolio project into a
   separate capital-intensive trading business.

None of those conditions exists here. The topic is closed.

---

## Bottom Line

Latency arbitrage attacked the right problem: being faster, not smarter, than an
efficient market. But it hits the same wall as the directional strategy from the
main project, just from the other side.

**Polymarket BTC 5-minute markets are too small to support meaningful income.**
The directional edge cannot beat adverse selection, and the latency edge cannot
beat the liquidity ceiling. That is a market-structure result, not an
implementation failure.

Recommendation: do not build. Spend the time only where there is either real
informational or speed advantage, and enough market depth for the result to
matter.

## Related

- [btc-polymarket-trading-bot](https://github.com/essspada/btc-polymarket-trading-bot) - the production-grade BTC/Polymarket research system that led to this companion
  note.

## License

MIT - see [LICENSE](LICENSE).
