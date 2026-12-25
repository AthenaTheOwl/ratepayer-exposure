# ratepayer-exposure

In the calculator, enter a covered ZIP and choose a delivery year. Move **Your assumed share** to test how much of the household capacity-charge increase to attribute to data centers. In Richmond for 2028, changing the share from 10% to 20% moves the annual estimate from $31.34 to $62.68. Each result links back to its price and household inputs. Moving the slider changes only your assumption.

Type a Richmond ZIP into the calculator and ask it about 2029, the latest delivery
year PJM has auctioned. It says $32.70 a year: the data-center share of a $326.98
rise in that household's capacity charge, on a bill that today runs about $1,957.
Chicago gets $27.06 of $225.50. PJM reported that price, $337.83/MW-day, on
[December 22, 2026](https://www.pjm.com/-/media/DotCom/markets-ops/rpm/rpm-auction-info/2029-2030/2029-2030-bra-results-report.pdf#page=11). It equals
the cap this calculator had assumed, so the 2029 estimate did not move. Early in October 2026 the Richmond figure for 2030
was $2,248, more than the whole bill, because the formula multiplied a capacity
price by kilowatt-hours ([DEC-002](decisions/DEC-002-capacity-obligation.md)).
After that fix it was $11.24, still too low: the price inputs were $15-$110/MW-day
placeholders, and three auctions had already cleared about $300 above the 2024/25
price. It is now $32.70. The 2030 price is still an assumption
([DEC-003](decisions/DEC-003-cleared-bra-prices.md)). Every digit of the current
number carries a source URL or a tagged assumption.

The calculator shows the full household capacity-charge increase next to the
share attributed to data centers. Each input links to its source. The selected
delivery year shows whether its capacity price cleared at auction or comes
from a scenario assumption.

## What it does

Data centers don't pay the capacity bill alone. The cost of keeping enough
generation on standby for them gets spread across a PJM zone's cost-allocation
pool, and a slice of that slice lands on residential customers who never asked for
the load. This calculator estimates that slice for one household. Enter a ZIP and a
year between 2026 and 2030; it returns the projected annual bill delta attributable
to data-center load growth, with every assumption behind it cited. The arithmetic is
the zone's capacity-price change, times one household's capacity obligation (its
peak load contribution, in MW), times the share attributed to data-center load.

The capacity-price change is the zone's PJM Base Residual Auction clearing price
for the delivery year that starts in June of the chosen year, less the 2024/25
price of $28.92/MW-day:

| year | delivery year | price ($/MW-day) | basis | Richmond | Chicago |
|---|---|---|---|---|---|
| 2026 | 2026/27 | $329.17 | cleared | $31.78 | $26.30 |
| 2027 | 2027/28 | $333.44 | cleared | $32.23 | $26.68 |
| 2028 | 2028/29 | $325.00 | cleared | $31.34 | $25.94 |
| 2029 | 2029/30 | $337.83 | cleared | $32.70 | $27.06 |
| 2030 | 2030/31 | $337.83 | assumption: cap carried forward | $32.70 | $27.06 |

Household inputs use EIA's October 21, 2026 Electric Power Annual. For Virginia, 47,173 million residential kWh and $7,209 million in residential revenue across 3,684,498 customers give about 12,803 kWh and $1,957 per customer. Illinois averages 8,598 kWh and $1,519. These are statewide proxies. The half-load-factor calculation and data-center allocation shares are still assumptions. [Residential sales](https://www.eia.gov/electricity/annual/table.php?t=epa_02_08.html) · [Revenue](https://www.eia.gov/electricity/annual/table.php?t=epa_02_09.html) · [Customers](https://www.eia.gov/electricity/annual/table.php?t=epa_02_11.html)

All four cleared auctions hit the price cap in every zone, so DOM and ComEd carry
the same price. The PJM reports behind each row are linked from the methodology
page and DEC-003.

The whole computation runs client-side. No ZIP code is sent anywhere or logged, because
the model and its data are inlined in `src/lib/bill_delta.ts`, so the page does the
arithmetic in front of you with no fetch.

The discipline is that no number renders without a source. The methodology page
lists every assumption, its source URL or its basis as an assumption, and the sanity
bounds: the delta may not exceed 2x the baseline bill, and the data-center slice may
not exceed the household's whole capacity-charge change. The vitest suite checks
them in TypeScript. `eval/sanity_bounds.py` runs the shipped model and checks them
again in Python without a copy of the formula, so a formula error large enough to
exceed the household's whole capacity charge (about 10x at current shares) trips
the ceiling; the pinned vitest reference values catch smaller ones.

## Coverage

v0.2 covers two PJM LDA zones, each keyed by one ZIP-3 prefix:

| zone | utility | ZIP prefix | example ZIP |
|---|---|---|---|
| `DOM` | Dominion Energy Virginia | `232xx` | `23219` (Richmond, VA) |
| `COMED` | Commonwealth Edison | `606xx` | `60601` (Chicago, IL) |

Every other ZIP returns the literal sentinel "outside v0.2 coverage". It would
rather say nothing than guess. Widening each zone's ZIP footprint lands in spec
0004; more PJM zones in spec 0005. ISOs beyond PJM and commercial / industrial bills
are out of scope (see `AGENTS.md`).

## How to run

```bash
npm install
npm run dev          # local dev server
npm run build        # static build to dist/
npm test             # vitest reference, unit, input and integrity checks
npm run check:bounds # python sanity bounds on the shipped model
npm run check:stale-data  # warn on any last_verified older than 90 days
```

The build emits a static site to `dist/` (`index`, `calculator`,
`methodology`). `npm run check:bounds` requires Python 3 (stdlib only,
no pip install) and `npm install`, since it runs the model through `tsx`.

## live demo

This is a static Astro site; Vercel auto-detects the framework and
serves `dist/` with no extra config.

Deploy steps:

1. go to https://vercel.com/new
2. import the GitHub repo `AthenaTheOwl/ratepayer-exposure`
3. keep the auto-detected Astro preset (build `npm run build`, output
   `dist/`) and click **Deploy**

<!-- live-url: https://__________.vercel.app -->

## How it connects

This sits at the household end of the same buildout the other repos measure
upstream:

- [interconnect-alpha](https://github.com/AthenaTheOwl/interconnect-alpha): the
  capacity-price curves upstream of the per-MW-day deltas this calculator
  multiplies through. The deltas themselves are read from PJM's auction reports
  (DEC-003), not imported from that repo.
- [grid-silicon](https://github.com/AthenaTheOwl/grid-silicon): the site data
  underneath the load growth that drives those curves.

The chain ends here: a number on one person's power bill. Nothing is downstream of
the bill.

## Layout

```
ratepayer-exposure/
  src/
    pages/
      index.astro
      calculator.astro
      methodology.astro
    lib/
      bill_delta.ts        # pure model + inlined cited data (DOM, COMED)
      bill_delta.test.ts   # vitest reference, unit + integrity cases
  eval/
    sanity_bounds.py       # bounds on the shipped model, no formula copy
    model_rows.ts          # prints the model's inputs and outputs for it
  scripts/
    check_stale_data.mjs   # warn on stale last_verified fields
  decisions/
    DEC-001-assumption-charter.md
    DEC-002-capacity-obligation.md
    DEC-003-cleared-bra-prices.md
  specs/
  docs/
  astro.config.mjs
  AGENTS.md
  LICENSE
  README.md
```

The model data (cleared capacity prices and deltas, household capacity obligations,
data-center shares, EIA usage and bills) is
inlined in `src/lib/bill_delta.ts` rather than loaded from JSON, so the
client bundle has no runtime fetches and the vitest suite pins the same
constants the user sees.

## Method update

[October method update: A capacity price is upstream of a household bill](docs/tariff-incidence-review.md).

## License

MIT. See LICENSE.

## Caveat

This is the kind of artifact a utility lobbying shop will go looking for cracks in.
The two PJM zones have to hold, or the work is discredited the moment it's
inconvenient. So every output number cites a source, every assumption is named and
tagged, and every bound is checked by a script that runs the shipped model without
sharing its formula; the ratio, ceiling and PLC bounds are also pinned in vitest.
