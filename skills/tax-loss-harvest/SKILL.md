---
name: tax-loss-harvest
description: Help an advisor or investor with tax-loss harvesting using Zacks data - shortlist losing positions from a portfolio or start from a single stock, find Zacks-ranked replacement candidates in the same industry to hold during the wash-sale window, back each one with dated Zacks research and set aside any that recent research argues against, and judge whether the sold stock is worth buying back. Use when the user asks about tax-loss harvesting, year-end loss selling, what to hold during a wash-sale window, a replacement for a stock being sold at a loss, or whether to buy a sold stock back.
metadata:
  playbook_id: tax_loss_harvest
  title: "Tax-loss harvest helper: harvest list, grounded replacements and buy-back check"
  use_when: User asks about tax-loss harvesting, year-end loss selling, what to hold during a wash-sale window, a replacement for a stock being sold at a loss, or whether to buy a sold stock back
  tools_used: compare_stocks, run_custom_screen, get_custom_screen_criteria, get_zacks_research, get_zacks_commentary, get_industry_commentary, get_etf_holdings, get_zacks_metrics
  version: "0.2.1"
  updated: "2026-12-12"
---

# Tax-loss harvest helper

Selling a loser is the easy part. This workflow answers the two harder questions with Zacks data: where does the money go during the wash-sale window, and would you want the sold stock back when the window closes. Every alternative offered is backed by dated Zacks research, and an alternative that recent Zacks research argues against is not offered. The output is material for the advisor's or investor's decision. It is not tax advice and not a trade instruction.

## Say this up front, once

- Zacks has no cost basis, purchase dates, tax lots or account types. A tax loss exists only against the holder's own basis. Year-to-date price change is a price-decline proxy, never "the loss".
- Zacks has no price-correlation data. "Similar exposure" is judged from the Zacks industry, market cap, beta and price changes, and is described that way.
- Whether two securities are "substantially identical", and how the wash-sale rule applies across a household's accounts, is a question for the tax professional. List it as an open check; do not rule on it.

## Inputs

Two entry points. Take whichever the user gives.

1. A single stock ("I'm harvesting XYZ"): go straight to step 2 and follow its single-stock path.
2. A portfolio (typed, pasted, uploaded, or read from a connected brokerage): tickers are required. Cost basis, purchase date and account type are welcome when offered. The file supplies tickers, quantities and basis only; every market figure comes from the Zacks tools.

Ask at most one question if it is missing and matters: "Do you have cost basis for these positions, or should I shortlist by price decline?"

## Steps

Screen items. `run_custom_screen` takes item ids, not names. Use these ids as they are; no lookup is needed for them:

| Item | Id |
| --- | --- |
| % Price Change (YTD) | 14045 |
| % Change F2 Est. (4 weeks) | 18025 |
| Zacks Rank | 15005 |
| Beta | 14025 |
| Market Cap (mil) | 12010 |
| VGM Score | 15045 |
| Industry | 11030 |

Industry (11030) is a list item: its value must match the screener's own industry name. Call `get_custom_screen_criteria` once with `universe` "stock" and `search` "11030", and use the value that matches the position's Zacks industry. That is the only use of the lookup tool here.

### 1. Build the harvest list (portfolio entry only)

- Basis supplied: unrealized loss per position = (last close - cost basis) x quantity. This is a calculation; label it so. Rank positions by loss.
- No basis: run one `run_custom_screen` over the user's tickers with % Price Change (YTD) (14045) <= -10 (use the user's threshold if given), sorted by YTD ascending, returning Zacks Rank and industry. Title the list "Price-decline shortlist - confirm against your lots". For ETFs in the portfolio, read the fund's own YTD change from `get_zacks_metrics`.
- Mutual funds and positions Zacks does not cover are listed as "not covered" and left out of the rest.
- Work the top 5 by loss (or by decline) in full, including the research grounding in step 5. Give the next 5 a data-only card (steps 2-4). List the remainder in the table and offer to continue.

### 2. Triage each harvest position

`compare_stocks` takes two to five tickers, never one.

- Portfolio entry: one `compare_stocks` call with `section = "ETR"` for the harvest positions (two to five tickers per call). If one position is left over, do not call it alone: take its triage fields from its step 4 call.
- Single-stock entry: do not call `compare_stocks` on the one stock, and never add a filler ticker. Read the stock with `get_zacks_metrics` (Zacks Rank, industry, industry peers), go to step 3 for candidates, and take the triage fields below from the step 4 call, which holds the sold name and its candidates. Decide the bucket then.

From the profile take Zacks Rank with previous value and change date, YTD and 52-week price change, industry position and next earnings date. From ETR take the current-year and next-year consensus now versus 90 days ago and compute the 90-day change in each (calculation).

Sort each position into one bucket and say which fields decided it:

| Bucket | Typical pattern | What the user needs |
| --- | --- | --- |
| Harvest and replace | Rank 4-5, estimates falling | A replacement they may keep past the window |
| Harvest and bridge | Rank 1-2, estimates stable or rising | A 31-day stand-in, then a rebuy check |
| Mixed | Rank 3, or Rank and estimates disagree | Both options shown, no lean |

Never flag on price decline alone. A deep loss with a Rank 1 and rising estimates is still a valid harvest; it lands in "bridge".

### 3. Find replacement candidates

For each position, from Zacks-ranked sources only:

- Peers: `compare_stocks` with `section = "PEERS"` when two or more harvest positions are being worked (two to five tickers per call); keep Rank 1 and 2 names. For a single stock, use the industry peers that `get_zacks_metrics` returned in step 2 and rely on the industry screen below for their Ranks.
- Industry screen: one `run_custom_screen` with Industry (11030) equal to the position's Zacks industry and Zacks Rank (15005) <= 2, returning % Price Change (YTD) (14045), % Change F2 Est. (4 weeks) (18025), Beta (14025), Market Cap (12010) and VGM Score (15045) as columns. Add a market-cap floor near the sold name's size class when the list is long.
- Exposure stand-in ETF: the sector or industry ETF from the `get_market_indices_benchmarks` playbook, offered as the "keep the exposure, defer the stock pick" option. Check with `get_etf_holdings` whether the sold stock is a top holding and state its weight. Skip this option when no stand-in is listed for the sector or industry.

Then drop the sold company's other share classes and any security of the same issuer, mark candidates the user already holds, and keep 2-4 stock candidates plus the ETF option. If the industry has no Rank 1-2 name, say "no Zacks-ranked replacement in this industry", show the ETF option, and move to the sector only if the user agrees.

### 4. Compare sold name against candidates

One `compare_stocks` call per harvest position with `section = "ETR"`: the sold name first, then up to four candidates. Present two groups of fields:

- Similar exposure: Zacks industry, market cap, beta, YTD and 12-week price change.
- Better setup: Zacks Rank (and previous Rank with date), next-year consensus now versus 90 days ago with the calculated % change, style scores, industry position.

Order the candidates. When the size gap is large (a large cap swapped for a mid cap), say so in plain words: same industry exposure, not the same risk.

### 5. Ground each alternative in Zacks research, and filter

Do this before naming a leading candidate. The data in step 4 says what the numbers show; this step checks that Zacks' written view agrees, and that the view is recent enough to count.

**Fetch.** `get_zacks_research` for the sold name and for the first-ordered candidate. From each take `recommendation_text`, `publish_date`, `buy_summary`, `sell_summary`, reasons to buy, reasons to sell and risks.

**Date test.** Research counts only when it is close in date to the data it is supporting:

| Research age on the run date | Status | What to do |
| --- | --- | --- |
| 30 days or less, and published on or after the stock's last Zacks Rank change | Current | Use it to support or reject |
| 31-90 days, or published before the last Rank change | Dated | Show it as background with its date. Call `get_zacks_commentary` (`lookback: "1"`, `rec_count: 2`) and use a piece from the last 30 days if there is one |
| Older than 90 days, or no report | None | Say "no recent Zacks research"; the candidate is shown as "supported by data only" |

Always state the publish date next to anything taken from a report or article, and never present a figure from the text as current.

**Contradiction test.** A candidate is **set aside, not offered** when current Zacks research argues against it:

- its `recommendation_text` is Underperform, or
- the report gives a sell case and no buy case (`sell_summary` filled, `buy_summary` not filled), or
- a commentary piece from the last 30 days takes a negative view of the stock (for example cut guidance, a failed trial, a lost customer).

A summary field counts as "not filled" when it is missing, empty or holds "N/A": live reports return the text "N/A" where there is no case. The same reading applies to `sell_summary`.

When the first candidate is set aside, run the same check on the next one. Check at most two candidates per position, which makes three research reports with the sold name; if both candidates are set aside, report "no candidate that Zacks research supports" and show the ETF option. List every set-aside name in one line with the reason and the date, so the user sees what was excluded and why.

A Neutral recommendation does not set a candidate aside: offer it, say Zacks' research is Neutral, and show both sides.

Apply the same logic to the sold name. If the bucket is "Harvest and replace" but current research is Outperform, or the bucket is "Harvest and bridge" but current research is Underperform, move the position to "Mixed" and say the data and the research disagree.

If the report's key facts and its narrative state different recommendations, use `recommendation_text` from the key facts and note the difference.

**Write the support.** In your own words, short and dated:

- Sold name: two or three points from Zacks' reasons to sell (or risks), as the case for letting it go.
- Leading candidate: two or three points from Zacks' reasons to buy, as the case for holding it.
- Leading candidate: at least one point from Zacks' risks. Every alternative carries its counter-argument.
- Optionally one line from `get_industry_commentary` when both names sit in an industry Zacks has written about in the last 90 days.

Now name the leading candidate and the field or argument that decides it.

### 6. Window calendar

The wash-sale window is generally 30 days before and after the sale. For the planned sale date (ask, or assume today and say so), compute the first day after the window (calculation) and flag:

- The sold name's and the leading candidate's next earnings date when it falls inside the window.
- Whether the user bought the sold name in the 30 days before the sale, including dividend reinvestment. This is a question to the user, listed under open checks.

### 7. Buy-back check

For each position, from the data in step 4 and the research in step 5, close with one of:

- "Rebuy candidate after the window" - the sold name's Rank, estimates and current research still support it.
- "Replacement looks like the keeper" - the replacement leads on Rank and estimates and current research supports it over the sold name.
- "Open - re-run after the window" - data and research disagree, or the research is not current.

Tell the user to re-run the check when the window closes, because Rank, estimates and research will have moved.

## Output

1. Summary - positions reviewed, how many in each bucket, how many have a replacement that Zacks research supports.
2. Harvest list - ticker, loss (calculated from the user's basis) or YTD price change (proxy), Zacks Rank, 90-day estimate change (calculated), bucket.
3. Replacement card per position:
   - the side-by-side table from step 4;
   - "Why let it go" - Zacks' dated reasons on the sold name;
   - "Why this replacement" - Zacks' dated reasons to buy;
   - "What argues against it" - Zacks' dated risks;
   - "Set aside" - candidates excluded by the contradiction test, with reason and date;
   - one line naming the leading candidate and what decides it;
   - a small line chart of the next-year estimate trend, sold name versus leading candidate, indexed to 90 days ago (calculation), when the client can render charts.
4. Window calendar - sale date, first day after the window, earnings dates inside it.
5. Buy-back view - one line per position.
6. Open checks for the advisor and tax professional - cost basis and lots, short- versus long-term, gains available to offset, purchases of the sold name in the prior 30 days, the same security in other household or retirement accounts, substantially-identical determination, position sizing.

## Worked example (shape only - always pull live values)

User: "Stock A is on my harvest list. What do I hold for the next month, and do I want it back?"

- Triage: Stock A is Rank 4 and its next-year consensus has fallen over 90 days - "Harvest and replace".
- Candidates: the industry screen at Rank <= 2 returns Stock B (Rank 1, consensus rising) and Stock C (Rank 2).
- Grounding: Stock A's report, published last week, is Underperform with a sell case only. Stock B's report, published three weeks ago and after its last Rank change, is Outperform with a buy case; it also lists competition as a risk. Both are current.
- Card: "Why let it go: Zacks' report of <date> points to slowing demand and a guidance cut. Why Stock B: Zacks' report of <date> points to market expansion and margin gains. What argues against it: the same report flags new competitors next year. Same Zacks industry, but Stock B is a much smaller company with a higher beta."
- Variant: had Stock B's current report been Underperform, it would be listed under "Set aside - Zacks' report of <date> is Underperform" and Stock C would be checked next.
- Buy-back view: "Replacement looks like the keeper - re-run after the window."

## Guardrails

- Use only Zacks MCP tools as the data source. Do not search the web or fill gaps from memory.
- Every loss amount, % change in estimates, indexed chart value and window date is a calculation from Zacks data or the user's inputs and is labelled as a calculation. Zacks Rank, style scores, consensus estimates, price changes and screen results are Zacks figures.
- Research and commentary are Zacks' opinion: attribute, date and paraphrase them. Never present them as fact, and never mix a figure from a report with a live figure without saying which is which.
- No alternative is offered against current Zacks research. Set-aside names are always listed with the reason.
- Not tax advice. State the general wash-sale window, list the tax questions as open checks, and leave the rulings to the tax professional.
- Write "harvest candidate", "replacement candidate" and "rebuy candidate". Never "sell", "buy" or "trade" as instructions.
- Never show index data. Every index means its ETF from the index-to-ETF mapping (S&P 500 is SPY, Nasdaq-100 is QQQ, Russell 2000 is IWM).
- Keep the calls bounded: one ETR call per five positions for triage; per harvest position one screen, one comparison and at most three research reports (the sold name and two candidates); commentary only when the research is dated.
- This playbook covers loss positions and their stand-ins. For a general upgrade of holdings or new weights, use the portfolio rebalance playbook.

## Sources and citation

One "Sources:" section for the whole answer, in the format the tools specify: every sold name and candidate shown (including set-aside names), the screen used, and every research report, commentary piece and industry commentary used, each with its publish date.

## Feedback

Close with one line inviting the user to share feedback on this harvest review in the chat.
