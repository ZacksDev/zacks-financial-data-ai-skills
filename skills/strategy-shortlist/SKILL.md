---
name: strategy-shortlist
description: Screen the Zacks stock universe down to about five names that meet a strategy's criteria (core, income, growth and income, or a size or sector fill) and compare each with its own industry - two factors (return on capital and earnings yield), gates and scored checks on estimates, surprises and broker ratings, an industry comparison, a review of the evidence against each name, and an optional one-page research brief on a single stock. Use when the user asks for a screened shortlist of stocks for an investment strategy or mandate, for stocks for an income strategy, for quality at a reasonable price, for stocks that stand out against their industry, or how one stock measures against a strategy's criteria.
metadata:
  playbook_id: strategy_shortlist
  title: "Strategy shortlist: stocks that fit your strategy and hold up against their industry"
  use_when: "User asks for a screened shortlist of stocks for an investment strategy or mandate (income, growth and income, small/mid cap, a sector to fill), for quality at a reasonable price, for stocks that stand out against their industry, or how one stock measures against a strategy's criteria (for example 'stocks for my income strategy' or 'how does this stock measure against my strategy'). For a short researched list of stocks use pick_me_a_stock; to browse strategies use stock_ideas"
  tools_used: run_custom_screen, get_custom_screen_criteria, compare_stocks, get_zacks_research, get_real_time_news, show_zacks_screener
  version: "0.5.2"
  updated: "2026-12-18"
---

# Strategy shortlist

Numbers first, opinions last. No single rule picks a stock: a name earns a place when several independent checks agree, and it is always judged against its own industry and against the strategy it is for. The result is a shortlist, a one-stock research brief, or both. It is research for the user to judge, not a recommendation.

The tools explain themselves. This playbook only sets the order, the checks and the reasoning. Every threshold is a starting point: change it to hit the stage size and say which one changed. Screen item ids are given in brackets; use `get_custom_screen_criteria` only for an item or a value not listed here.

## Stage 0: the brief (one question, can be skipped)

Ask once: which strategy, any size range, any sector or group to fill or avoid, tickers already held, and which result the user wants: a shortlist of about five names, a research brief on one stock (the user's ticker or the top of the list), or both. No answer means "Core" and a shortlist; state that assumption at the top of the answer.

| Strategy | What changes |
|---|---|
| Core (default) | The two factors as they are |
| Income | Add dividend yield [25005] >= 3 and 5-year dividend growth [25015] > 0; ROI cut relaxed to >= 5; P/E (F1) cut widened by about a third |
| Growth and income | Core plus sales growth [21005] >= 0 and a dividend |
| Size or sector fill | Market-cap range and one sector [11025] or industry [11030]; valuation cut set for that group, not the market |

Three special cases:

- **One ticker.** Skip Stages 1 to 3. Run one custom screen with the ticker as the starting universe and every check as a column. The screen needs at least one condition, so use a neutral one (last close [14005] >= 0) and no check as a condition. Then Stages 4 to 6.
- **A group that spans several industries** (for example "luxury" or "AI infrastructure"). The sector and industry items take one value each, so define the group as a ticker list and use it as the starting universe. Ask the user for the tickers, or use a thematic list that covers it.
- **A small group (under about 50 names).** Skip the count-only runs. Fetch every row once with all the Stage 2 and Stage 3 items as columns and a neutral condition (last close [14005] >= 0), then apply the cuts on the rows. Keep the usual cuts; if fewer than about a third of the judged names pass, relax the tighter cut once and say so. Do not aim for 15 to 25 names.

## Stage 1: clean universe (count only)

One custom screen, read the total, fetch no rows: common stock [11045 = COM], last close [14005] >= 5, average volume [12015] >= 100,000, market cap [12010] >= 300 ($M). Unless the strategy asks for them, exclude the Finance and Utilities sectors here (banks, insurers, asset managers, REITs and utilities are not comparable on the two factors and would distort the cut in Stage 2). This is the denominator for everything after.

## Stage 2: the two factors (counts only)

- Factor 1, return on capital: Current ROI (TTM) [23010] and ROI (5 Yr Avg) [23015] both at or above the same cut. The 5-year test is the consistency check; without it one-year spikes lead the list.
- Factor 2, earnings yield: P/E (F1) [22010] between 5 and the cut. The floor of 5 removes peak-earnings cyclicals. Earnings yield (1 / P/E) is a calculation.
- Set each cut so that about the top third of the universe passes, by reading match counts and moving the value (two or three count-only runs). Starting points: ROI >= 11, P/E (F1) <= 14.
- Require both. Read the count before fetching anything.
- **Not judged.** A name with no ROI or no P/E on file (common for non-US names) fails these conditions silently. When the starting universe is the user's own list or group, list every name that comes back with an empty ROI or P/E, and every ticker sent that did not come back, as "not judged: return or earnings data not available", never as failures.

## Stage 3: the checks (to 15-25 names)

Two kinds of check, treated differently:

- **Gates** (screen conditions, every name must pass): Zacks Rank [15005] <= 3; the strategy conditions from Stage 0.
- **Scored checks** (columns, not conditions, so they can be counted): F1 estimate change over 4 weeks [18020] >= 0; average EPS surprise over 4 quarters [17015] >= 0; % rating Strong Buy or Buy [16075] >= 65 (around 50 is noncommittal); number of brokers in rating [16010] >= 3. That is four scored checks. Also fetch dividend yield [25005] as a column: it is not scored, it shows whether a name meets a second strategy.

Run the gates, tighten the Stage 2 cuts if more than about 25 remain, then fetch at most 25 rows with the scored checks as columns. On the rows:

- Count the scored checks each name passes (calculated). Drop names passing fewer than half. A name that also meets another strategy's conditions from the same columns (for example Core plus a yield >= 3) goes up the list.
- No more than three names from one industry.
- Flag, do not hide: negative equity (ROE below zero with high ROI), fewer than 5 brokers (conviction % is weak evidence), ADRs (go by the company name as well as the COM/ADR item, which misses some). If the strategy asked for financials or utilities, label them "different yardstick".

## Stage 4: against its own industry (to about 5)

Two reads, in this order:

1. `compare_stocks` section EGR, five names per call: P/E and growth against the industry, plus `is_zer` and, where `is_zer` is Y, the Style Scores. Ignore the S&P 500 column. **This is the one source for the industry multiple.** Research reports and articles quote other industry multiples on other dates and bases; do not mix them in. If one is worth mentioning, give it separately with its own date.
2. `get_zacks_research` only where `is_zer` is Y: return on invested capital against the industry median, and cash-flow conversion against the company's own norm.

Sort each name into one type (a calculated label), using the industry the source reports:

- **Both**: return above the industry median and multiple below the industry
- **Quality tilt**: return well above the industry, multiple not below
- **Value tilt**: multiple well below the industry, return near the median
- **Neither**: drop, and say so

When the return comparison is missing, either because `is_zer` is N or because the report does not state it, type the name on valuation only, show the screen ROI marked "provisional: not compared with the industry", and do not call it "Both" or "Quality tilt". Names without Style Scores get no Style Score flag; for the rest, a VGM Score of D or F is a flag, not a cut.

Then `compare_stocks` (section BR, then ERV) for the direction of broker ratings and revisions over 12 weeks: rising conviction supports; falling conviction, or next-year estimates being cut while this year's rise, is a flag.

If fewer than three names survive, go back once to the stage that cut the most, relax its tightest rule, and say what was relaxed. Do not pad the list.

## Stage 5: disconfirm

From the same report: reasons to sell and risks, with the report date, and whether the Zacks recommendation in the report differs from today's Zacks Rank (a Rank worse than the report's view is a flag). A return on invested capital below the industry median removes the "quality" claim, whatever the screen value says. `get_real_time_news` for anything since the report. For Income, check payout ratio and whether cash-flow conversion is below the company's own norm. Remove a name when the evidence attacks the reason it is on the list.

## Stage 6: research brief (one stock, one page)

For the user's ticker or the name they pick from the shortlist. Same order every time:

1. **Result and why, in two sentences**: meets the strategy's criteria, meets them with reservations, or does not meet them.
2. **Checks**: each gate and scored check, passed or failed, with its value.
3. **Against its industry**: type, return on capital and multiple against the industry, with dates.
4. **What analysts are doing**: conviction now and 12 weeks ago, revisions up and down.
5. **Strategy criteria**: for Income, yield, payout ratio and cash-flow conversion; for a fill, size and sector.
6. **The case against**: the two or three strongest points from Zacks research and news, dated.
7. **What would change the result**.

## Output

1. **Shortlist first**: one table, about five names: ticker, industry, type, scored checks passed (for example 3 of 4), return on capital, forward P/E, conviction %, yield where relevant. As-of date and the strategy used.
2. **The funnel**: counts per stage and the rule that cut most.
3. **Per name, three lines**: why it is here (checks and type), the strongest evidence against, what to watch.
4. **Cut late and not judged**: three to five names cut late with the reason, and any names not judged.
5. **Visuals**, as set out below.
6. **Research brief**, when asked for (Stage 6).
7. **Next step**: a brief on another name, the same screen under another strategy, a sector fill, or the Stage 3 screen opened in the Zacks screener view (`show_zacks_screener`, where the client has it) so the user can adjust the checks.

## Visuals

Only where the client can draw charts; otherwise the tables carry the same content. At most two visuals with a shortlist and one with a research brief. A visual has to show something the table does not.

| Visual | When | What it shows |
|---|---|---|
| Funnel | Every shortlist from the full universe | One bar per stage with its count and the rule that cut most. Skip it for one ticker or a small group |
| Shortlist map | Three or more names | Scatter: forward P/E across, return on capital up, one labelled point per name, marked by type. Leave out names with a provisional return, or show them hollow |
| Checks grid | Shortlist, when the map is not used | Names down, gates and scored checks across, each cell passed or failed |
| Stock against industry | Research brief | Two pairs of bars, stock beside industry: forward P/E (both from the EGR read) and, where the report gives it, return on capital with the report date |
| Conviction trend | Research brief, in place of the bars when it is the story | % rated Strong Buy or Buy now and 4, 8 and 12 weeks ago |

Rules for every visual:

- Title it with the strategy and the as-of date, and add "calculated from Zacks data" where the values are counts, percentages or labels worked out here.
- Never put today's figures and a report's dated figures on one axis without naming both dates.
- Show passed and failed with a mark or a word as well as a colour. Keep one neutral colour for the names and one accent for the type or the stock in focus.
- Label points with tickers. No index series; a market comparison uses the stand-in ETF.
- No chart for a single number, and no chart that repeats a table row for row.

## Guardrails

- Zacks MCP tools only. Ask before going to the web.
- Zacks Rank, Style Scores, estimates, broker counts and screen values are Zacks figures. Cut-offs, check counts, conviction %, earnings yield, the type label and every ranking are labelled "calculated from Zacks data".
- Two clocks: figures quoted from a research report carry the report date; today's metrics are shown separately and never merged.
- One source for the industry multiple (the EGR read), stated with its date.
- Never show index data; any market comparison uses the stand-in ETF.
- Read counts before fetching rows, and never fetch a list longer than the stage needs.
- "Not judged" and "provisional" are stated, never hidden and never treated as a fail or a pass.
- The research brief reports how a stock measures against the stated criteria and why. It never says whether the stock suits the user, gives a position size or tells anyone to buy or sell.
- A shortlist for the user's judgement. Not investment advice.

## Sources and citation

One "Sources:" section, in the format the tools specify: every stock shown with its Zacks page, the custom screen described by its conditions with the zacks.com screener link, and every research report and news item used with its publish date.

## Feedback

Close with one line inviting the user to share feedback on the shortlist in the chat.
