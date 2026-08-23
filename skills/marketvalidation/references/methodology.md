# Market validation methodology

Use these definitions exactly and state them in the report. The point of the method is
that a reader can recompute every number from the inputs shown.

## Definitions

- **TAM (Total Addressable Market)**: annual revenue if every plausible buyer of this
  category of solution bought at the project's realistic price. Not "the whole
  industry". The buyer universe must share the job to be done.
- **SAM (Serviceable Addressable Market)**: the part of TAM the project can serve today
  or within roughly 18 months given product scope, geography, language, platform,
  compliance posture and channel reach.
- **SOM (Serviceable Obtainable Market)**: the part of SAM the project can win in
  roughly 3 years given team, capital, channel access and competitive intensity.
  Annual revenue, base / bear / bull.

## TAM: compute both ways

### Top-down
1. Find 2+ analyst or public figures for the category. Record each with publisher,
   year, value, CAGR, scope (geography, what is included). Label each broad or narrow.
2. Normalize to the same year and currency.
3. If the analyst category is broader than the project's job (it usually is), apply a
   stated share multiplier with reasoning. Show the arithmetic.
4. Record disagreement between sources and explain it (scope, hardware included,
   services included) rather than averaging it away.

### Bottom-up (the one to trust)
TAM = (buyer units) x (adoption ceiling) x (annual price per unit)

- Buyer units: the unit the pricing model charges on (seats, companies, transactions,
  households, devices, developers). Counts from census and labour bureaus, industry
  associations, platform install bases, developer surveys, app store category sizes.
  Prefer a developed-market universe where the price is plausible over a global
  headcount that will not pay.
- Adoption ceiling: the share of the universe that would ever buy this category at
  all. State the evidence that bounds it (penetration in the heaviest-use segment,
  current regular use, analogous categories). This is usually the softest number in
  the model; make it a slider.
- Price: the project's current price, or the median of the competitive set. Never the
  most expensive competitor. If the project has tiers, use the lower paid tier for TAM.

### Reconcile
If top-down and bottom-up differ by more than 2x, explain the gap (scope mismatch,
analyst inflation, pricing assumption, category expansion) and pick a headline with
the reason stated. State the floor (what people already pay incumbents) and the
implication if the headline is wrong.

## SAM: apply filters explicitly

One row per filter: filter, multiplier, rationale, source. Typical filters: geography
reachable in 18 months, language, platform (Mac only, Shopify only, iOS only), company
size band, compliance gates (SOC 2, HIPAA, FedRAMP, GDPR residency), minimum technical
sophistication, channel reach (can the project actually get in front of them),
segment where the differentiator decides the purchase.

SAM = TAM x product of multipliers. Show the product. Then cross-check SAM by a second
route (sum of named segments x penetration x price) and say whether they agree.

## SOM: three scenarios, grounded in comparables

SOM = SAM x obtainable share (year 3)

Defend the share with:
- What 2 to 3 comparable companies at a similar stage, price point and funding level
  captured by year 3 (ARR at year 3, with source; third-party estimates labelled).
  Match funding level: a bootstrapped project is not comparable to a company with
  $50M and celebrity distribution.
- Channel math: reachable leads per year x conversion x ACV, sanity-checked against the
  share figure. If channel math gives a lower number than the share figure, channel
  math wins.
- Team and capital constraints.

Scenarios:
- Bear: one named key assumption fails.
- Base: plan works as written with normal slippage.
- Bull: a named tailwind hits or a named channel outperforms.

State the paying units implied by base SOM and the trials or leads needed at benchmark
conversion; that number is what the GTM section has to deliver.

## Sensitivity

Identify the 3 to 5 inputs whose plausible range moves SOM the most. These become the
sliders. For each: low, report value, high, what evidence bounds it, and SOM at low
and high.

## Business model and operations

A market number without an operating model is half an answer. Model the business as it
will actually be run:

- Fixed costs by scale tier (4 tiers is usually enough), each line with its basis.
  Include: infrastructure, payment processing (as a share of revenue), tooling and AI
  agents, platform or marketplace fees, hosting and email, support tooling,
  insurance, legal and accounting, compliance (certifications, pen tests), people.
- Variable cost per unit and why (inference, storage, bandwidth, payment fee, support
  time). Say what does and does not scale with usage.
- Break-even in units = fixed / (price x (1 - payment fee share)).
- Staffing by size: ticket rate per unit, automation share, minutes per ticket, fixed
  maintenance hours; when the first hire is forced and what it costs against MRR at
  that size.
- Scenario table from hobby to bull SOM: units, MRR, ARR, fees, fixed, net, margin,
  replacement units per month at planning churn, operator hours.
- Conclude: is cash or time the binding constraint? That determines how kill criteria
  are framed.

## Red flags to call out bluntly

- TAM above 10B derived only from analyst reports with no bottom-up support.
- SOM above 5% of SAM in year 3 without a named comparable that did it.
- Pricing assumed higher than every competitor.
- Buyer and user differ and the report has no note on who signs.
- Market grows only because the analyst category definition is expanding.
- Competitor list omits the status quo, the platform's built-in feature, or free open
  source.
- The differentiator is one feature or a posture that an incumbent could ship in a
  quarter; say so and say what would widen it.
- The founder's claims (price, conversion, retention, share) exceed category
  benchmarks; say so, use the benchmark, and note the gap.
- A compliance-sensitive buyer is targeted without the certifications they ask for.

## Kill criteria framing

- If fixed cost is near zero and one person can operate the business: cash survival is
  not the trigger; founder hours are. Write time-allocation criteria (stop investing in
  X, move to maintenance mode at Y) and name maintenance mode as a legitimate end state.
- If there is payroll or a burn rate: write runway criteria (MRR by month N, growth
  rate floor, months of runway at which to stop).
- Always include the external triggers (platform ships the feature, incumbent closes
  the gap, regulation reverses) and what the pivot would be.

## Verdict language

End the executive summary with one sentence from this family, chosen honestly:
- "Venture-scale market; the constraint is execution, not demand."
- "Real but niche; a strong lifestyle or bootstrapped business, not a fund returner."
- "Wedge only; viable if it expands into <adjacent market> within 24 months."
- "Not worth pursuing as scoped; the buyer universe is too small or too cheap."
- "Crowded and undifferentiated; only worth pursuing with <specific change>."

Add the one qualifier that matters (cost structure, timing, platform dependency). The
sentence must contain something the founder might not want to hear.
