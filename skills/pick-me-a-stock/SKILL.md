---
name: pick-me-a-stock
description: Research 5 to 10 stock picks from Zacks data through an iterative funnel - a wide start from screens, the Wide Moat list, estimate momentum, under-the-radar quality, insider buying, dividend raises and Zacks editorial, then cuts on hard data, analyst revisions and broker actions, a moat test in the numbers and in Zacks research, and an attempt to kill each pick - with the counts at every stage, a moat verdict, the case for and against, and near misses. Use when the user asks to pick a stock or a few stocks, for high-conviction or best picks, for stocks with a moat or a competitive advantage, for what the market is missing or under-the-radar stocks, or wants a researched answer rather than a list of strategies.
metadata:
  playbook_id: pick_me_a_stock
  title: "Pick me a stock: an iterative research funnel to 5-10 picks with a moat assessment"
  use_when: "User asks to pick a stock or a few stocks, for high-conviction or best picks, for stocks with a moat or a competitive advantage, for what the market is missing or under-the-radar stocks, or wants a researched answer rather than a list of strategies"
  tools_used: list_zacks_predefined_screens, run_zacks_screen, run_custom_screen, get_custom_screen_criteria, compare_stocks, get_insider_buying, get_dividend_announcements, get_industry_commentary, get_zacks_research, get_zacks_commentary, get_wall_st_rating, get_real_time_news, get_zacks_trending_tickers, get_income_statement, get_cash_flow, get_balance_sheet
  version: "0.1.0"
  updated: "2026-12-12"
---

# Pick me a stock

A research process, not a data pull. Start with a wide funnel, cut it in stages, and at every stage say how many names went in, how many came out and why. Finish with 5 to 10 stocks, each with a moat assessment, the case for, the case against, and what would change the view.

Use this for "pick me a stock", "what should I be looking at", "find me a few high-conviction names", "stocks with a moat", "what is everyone missing". If the user wants to browse strategies rather than get a researched answer, use the `stock_ideas` playbook instead.

The tools explain themselves. This playbook only sets the order, the cuts and the reasoning. Thresholds below are starting points: adjust them to hit the target size of each stage and say which one you changed.

## Stage 0: the brief (optional, never a blocker)

Ask once, in one card or one short message, and make clear it can be skipped:

- Focus: a sector, industry or theme, or anywhere
- Style: quality compounders, growth, value, income, or under the radar
- Size: large, mid, small, or any
- Anything to exclude, or tickers already owned

If the user answers, their answers drive every cut that follows (a theme becomes the starting universe, income adds dividend conditions, owned tickers are removed). If the user says "just pick", gives no answer, or already said enough, go straight to Stage 1 with no focus, any size, and the default mix of lanes. Do not ask again later; state the assumptions at the top of the answer.

## Stage 1: the wide funnel (hundreds of names, counted not listed)

First establish the investable universe with one custom screen: last close >= 5, average volume >= 100,000, market cap >= 300 ($M), Zacks Rank <= 3. Read the total only. This is the top of the funnel.

Then open several lanes into the pool. Each lane is a different reason a stock might be worth picking. Read the match count of each before fetching rows.

| Lane | What it catches | How |
|---|---|---|
| A. Quality by the numbers | Durable profitability | Custom screen on the universe gate plus ROE >= 15, ROI 5-year average >= 12, operating margin >= 15, net margin >= 10, debt/equity <= 1, 5-year sales growth >= 5 |
| B. Wide Moat list | Zacks' own curated moat list | The Wide Moat thematic list as the starting universe plus the universe gate conditions |
| C. Estimate momentum | Analysts raising numbers | Universe gate plus Zacks Rank <= 2, Zacks Rank Change Indicator > 0, F1 estimate change over 4 weeks >= 2 |
| D. Under the radar | Quality the market has not priced | Lane A's return and margin conditions plus brokers in rating between 2 and 8, 12-week price change <= 5, F1 estimate change over 4 weeks >= 0 |
| E. Events | Insiders and boards acting | Market-wide insider buying for the last 7 days (read every page, group by company, keep cluster buys and officer buys); dividend announcements for the last 30 days (keep raises: declared amount above the previous amount, a calculation) |
| F. Zacks editorial | Names Zacks analysts single out | Industry commentary for the two or three best-represented industries in lanes A-D; take the stocks named in outlook and featured "best stocks" pieces |

Rules for the lanes:

- With a user focus, apply it to every lane: a theme as the starting universe, an industry or sector as a condition, a size range as market-cap conditions. Add the matching Zacks predefined screens as extra lanes when one fits the brief (for example Management Excellence, Underfollowed Gems, Top Zacks Rank Dividend-Payers, Price Target Upside & Top Zacks Rank).
- Lane E and F names are not accepted on the event or the article alone. Pass them through the universe gate by running the gate screen with those tickers as the starting universe. Whatever fails the gate is dropped and counted.
- If the insider or dividend tool is not available, skip that source, say so in one line, and continue.
- Style changes the mix: "under the radar" leads with D and E; "income" adds dividend yield and 5-year dividend growth to A and leads with dividend raises; "growth" leads with C; "quality" leads with A and B.

## Stage 2: first cut on hard data and estimates (to about 20-25)

Fetch the lane results with the columns that let you cut without another call: ROE, ROI 5-year average, operating margin, debt/equity, F1 estimate change 4 weeks, average EPS surprise last 4 quarters, % broker rating change 4 weeks, number of brokers, % upside to average target, 12-week price change, PEG, Value Score. If a lane has more than about 40 matches, tighten a condition or sort by the measure that defines the lane rather than paging (A: ROI 5-year average, descending; B: Zacks Rank; C: F1 estimate change over 4 weeks, descending; D: Zacks Rank).

Merge the lanes, then rank:

1. Names in two or more lanes go to the top. Overlap between independent lanes is the strongest early signal (quality plus insider buying; moat list plus rising estimates).
2. Drop names where estimates are falling (F1 change over 4 weeks below zero) unless the name is in lane D or E, where a lagging estimate can be the point.
3. Drop names with a negative average surprise over the last four quarters.
4. Keep industry variety: no more than three names from one industry unless the user asked for that industry.

Record the count in and out and the two or three rules that did most of the cutting.

## Stage 3: second cut on analysts and the Street (to about 12-15)

On the Stage 2 list, with `compare_stocks`, five tickers per call:

- Estimate revisions (section ERV) and broker rating counts over time (section BR). Look for direction and breadth: how many analysts moved, not only how far the consensus moved.
- Read the profile fields that come with the same call: Style Scores, industry rank, forward P/E, PEG, insider and institutional ownership.

Cut on:

- Revisions down outnumbering revisions up over the last 30-60 days.
- Broker ratings deteriorating over the last 12 weeks.
- Valuation that the growth does not support (high PEG with a weak Value Score) unless the moat evidence in Stage 4 is expected to justify it; flag these "needs a strong moat to stay".

Note disagreement rather than cutting on it: a strong Zacks Rank with a cautious Street, or the reverse, is a reason to look closer in Stage 5.

## Stage 4: the moat test (to about 8-12)

A moat is evidence that a company can keep earning high returns because competitors cannot easily take them away. Look for it in two places and require both kinds before calling it strong.

**Evidence in the numbers** (statements and metrics, five annual periods):

| Signal | What to check | Why it suggests a moat |
|---|---|---|
| Sustained high returns | ROE and ROI high now and on the 5-year average | Competition would have eroded them |
| Pricing power | Gross margin stable or rising across five years while revenue grows (calculated from the income statement) | Costs are passed on without losing customers |
| Margin lead | Operating and net margin clearly above the industry peers (`compare_stocks` section PEERS, then the peers' margins) | Structural cost or price advantage |
| Cash conversion | Operating cash flow less capex, compared with net income (calculated) | Earnings are real and the business is not capital hungry |
| Scale | Revenue and market cap rank among the industry peers (calculated) | Dominant position in the industry |
| Resilience | Low debt, steady margins through the weakest of the five years | The advantage held when conditions were poor |

**Evidence in what Zacks writes** (`get_zacks_research` overview, reasons to buy and reasons to sell; `get_zacks_commentary`; `get_industry_commentary`):

- Market leadership or share in a product, an industry or a geography
- A critical or hard-to-replace position in a supply chain (sole or dominant supplier, long qualification cycles)
- Switching costs, long contracts, recurring revenue, backlog
- Network effects or installed base
- Brand, patents, licences, regulatory approvals
- Cost advantage from scale or proprietary process

Product, geographic and supply-chain dominance is not in the structured data. It can only come from Zacks research and commentary, so quote it briefly with the piece and its date. If no Zacks text supports it, do not claim it.

**Moat verdict** (a calculated assessment, never presented as a Zacks rating):

- **Strong**: three or more number signals and two or more written signals that agree
- **Emerging**: number signals present, written evidence thin or recent
- **Narrative only**: Zacks describes an advantage the numbers do not yet show
- **None found**: cut, unless the name survives on another clear thesis (deep value, event), in which case label it "no moat: here for X"

Keep Strong and Emerging names, plus at most two "no moat" names when their other case is exceptional. Do the statement work only on names still alive at this stage.

## Stage 5: try to kill each pick (to 5-10)

For each survivor, look for the reason not to own it:

- Zacks research: reasons to sell and risks. Say the report date and whether the Zacks Rank has changed since.
- `get_wall_st_rating` for the last 90 days: downgrades, target cuts, how wide the spread of targets is, and whether the bulls or the bears moved most recently.
- `get_insider_buying` over 90 days for the finalists: cluster or officer buying supports the case; no rows means no qualifying purchases, never selling.
- Dividend: a raise supports the case; a cut, or an unchanged payout after years of raises, is a flag.
- `get_real_time_news`: anything recent that breaks the thesis (guidance cut, lost customer, regulatory action, deal).
- Crowding check for under-the-radar picks: if the name is on the trending list, it is no longer under the radar; say so.

Remove a name when the bear case attacks the moat itself (the advantage is eroding, the key customer or licence is at risk) or when Zacks, the Street and estimates all turned negative recently. A name with ordinary risks stays, with the risks written down.

## The loop

The funnel is iterative. After Stage 5:

- Fewer than 5 left: go back to the stage that cut the most, relax its tightest rule once, and re-run from there. Say what was relaxed.
- More than 10 left: rank by moat verdict, then by number of independent supports (lanes, estimates, Street, insiders, Zacks view), and keep the top 10. List the rest as near misses.
- A stage that cuts almost nothing is not doing work: tighten it or say that the signals agree.
- If a finding in Stage 4 or 5 suggests a better lane (for example an industry where several survivors share the same advantage), run one more pass on that industry and let its best name compete for a place.

Stop after two loops. Report honestly if only three or four names deserve a place; do not pad the list.

## Output

1. **The answer first**: the 5-10 picks in one table: ticker, company, industry, market cap, Zacks Rank, moat verdict, the thesis in a few words, and a tag (Core quality, Under the radar, Momentum, Income, Event-driven). State the assumptions used if the brief was skipped, and the as-of date.
2. **The funnel**: a visual or a one-line trail of counts per stage with the main rule that cut at each stage. Counts are calculated from Zacks screens.
3. **One card per pick**, short:
   - **Why it is here**: the lanes it came through and the numbers that carried it
   - **The moat**: the verdict and the evidence, numbers and Zacks text, each dated
   - **What analysts are doing**: estimate revisions, broker rating shifts, target range
   - **Zacks' view**: reasons to buy and reasons to sell from the research report, with its date; current Zacks Rank shown separately as today's figure
   - **Insiders and dividend**: only if there is something to report
   - **What would break it**: the one or two things to watch
4. **Under the radar**: call out which picks the market appears to be missing and what specifically is being missed (thin coverage, flat price against rising estimates, Zacks ahead of the Street, insiders buying into weakness).
5. **Near misses**: three to five names cut late, each with the reason, so the user can disagree.
6. **Charts** where the client can draw them: the funnel, and one scatter of the picks (for example return on investment against PEG, labelled with tickers).
7. **Next step**: offer a deep dive on one pick, the same process in another sector or size range, or a re-run with a different brief.

## Guardrails

- Use only Zacks MCP tools as the data source. Do not fill gaps from memory. Ask the user before going to the web for anything.
- These are research candidates with a reasoned case, not personal investment advice. Write "pick", "candidate" and "case for", never "guaranteed", "will go up" or an instruction to buy or sell.
- Zacks Rank, Style Scores, estimates, broker figures and screen results are Zacks figures. Every count, score, margin trend, free-cash-flow figure, peer ranking, dividend change and the moat verdict is labelled "calculated from Zacks data".
- Two clocks: metrics and the Zacks Rank are today's; research and commentary are views as of their publish date. Show both dates and never merge them.
- Present Zacks analyst text and broker ratings as opinion, attributed and dated.
- Never show index data. Any market comparison uses the stand-in ETF (S&P 500 is SPY).
- Trending and popular lists are used only for the crowding check, never as a source of picks.
- Insider data covers purchases only. Never infer selling.
- Keep the deep work on the short list: statements, research reports, broker detail and commentary are for names that reached Stage 4 or later.
- This is not investment advice.

## Sources and citation

One "Sources:" section, in the format the tools specify: every stock shown with its Zacks page, every screen and thematic list used by name with its zacks.com link, every article and research report used with its publish date, and the SEC Form 4 link for every insider row used.

## Feedback

Close with one line inviting the user to share feedback on these picks in the chat.
