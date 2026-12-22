# Volatility Surface Python

[![CI](https://github.com/FlashAlpha-lab/volatility-surface-python/actions/workflows/ci.yml/badge.svg)](https://github.com/FlashAlpha-lab/volatility-surface-python/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/flashalpha)](https://pypi.org/project/flashalpha/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Practical Python examples for implied volatility surface construction, SVI calibration, variance swap pricing, arbitrage detection, volatility skew analysis, realized vs implied volatility, and vol risk premium — all powered by the [FlashAlpha API](https://flashalpha.com).

```bash
pip install flashalpha
```

---

## What Is an Implied Volatility Surface?

The implied volatility surface is a three-dimensional representation of the implied volatility (IV) extracted from options prices across all strikes and expiries for a given underlying asset. Because the Black-Scholes model assumes a single constant volatility, the surface captures the market's departures from that assumption.

The two axes of the surface are:

- **Moneyness (or log-moneyness)**: the relationship between the strike price and the current forward price. At-the-money (ATM) options sit at the center; out-of-the-money puts are to the left and OTM calls to the right.
- **Time to expiry (DTE)**: measured in calendar days or years. Short-dated options form the front of the surface; long-dated options form the back.

The height of the surface at any point is the implied volatility — the value of sigma that makes the Black-Scholes price match the observed market price for that strike and expiry.

**Why does the surface matter?**

- Options are consistently more expensive on the downside than the upside (put skew), reflecting demand for crash protection.
- Implied volatility varies with expiry (the term structure), often rising ahead of known events and falling afterward.
- The shape of the surface contains information about the risk-neutral density — the market's probabilistic view of future prices.
- Arbitrage-free conditions must hold across the surface: butterfly constraints within each expiry and calendar constraints across expiries.

---

## SVI Parameterization

The Stochastic Volatility Inspired (SVI) model, introduced by Jim Gatheral, provides a parsimonious five-parameter fit to the total implied variance smile at a single expiry.

The SVI formula for total variance as a function of log-moneyness k = log(K/F) is:

```
w(k) = a + b * ( rho * (k - m) + sqrt((k - m)^2 + sigma^2) )
```

Where:
- **a** — vertical translation; controls the overall level of total variance (ATM variance when rho=0, m=0)
- **b** — the "wings" parameter; controls how quickly variance rises away from ATM. Higher b means more pronounced wings.
- **rho** — correlation between spot and volatility; negative rho tilts the smile left (put skew). Range: (-1, 1).
- **m** — horizontal translation; shifts the minimum of the smile along the log-moneyness axis.
- **sigma** — curvature at the center; controls how sharp the ATM vertex is. As sigma approaches 0 the smile becomes a V-shape; larger sigma rounds the bottom.

**ATM total variance** is w(0) = a + b * sigma * sqrt(1 - rho^2).

**ATM implied volatility** is sqrt(w(0) / T), where T is time to expiry in years.

A fit is arbitrage-free if:
1. w(k) >= 0 for all k (no negative variance)
2. d^2w/dk^2 >= 0 for all k (butterfly arbitrage condition — the density must be non-negative)
3. w(k, T1) <= w(k, T2) for T1 < T2 (calendar arbitrage condition — total variance must be monotonically increasing in time)

See [theory/svi_parameterization.md](theory/svi_parameterization.md) for the full derivation and parameter interpretation.

---

## Variance Swap Pricing

A variance swap is a forward contract on realized variance. The buyer receives (realized variance - fair variance strike) * notional at expiry, with no upfront premium. They are used by volatility traders to take a pure view on realized vol without delta exposure.

**Fair variance** (the strike that makes the swap worth zero at inception) can be approximated from the implied volatility surface by a weighted integral over the cross-section of OTM option prices:

```
K_var = (2/T) * [ integral of (P(K)/K^2 dK) for K < F  +  integral of (C(K)/K^2 dK) for K > F ]
```

Because the fair variance is a linear combination of squared IVs (by the replication argument), it is always slightly higher than the square of the ATM IV when there is a non-flat smile. This difference is the **convexity adjustment** — a direct measure of the smile's curvature or "wings".

Practical implications:
- Shorting a variance swap is equivalent to selling a log-contract and delta-hedging continuously.
- The VIX index is constructed using exactly this replication, making it a 30-day fair-variance estimate.
- Fair vol (sqrt of fair variance) typically exceeds ATM IV by 0.5-2 vol points depending on the skew.

See [theory/variance_swaps.md](theory/variance_swaps.md) for the full pricing derivation.

---

## Arbitrage Detection: Butterfly and Calendar

**Butterfly arbitrage** within a single expiry occurs when the implied density function is negative for some range of strikes. The condition for absence is that the second derivative of total variance with respect to log-moneyness is non-negative:

```
d^2 w(k) / dk^2 >= 0  for all k
```

A violation means you can construct a portfolio of three options at strikes K1 < K2 < K3 that has a non-positive cost and a non-negative payoff — a free lunch.

**Calendar arbitrage** across expiries occurs when total variance decreases as expiry increases for some strike. The condition is:

```
w(k, T1) <= w(k, T2)  for all k, whenever T1 < T2
```

A violation means that the longer-dated option is cheaper (in total variance terms) than the shorter-dated one for the same moneyness, again creating an arbitrage.

See [theory/volatility_surface_arbitrage.md](theory/volatility_surface_arbitrage.md) for the mathematical details.

---

## Volatility Skew and Term Structure

**Volatility skew** refers to the asymmetry in implied volatility across strikes at a single expiry. In equity markets, put IVs are systematically higher than call IVs (negative skew) because:

1. Investors buy puts as portfolio insurance, driving up put premiums.
2. Market crashes are correlated with volatility spikes — the risk-neutral distribution has a fat left tail.

Key skew metrics:
- **Risk reversal (25d)**: IV of 25-delta put minus IV of 25-delta call. More negative = steeper put skew.
- **Butterfly (25d)**: Average of 25d put and call IV minus ATM IV. Measures smile curvature / wings.
- **Tail convexity**: The rate at which IV rises as you move to extreme OTM puts.

**Term structure** refers to how ATM IV varies across expiries. Common shapes:
- **Contango (normal)**: Short-dated IV < long-dated IV. The market expects low near-term vol.
- **Backwardation (inverted)**: Short-dated IV > long-dated IV. Typically observed during stress events or before major catalysts.
- **Flat**: IV is approximately constant across expiries.

---

## Data provenance: `data_as_of`

Every FlashAlpha API response carries `data_as_of`, reporting when each upstream feed last
delivered to the node that answered, plus `endpoint_version` identifying the deployment
that produced it.

```json
"endpoint_version": "2026.08.25",
"data_as_of": {
  "node": "fa2",
  "equity_feed": "2026-08-25T18:48:58.204Z",
  "equity_options_feed": "2026-08-25T18:48:57.900Z",
  "index_feed": null,
  "index_options_feed": null,
  "futures_feed": null,
  "futures_options_feed": null,
  "flow_feed": "2026-08-25T18:48:55.100Z",
  "oi_feed": "2026-08-24T20:00:00.000Z",
  "macro_feed": "2026-08-25T18:45:00.000Z"
}
```

Spot and options are reported separately because they arrive over different pipes and fail
independently - an index chain can be current while the index level behind it is not, and
one timestamp cannot express that.

Read each feed against its **own cadence**, not against `as_of`. `oi_feed` at the previous
session's close is correct: settled open interest is published once per session, so on a
Monday the newest figure that exists is Friday's. An options feed an hour behind during
the regular session is not correct. A `null` means that node has not seen that feed, not
that it is broken.

The field evidences that a feed delivered recently. It does not assert that every contract
in a chain is equally current: an illiquid strike may not have quoted for hours while its
feed is healthy.

Full reference: <https://flashalpha.com/docs/lab-api-overview#response-envelope>

## Realized vs Implied Volatility and the Vol Risk Premium

**Realized volatility (RV)** is the standard deviation of log returns over a historical lookback window, scaled to annual terms. Common estimators include close-to-close, Parkinson (high-low), Garman-Klass, and Yang-Zhang. See [theory/realized_volatility_estimators.md](theory/realized_volatility_estimators.md) for a comparison.

**Implied volatility (IV)** is forward-looking — it reflects the market's expectation of future realized volatility embedded in option prices, plus any risk premium.

**Volatility risk premium (VRP)** = IV - RV. Historically, implied volatility has exceeded subsequent realized volatility on average — the VRP is usually positive. This means options are systematically overpriced relative to subsequent realized moves, which is the basis of systematic premium-selling strategies (covered calls, short straddles, cash-secured puts).

Key points:
- VRP is not constant — it compresses during stress and expands in quiet markets.
- A high VRP (IV >> RV) suggests options are expensive; premium sellers have an edge.
- A negative VRP (IV < RV) suggests realized vol is outpacing expectations; premium buyers and long vol positions may be favored.
- The appropriate RV window to compare against a given IV depends on the option's DTE.

Learn more: [Realized vs Implied Volatility and the Risk Premium](https://flashalpha.com/articles/realized-vs-implied-volatility-risk-premium)

---

## Live Volatility Surface Endpoints (FlashAlpha API)

The math in this repo is computed from scratch, but you don't have to fit the surface yourself. FlashAlpha exposes a full set of implied volatility surface, SVI calibration, volatility skew, term structure, and dispersion endpoints that return arbitrage-checked, production-grade analytics directly. Browse the full reference at [API Documentation](https://flashalpha.com/docs) and route to the [Alpha tier for quant teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-volatility-surface-python).

**Surface construction and SVI calibration**

- **`GET /v1/surface/svi/{symbol}`** — Live SVI-fitted implied volatility surface returning the raw five SVI parameters (a, b, rho, m, sigma) per expiry, plus ATM total variance and ATM implied volatility. The fastest path to a calibrated, arbitrage-free smile per maturity. (Alpha+)
- **`GET /v1/adv_volatility/{symbol}`** — The full advanced volatility payload: SVI parameters, the total-variance surface grid across log-moneyness and expiry, butterfly and calendar arbitrage detection flags, greeks surfaces (vanna, charm, volga), and variance-swap fair values. One call for the entire arbitrage-free variance surface. (Alpha+)

**Volatility skew, term structure, and tails**

- **`GET /v1/volatility/skew-term/{symbol}`** — Volatility skew term structure with 25-delta and 10-delta wings, risk reversal, butterfly, and tail convexity computed per expiry. Quantifies put skew and smile curvature across the whole term structure. (Growth+)
- **`GET /v1/volatility/spot-vol-correlation/{symbol}`** — 20-day and 60-day spot-vol correlation, measuring the leverage effect that drives the slope of the implied volatility skew. (Growth+)
- **`GET /v1/expected-move/{symbol}`** — Straddle-implied expected move per expiry, the ATM-straddle-derived one-standard-deviation range priced into the surface for each maturity. (Basic+)

**Cross-asset dispersion**

- **`GET /v1/dispersion`** — Implied vs realized correlation across an index basket: compares index implied volatility to the volatility of its constituents to surface dispersion and correlation-trading opportunities. (Alpha+)

**Surface-driven strategy signals**

- **`GET /v1/strategies/surface-anomaly/{symbol}`** — SVI-residual rich/cheap wing detection, flagging strikes that trade away from the fitted arbitrage-free surface. (Alpha+)
- **`GET /v1/strategies/skew/{symbol}`** — Volatility skew signal derived from risk reversal and butterfly richness versus history. (Growth+)
- **`GET /v1/strategies/term-structure/{symbol}`** — Term structure signal flagging contango/backwardation extremes and calendar opportunities. (Growth+)
- **`GET /v1/strategies/tail-pricing/{symbol}`** — Tail pricing signal measuring how richly the surface prices extreme OTM put tail convexity. (Growth+)

Each strategy endpoint returns a uniform decision envelope (direction, conviction, and supporting metrics) so SVI-residual, skew, term-structure, and tail-pricing signals compose cleanly into a single volatility-arbitrage workflow.

---

## Quick Start

```python
pip install flashalpha
```

```python
import os
from flashalpha import FlashAlpha, TierRestrictedError

fa = FlashAlpha(os.environ.get("FLASHALPHA_API_KEY", "YOUR_API_KEY"))

# Implied volatility surface and SVI parameters (Alpha+ plan)
try:
    adv = fa.adv_volatility("SPY")
    for row in adv["svi_parameters"][:3]:
        print(f"{row['expiry']:12s}  a={row['a']:.4f}  b={row['b']:.4f}  "
              f"rho={row['rho']:.3f}  m={row['m']:.4f}  sigma={row['sigma']:.4f}")
except TierRestrictedError as e:
    print(f"adv_volatility requires {e.required_plan} plan (you have {e.current_plan})")

# Realized vs implied vol and VRP (Growth+ plan)
vol = fa.volatility("SPY")
rv = vol["realized_vol"]
print(f"ATM IV:    {vol['atm_iv']:.1f}%")
print(f"RV 20d:    {rv['rv_20d']:.1f}%")
print(f"VRP 20d:   {vol['iv_rv_spreads']['spread_20d']:.1f} vol points")
print(f"Assessment: {vol['iv_rv_spreads']['assessment']}")
```

---

## Futures (CME)

FlashAlpha serves the full options-analytics stack for **CME futures** across six complexes - equity index (`ES=F`, `NQ=F`, `RTY=F`, `YM=F`, `MES=F`, `MNQ=F`), metals (`GC=F` gold, `SI=F` silver), energy (`CL=F` crude oil, `NG=F` natural gas), the Treasury curve (`ZT=F`, `ZF=F`, `ZN=F`, `TN=F`, `ZB=F`, `UB=F`), grains (`ZC=F` corn, `ZS=F` soybeans, `ZW=F` wheat) and crypto (`BTC=F` bitcoin). Options-on-futures are priced with **Black-76** (forward-priced) and each root carries its own CME contract multiplier, so notionals and dollar gamma are in real dollars. Note the quote conventions: Treasuries are quoted in points of par and grains in cents, so their multipliers are the contract size divided by 100. Everything that works for an equity works for futures: gamma exposure (GEX), DEX, VEX, CHEX, key levels, max pain, the IV surface, exposure summary, narrative, and live flow.

```python
gex = fa.gex("ES=F")                                        # Gamma exposure for the E-mini S&P 500 future
print(f"Net GEX: ${gex['net_gex']:,.0f}")
```

Use the `=F` suffix - bare `ES`/`NQ` are equities, not futures. In raw REST paths URL-encode the `=` as `%3D` (e.g. `GET /v1/exposure/gex/GC%3DF`); SDK methods take the plain string `"GC=F"`. Futures symbols require the Growth plan or higher. Historical replay for futures is coming; live analytics are available now.

---

## Examples

| File | Description | API Method | Plan |
|------|-------------|------------|------|
| [implied_volatility_surface.py](examples/implied_volatility_surface.py) | Display total variance surface grid | `adv_volatility` | Alpha+ |
| [svi_calibration_example.py](examples/svi_calibration_example.py) | Raw SVI parameters per expiry | `adv_volatility` | Alpha+ |
| [variance_swap_pricing.py](examples/variance_swap_pricing.py) | Variance swap fair values and convexity | `adv_volatility` | Alpha+ |
| [volatility_skew_analysis.py](examples/volatility_skew_analysis.py) | Skew: risk reversal, smile ratio, tail convexity | `volatility` | Growth+ |
| [realized_vs_implied_volatility.py](examples/realized_vs_implied_volatility.py) | RV vs IV across all windows, VRP | `volatility` | Growth+ |
| [volatility_term_structure.py](examples/volatility_term_structure.py) | Term structure slope, contango/backwardation | `volatility` | Growth+ |
| [arbitrage_detection_butterfly_calendar.py](examples/arbitrage_detection_butterfly_calendar.py) | Butterfly and calendar arb flags | `adv_volatility` | Alpha+ |
| [greeks_surface_vanna_charm.py](examples/greeks_surface_vanna_charm.py) | Vanna, charm, volga, speed across surface | `adv_volatility` | Alpha+ |
| [iv_rank_scanner.py](examples/iv_rank_scanner.py) | Scan multiple symbols by IV percentile | `volatility` | Growth+ |
| [vol_risk_premium_analysis.py](examples/vol_risk_premium_analysis.py) | Deep-dive VRP across all RV windows | `volatility` | Growth+ |
| [forward_implied_volatility.py](examples/forward_implied_volatility.py) | Forward prices, basis, cost of carry | `adv_volatility` | Alpha+ |

---

## API Plans

| Plan | Requests/Day | Key Features |
|------|-------------|--------------|
| Free | 5 | Stock quotes, single-expiry GEX (equities), BSM greeks, IV solver, vol surface |
| Basic | 250 | + DEX/VEX/CHEX, max pain, ETF/index symbols (SPX, VIX, RUT) |
| Growth | 10,000 | + Volatility analytics, exposure summary, 0DTE, Kelly sizing, Historical API for the last 12 months |
| Alpha | Unlimited | + Advanced volatility: SVI, variance surface, arbitrage detection, greeks surfaces, variance swaps, full historical archive since 2017 |

Get your API key at [flashalpha.com](https://flashalpha.com).

---

## Theory

- [SVI Parameterization](theory/svi_parameterization.md) — formula, parameters, arbitrage-free conditions
- [Variance Swaps](theory/variance_swaps.md) — fair value, replication, convexity adjustment
- [Surface Arbitrage](theory/volatility_surface_arbitrage.md) — butterfly and calendar conditions
- [Realized Volatility Estimators](theory/realized_volatility_estimators.md) — close-to-close, Parkinson, Garman-Klass, Yang-Zhang

---

## Related Articles

- [Advanced Volatility API: SVI, Variance Surface, Arbitrage Detection](https://flashalpha.com/articles/advanced-volatility-api-svi-variance-surface-arbitrage-detection)
- [Realized vs Implied Volatility and the Risk Premium](https://flashalpha.com/articles/realized-vs-implied-volatility-risk-premium)
- [Volatility Term Structure: Contango, Backwardation, and Events](https://flashalpha.com/articles/volatility-term-structure-contango-backwardation-events)
- [sell-window: should you sell options today?](https://flashalpha.com/articles/complete-guide-trading-sell-window-spy-qqq-iwm?utm_source=github&utm_medium=readme&utm_campaign=repo-volatility-surface-python&utm_content=sell-window) A sell or skip answer per expiry for SPY, QQQ and IWM, with the strikes, quotes and exit rule on a sell. [Every backtested trade](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-volatility-surface-python&utm_content=sell-window).

---

## Links

- [FlashAlpha](https://flashalpha.com) — API keys, docs, pricing
- [FlashAlpha Python SDK](https://github.com/FlashAlpha-lab/flashalpha-python)
- [API Documentation](https://flashalpha.com/docs)

## Related Repositories

- [FlashAlpha Python SDK](https://github.com/FlashAlpha-lab/flashalpha-python) — `pip install flashalpha`
- [GEX Explained](https://github.com/FlashAlpha-lab/gex-explained) — gamma exposure theory and code
- [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha) - call wall, put wall, gamma flip and max pain on a live candlestick chart
- [0DTE Options Analytics](https://github.com/FlashAlpha-lab/0dte-options-analytics) — 0DTE pin risk, expected move, dealer hedging
- [Examples](https://github.com/FlashAlpha-lab/flashalpha-examples) — more tutorials
- [Awesome Options Analytics](https://github.com/FlashAlpha-lab/awesome-options-analytics) — curated resource list

## License

MIT

## Beyond the basics

This repo computes the math from scratch and against the live API. Production
workloads (full-universe coverage, the full point-in-time archive, aggregate vanna/charm)
run on the **Alpha tier**: [flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-volatility-surface-python)
