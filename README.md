# /marketvalidation

A Claude Code skill that audits a product idea, prototype, or shipped project against real market data and produces an investor-grade, interactive Market Validation report. It is built to inform, not to flatter: real sizing, real competitors, real gaps, real economics, and a verdict that says the uncomfortable part out loud.

![Market model section of a generated report, with sample data](docs/report-market-model.png)

## What you get

Running `/marketvalidation` in a project (or with a typed brief, for a bare idea) produces `<project>/marketvalidation/`:

```
marketvalidation/
  index.html          # self-contained interactive report (no CDN, no build)
  assumptions.md      # every input, its range, what bounds it, how much it moves the answer
  research/
    market-size.md
    competitors.md
    channels.md
    sources.md        # numbered, with URLs and access dates; [n] anchors in the report
```

The report reads like a pitch to a skeptical investor. Every heading states a conclusion, every section ends with a takeaway, and every number is either sourced or shows its formula.

| # | Section | Contents |
|---|---|---|
| 01 | Executive summary | TAM / SAM / SOM cards, six bullets (thesis, market, competition and moat, plan, economics, what could kill it), one verdict sentence |
| 02 | Product | What it is, job to be done, buyer vs user, pricing, geography, stage, what is not built |
| 03 | Market | Top-down and bottom-up TAM reconciled, SAM filter table with multipliers, SOM base / bear / bull with comparables and channel math, "what would have to be true", red flags |
| 03b | Market model | Live TAM / SAM / SOM rings, top-down vs bottom-up toggle, scenario toggle, sliders for the most sensitive assumptions, reset |
| 04 | Competition | 10+ competitors including the status quo, the platform's built-in feature and open source; exploitable weaknesses; threat levels; "where the project is currently undifferentiated"; 2x2 positioning map |
| 05 | Positioning and brand | Positioning statement, beachhead defended against runners-up, tone, promise, three message pillars tied to researched pains, what to not claim |
| 06 | Go-to-market | Pricing and packaging, channels ranked with CAC and payback logic, three experiments with success metrics, sequencing |
| 07 | Growth levers | Ranked, evidenced, with the one decision that changes the ceiling |
| 08 | Business model and operations | Cost structure by scale tier, break-even, staffing and operator hours, scaling scenarios from hobby to bull case, live calculator |
| 09 | Risks and kill criteria | Likelihood x impact matrix with early-warning signals and mitigations; numeric kill criteria framed around the real constraint (cash or founder time) |
| 10 | Roadmap | 90-day plan with owners and "done when", ending in a written decision against the kill criteria |
| A, B | Appendices | Assumptions register; numbered sources |

## How it works

1. **Understands the thing.** Reads the repo, README, docs, landing and pricing copy, git history, memory, and any brief you paste. Works for an idea with no code as well as a shipped product. Writes a working brief and tests the founder's own claims instead of adopting them.
2. **Researches in parallel.** Four subagents with web search: market size and demand signals, competitors (pricing pages, privacy pages, reviews, incidents, funding), channels and year-3 comparables, and primary-source buyer counts for the bottom-up model. Everything lands in `research/` with URLs and access dates.
3. **Sizes the market both ways** and reconciles; applies explicit SAM filters; grounds SOM in funding-matched comparables and channel math; exposes the most sensitive inputs as sliders.
4. **Models the business as it will actually be run**: cost tiers, break-even, staffing by size, scenarios, and whether cash or time is the binding constraint. A small market can be an excellent business and the report says so when it is.
5. **Writes the report and verifies it** in a browser: no console errors, sliders and calculator recompute, tables stack on small screens, nav links scroll.

### Anti-sycophancy contract

The skill instructions include explicit rules: headlines state the uncomfortable conclusion; never price above the competitive median; never accept an analyst TAM without a bottom-up check; always include "do nothing", the built-in platform feature and free open source as competitors; write the kill criteria; say plainly where the product is undifferentiated; distinguish "no evidence found" from "evidence says no"; the verdict must contain something the founder might not want to hear.

## Install

**From this repo as a marketplace** (works today):

```
/plugin marketplace add pokefang/claude-marketvalidation
/plugin install marketvalidation@pokefang
```

**From the Claude community marketplace** (once listed):

```
/plugin install marketvalidation@claude-community
```

**Manual** (no plugin system): copy `skills/marketvalidation/` into `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project).

## Use

In a project directory:

```
/marketvalidation
```

For an idea with no repo, paste a short brief after the command (what it is, who pays, rough price, geography, what exists). The skill will ask one clarifying question at most if the purpose is unclear, otherwise it states its interpretation in the report and proceeds.

Expect 10 to 20 minutes of research and writing. Open `marketvalidation/index.html` in a browser when it finishes; no server needed.

## Customising

- `skills/marketvalidation/SKILL.md`: the procedure, phases, and quality bar.
- `skills/marketvalidation/references/methodology.md`: sizing and finance rules, red flags, verdict language.
- `skills/marketvalidation/references/report-structure.md`: section spec and the four research-agent prompt templates.
- `skills/marketvalidation/assets/report-template.html`: the report scaffold. Neutral palette; swap the `:root` tokens for a brand. The JS model (`MODEL`, `FIN`) is deliberately simple so the formulas can be mirrored in prose.

## Discovery

Besides the official `/plugin` Discover tab and the [community marketplace catalog](https://github.com/anthropics/claude-plugins-community), community indexes such as [claudemarketplaces.com](https://claudemarketplaces.com/skills) and [skillsmp.com](https://skillsmp.com/skills) crawl public repos that contain a `SKILL.md`.

## License

MIT. See [LICENSE](LICENSE).
