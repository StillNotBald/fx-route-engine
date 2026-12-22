# fx-route-engine

A small, tested TypeScript engine for comparing the all-in cost of converting a large amount of money across different routes.

It is for people who need to decide where to convert, such as a finance or treasury team, and for developers who want a worked example of money arithmetic with its assumptions written down.

This repository is the calculation core of a private demo web app. The app's screens, bank-rate feeds and AI assistant are not included.

**Status:** version 0.1.0, a reference implementation with 16 tests and a type check. It is shared as-is and is not on npm.

**Worth a look:**

- [`src/core/route.ts`](src/core/route.ts) reports a broken route as an error on that route instead of failing the whole comparison.
- [`src/core/consensus.ts`](src/core/consensus.ts) rejects outlying rates, and returns no number when every source is rejected.
- [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) gives each formula with a worked case and lists the limitations.

> **Demo and educational use only. Not financial advice. No affiliation with any bank or provider. Rates may be stale.**
> Nothing here is an offer to convert or transfer money, and the engine never moves money. Bank and provider names, where they appear in your own data, belong to their owners.

## What it does

- **Consensus mid** from several independent free sources: the median of the sources that agree, with outliers (default more than 50 bps from the first-pass median) rejected and shown, not hidden.
- **Wise-style markup model**: a provider's rate goes stale faster than its markup. Store each customer rate as a markup in bps against the mid at capture, then re-apply that markup to a fresher mid. For example, a bank quoting 25.62 when the mid was 25.80 has a markup of about 69.8 bps; if the mid later moves to 25.90, the same markup gives an estimated rate of about 25.72.
- **Route modelling**: a route is a list of legs (transfers and conversions). The engine walks the legs and tracks the balance, so "convert here" and "send first, convert there" are compared on the same footing.
- **SWIFT charge codes OUR / SHA / BEN**: decides which transfer fees are paid on top and which are deducted from the money in flight. Each fee is valued at the rate of the leg where it is paid (an alternative "reference" valuation is available).
- **Transit-risk probability**: money in flight unconverted is exposed to the rate. The engine turns daily volatility into a one-sigma band and the chance that a normal move wipes out a route's advantage.
- **Decimal arithmetic** (decimal.js). Rates cross every boundary as strings, never as floats.

Provider quotes (bank board rates, dealer quotes, comparison-site quotes) are **supplied by you**. This repository ships no scrapers for banks or comparison sites and no cached rate data. You type in, or load from a source you are entitled to use, the rates you were actually quoted.

## Quick start

Requires Node 22.18 or later, which runs the TypeScript directly.

```sh
npm install
npm test
npm run typecheck
npm run example
```

The example compares SGD 1,000,000 to THB three ways, using generic names and made-up rates:

- A. convert in Singapore ("Your SG entity")
- B. telegraphic transfer to "Your Thai entity", then convert there
- C. convert in Thailand from funds already held there

`npm run example` prints:

```text
SGD 1,000,000 to THB, three routes (illustrative inputs)
reference mid 25.80 (illustrative reference), daily vol 18.9 bps (assumed)

A. Convert in Singapore (Your SG entity)
  spent SGD 1000000.00 | net THB 25620000.00 | effective 25.620000
  cost vs mid 69.77 bps | edge vs A 0.00 THB | transit days 0 | 1-sigma band 0
B. TT the SGD to Your Thai entity, then convert
  spent SGD 1000020.00 | net THB 25709742.90 | effective 25.709229
  cost vs mid 35.18 bps | edge vs A 89228.72 THB | transit days 1 | 1-sigma band 48587
  chance a transit move erases the edge: 3.3%
C. Convert in Thailand (SGD already held there)
  spent SGD 1000000.00 | net THB 25700000.00 | effective 25.700000
  cost vs mid 38.76 bps | edge vs A 80000.00 THB | transit days 0 | 1-sigma band 0

Best on net received: B
warning: Transit band uses an assumed 19 bps daily vol — not enough stored history yet.
```

In words: sending first and converting in Thailand (B) nets about THB 89,000 more than converting in Singapore (A), and there is about a 3% chance that a normal one-day rate move while the money is in flight wipes that out.

The same comparison in code:

```ts
import { compareRoutes } from './src/core/route.ts'
import { dailyVol } from './src/core/vol.ts'
import { scenario, referenceMid } from './examples/scenario.ts'

const comparison = compareRoutes(scenario, {
  mid: referenceMid,
  midSource: 'your source',
  resolveRate: (ref) => ref.fixed ? { rate: ref.fixed, sourceId: 'fixed', rateType: 'fixed', sourceTs: null, estimated: false } : null,
  vol: dailyVol([]), // pass daily mids (oldest first) for a measured volatility
})
```

To fetch a live consensus mid from the free sources:

```ts
import { ADAPTERS } from './src/adapters/index.ts'
import { consensusMid } from './src/core/consensus.ts'

const now = new Date().toISOString()
const quotes = (await Promise.all(ADAPTERS.map((a) => a.fetch([['SGD', 'THB']], now, fetch)))).flat()
const mid = consensusMid(quotes.map((q) => ({ sourceId: q.sourceId, rate: q.rate, sourceTs: q.sourceTs })))
```

## Layout

```
src/core/       consensus mid, markup model, route evaluation, volatility and transit band
src/adapters/   Frankfurter, fawazahmed0 currency-api, Bank Negara Malaysia (read-only, no keys)
examples/       the three-route SGD to THB comparison
test/           node --test suites for all of the above
docs/METHODOLOGY.md   formulas, sources, assumptions, limitations
```

## Method in brief

1. Collect mids from independent sources; reject outliers; take the median (the consensus mid).
2. Express each customer rate as `markup_bps = (mid - rate) / mid x 10,000`; re-apply to a fresher mid with `rate = live_mid x (1 - markup_bps / 10,000)`.
3. Walk each route's legs: pay on-top fees, deduct in-flight fees, convert at the leg's rate.
4. Compare routes on `netPerAmount`, the net received scaled to the same amount spent, so routes that spend slightly different totals compare fairly.
5. Report cost versus mid in bps, edge versus the baseline route, and the probability a transit move erases the edge.

Full formulas and worked numbers are in [docs/METHODOLOGY.md](docs/METHODOLOGY.md).

## Data sources

| Source | Used for | Terms |
|---|---|---|
| [Frankfurter](https://frankfurter.dev) (api.frankfurter.dev) | Blended central-bank and official daily rates | Free, no key; the software is MIT. Rates derive from central bank publications such as the ECB. |
| [fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api) via jsDelivr | Daily aggregated mids | CC0, no key, no SLA |
| [Bank Negara Malaysia open API](https://apikijangportal.bnm.gov.my) | MYR-based official rates (non-MYR pairs are crosses via MYR) | Open API, no key. Read BNM's terms of use before relying on it. |

Each source is subject to its own terms; check them before any production or commercial use. See [NOTICE](NOTICE) for attributions.

## What this is not

- Not a product, a service or a maintained project. It is a reference implementation shared as-is, with no support and no SLA.
- Not advice. Board rates are indicative and a large ticket normally gets a negotiated dealer rate. Compliance and tax treatment of any transfer are for you and your bank to confirm.
- Not an execution tool. It never suggests splitting a transfer to stay under reporting or review thresholds.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Security reports: see [SECURITY.md](SECURITY.md).
