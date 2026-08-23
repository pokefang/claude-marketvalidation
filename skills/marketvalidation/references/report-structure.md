# Report structure and research prompts

## Section spec

The HTML follows this order. Each h2 has a kicker (section number and name) and a
headline that states the conclusion. Each body holds the detail. Each section except
the appendices ends with a Takeaway callout (2 to 3 sentences: the decision-relevant
point and what it implies for the next section).

| # | id | Kicker | Headline pattern | Must contain |
|---|---|---|---|---|
| 01 | summary | Executive summary | "<category>: <what it is> with <the uncomfortable qualifier>, not <the flattering reading>" | 3 KPI cards; bullets Thesis, Market, Competition and moat, Plan, Economics, What could kill it; verdict |
| 02 | product | Product | The defensible line in one sentence | What it is; JTBD; buyer vs user; pricing; geography and segment; stage incl. what is not built |
| 03 | sizing | Market | "A $X category, a $Y serviceable slice, and a $Z year-3 base case" | Top-down; bottom-up with formula; reconciliation; SAM filter table and formula; SAM cross-check; SOM comparables, channel math, scenario table; what would have to be true; red flags note |
| 03b | diagram | Market model | "The model, live: ..." | Rings, toggles, sliders, reset, detail panel |
| 04 | competitive | Competition | "<incumbent> owns the narrative, nobody owns <gap>, and the lane is <width>" | Table 10+ rows incl. status quo, built-in, open source; undifferentiated paragraph; 2x2 rationale and map |
| 05 | brand | Positioning and brand | The buying reason in one line | Positioning statement; beachhead defended; tone; promise; 3 pillars with anchors; do-not-claim |
| 06 | gtm | Go-to-market strategy | "<engine> fills the funnel, <channel> lands <unit>, <channel> waits" | Pricing reco; channel table with CAC/payback and evidence; 3 experiments with metrics; sequencing |
| 07 | opportunities | Growth levers | "N growth levers ...; one of them changes the ceiling" | Ranked list with evidence, size signal, what it takes; last item is the ceiling-changer |
| 08 | opsfin | Business model and operations | "Break-even at N units, X% margins ..., <staffing> until <size>" | Cost table by tier; variable cost; break-even formula; staffing table; scenario table; calculator; formulas restated |
| 09 | risks | Risks and kill criteria | "<the two risks that erase the thesis>; everything else is <constraint>" | Matrix with click detail; kill intro stating cash vs time framing; 5 to 6 numeric criteria |
| 10 | plan | Roadmap | "<2 to 3 things>: the next 90 days" | 7 to 9 rows with owner and done-when; last row is a decision against kill criteria |
| A | assumptions | Appendix A | "Every input, its range, and how much it moves the answer" | Table mirroring assumptions.md |
| B | sources | Appendix B | "N sources, all accessed <date>" | Numbered list rendered from SOURCES |

## Executive summary bullet guide

- Thesis: what is changing in the world, what the product is, who pays, the strongest
  traction signal in the category (cited). Two to three sentences.
- Market: bottom-up TAM formula, top-down cross-check, SAM multipliers, SOM three
  numbers with the comparable cited.
- Competition and moat: who owns the narrative, where the open lane is, how thin the
  moat is and what widens it. Name the competitors.
- Plan: beachhead, acquisition engine, pricing, what is deliberately sequenced later.
- Economics: cost structure, break-even, margin at scale, when the first hire is needed,
  the founder's stated target in units and cost.
- What could kill it: 2 to 4 named risks and the unproven assumptions.

## Takeaway guide

A takeaway is not a summary. It answers "so what should I do or believe differently?"
Good: "Windows is the single decision that turns a niche into a market; it is
deliberately sequenced after the wedge is proven." Bad: "The market is interesting and
there are several opportunities."

## Research agent prompts

Spawn all four in one message as general-purpose subagents. Each must load WebSearch
and WebFetch via ToolSearch first, carry today's date, and return compact markdown
with every fact followed by (source: URL, accessed DATE). No em or en dashes. Replace
the braces with the brief.

### Agent 1: market size and demand signals

You are a market research analyst. Today is {DATE}. Topic: market size for {CATEGORY}
({ONE_LINE_PRODUCT}). Find and report, with URL and access date for every fact:
1. At least 3 independent analyst or public figures for the category (global and
   {PRIMARY_GEO}), with year, value, CAGR, scope; name the publisher; label broad vs
   narrow relative to the product's job.
2. Any category-specific or vertical-specific figures, and disclosed revenue of the
   incumbents ({INCUMBENTS}).
3. Traction of the leading startups in the category ({LEADING_STARTUPS}): funding,
   valuation, ARR (label estimates), users, growth claims, review scores.
4. Demand signals: surveys, regulation, bans, budget trends, platform shifts that
   favour or hurt {DIFFERENTIATOR}.
5. Counts for {BUYER_UNIT}: primary statistics by geography and segment.
6. Benchmarks for {BUSINESS_MODEL} (trial conversion, churn, free-to-paid, CAC,
   payback), with sources.
Flag disagreements between sources. Be terse but complete.

### Agent 2: competitors

You are a competitive analyst. Today is {DATE}. Build a dossier for {PRODUCT}
({ONE_LINE_PRODUCT}, priced {PRICING}, differentiator {DIFFERENTIATOR}). For EACH of:
{COMPETITOR_LIST}, plus any notable entrants from the last 18 months, plus the
platform's built-in equivalent ({BUILT_IN}), open-source equivalents, and substitutes
({SUBSTITUTES}), fetch pricing and privacy or security pages where possible and report:
pricing tiers, platforms, architecture relevant to the differentiator, team or
enterprise features and whether gated behind sales, compliance certifications,
funding and traction, review scores, named public complaints or incidents, product
moves in the last 12 months. End with cross-cutting patterns: who has the
differentiator, who sells to the same buyer self-serve, the price median, the most
repeated complaints. Every fact with (source: URL, accessed {DATE}).

### Agent 3: channels and comparables

You are a GTM analyst. Today is {DATE}. Report, with URL and access date for every fact:
1. How {INCUMBENTS_AND_LEADERS} actually grew: launch story, channels, referral
   mechanics, pricing changes, enterprise timing, published growth numbers.
2. How 5+ peer products in {ADJACENT_CATEGORIES} grew, with ARR milestones and dates.
3. Year-3 ARR for 6+ comparables priced {PRICE_BAND} with similar funding level.
4. Channels that work for {BUYER_SEGMENT}: communities, marketplaces, partner or
   reseller programs, professional bodies, regulatory or ethics guidance that shapes
   buying; any CAC or conversion evidence.
5. Benchmarks: CAC payback, referral lift, Product Hunt and Hacker News launch
   traffic, marketplace listing sizes, paid channel CAC.

### Agent 4: buyer counts for the bottom-up model

You are a quantitative analyst. Today is {DATE}. Product: {ONE_LINE_PRODUCT}, priced
per {BUYER_UNIT}. Find, each with a primary source URL and access date:
1. Counts of {BUYER_UNIT} in {PRIMARY_GEO} and in {SECONDARY_GEOS}, by segment
   ({SEGMENTS}) where possible, from census, labour bureau, industry association, or
   platform disclosures.
2. Platform or device share relevant to {PLATFORM_CONSTRAINT}.
3. Counts of firms and employees in target verticals ({VERTICALS}) by size band.
4. Adoption signals for the category: share of the universe using any such tool
   today, penetration in the heaviest-use segment.
5. Current list prices of {TOP_3_COMPETITORS} to compute a competitive median.
Note where numbers are estimates.

## Files to write as research lands

- research/market-size.md: buckets 1 to 6 of agent 1 plus agent 4 counts.
- research/competitors.md: agent 2 dossier.
- research/channels.md: agent 3.
- research/sources.md: numbered, same numbering as the SOURCES array in index.html.
- assumptions.md: the assumption register (A1..An) plus the ops and finance inputs
  (F1..Fn), each with value, range, basis, and SOM at low and high where relevant.
