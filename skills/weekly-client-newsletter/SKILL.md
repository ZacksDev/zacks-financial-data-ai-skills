---
name: weekly-client-newsletter
description: Draft a one-page weekly market note from Zacks data, for an advisor to send to clients or for an active investor to read - a stand-in ETF scoreboard for US and international stocks, bonds and metals, a one-sentence lead, what drove the week, the earnings that stood out, an optional exhibit of the week, next week's earnings calendar, the advisor's own view, and for investors a Zacks signals section (Rank upgrades, dividend raises, insider buying). Use when the user asks to write, draft, design, update or schedule a weekly market newsletter, market note, market update or client letter.
metadata:
  playbook_id: weekly_client_newsletter
  title: "Weekly market newsletter: a one-page market note for an advisor's clients or for an active investor"
  use_when: "User asks to write, draft, design, update or schedule a weekly or periodic market newsletter, market note, market update or client letter, whether an advisor sends it to clients or an investor reads it themselves"
  tools_used: get_zacks_playbook, run_custom_screen, get_custom_screen_criteria, get_real_time_news, get_zacks_trending_tickers, get_industry_commentary, compare_stocks, get_dividend_announcements, get_insider_buying
  version: "0.6.0"
  updated: "2026-12-12"
---

# Weekly market newsletter

Draft a short weekly market note: what markets did, what drove the move, what Zacks data shows underneath, and what is on next week's calendar. It has two audiences, chosen in step 1. The advisor newsletter is a draft in the advisor's name, for the advisor to review, edit and clear before sending it to clients. The investor newsletter is for an active investor to read themselves. The newsletter is one page. The only exception is the two-page edition, which adds two tables when the user asks for it. If a tool named below is not available in the session, or returns nothing, skip that item, keep going, and list what was skipped in the notes to the advisor. Do not stop to ask how to proceed.

## Step 1: settings (ask once)

Ask for these in one message (a choice card if the client has one). Skip anything the advisor already gave. On a scheduled or unattended run, do not ask: use the settings from the request and the defaults.

| Setting | Default |
|---|---|
| Audience | Ask: "Is this for an advisor to send to clients, or for you as an active investor?" With no answer: advisor newsletter |
| Firm name and sign-off (advisor newsletter) | "[Firm name]" placeholder |
| Edition | General market edition. Model-portfolio edition when the advisor gives the tickers of a model portfolio or focus list, or the investor gives a watchlist or holdings (up to 30) |
| Our view (advisor newsletter) | Ask: "What is your view this week, in a sentence or two?" With no answer, a marked placeholder: "[Advisor: add your view, 2 to 4 sentences]" |
| Length | One page |
| Format | PDF. Other choices: an editable document, or plain text for an email |
| Branding (advisor newsletter) | None. The advisor may supply a logo and colours |
| Disclosure (advisor newsletter) | "[Firm disclosure]" placeholder |

The list is a model or a focus list, not one client's account. If the advisor pastes account data, use the ticker symbols only. In the investor newsletter, skip the settings marked advisor newsletter.

## Screen items

`run_custom_screen` takes item ids, not names. Use these ids as they are; no lookup is needed for them. Call `get_custom_screen_criteria` only if the tool rejects one.

| Universe | Item | Id |
|---|---|---|
| ETF | Performance 1W (%) | 1042 |
| ETF | Performance 1M (%) | 1040 |
| ETF | Performance YTD (%) | 1050 |
| Stock | Last EPS Report Date (yyyymmdd) | 17050 |
| Stock | Last EPS Surprise (%) | 17005 |
| Stock | % Price Change (1 Week) | 14030 |
| Stock | Next EPS Report Date (yyyymmdd) | 17055 |
| Stock | Q1 Consensus Est. | 19015 |
| Stock | Earnings ESP | 17060 |
| Stock | Market Cap (mil) | 12010 |
| Stock | COM/ADR/Canadian | 11045 |
| Stock | Zacks Rank | 15005 |
| Stock | Zacks Rank Change Indicator | 15010 |
| Stock | VGM, Momentum and Value Scores | 15045, 15040, 15030 |
| Stock | PEG Ratio | 22020 |
| Stock | % Change F1 Est. (4 weeks) | 18020 |

A screen needs at least one condition. For an ETF screen over a ticker list, use Performance 1W (%) >= -100, which keeps every ticker.

## Step 2: market scoreboard

1. Call `get_zacks_playbook` with `get_market_indices_benchmarks` and follow its ETF comparison step. Every scoreboard figure comes from `run_custom_screen` with `universe` "etf", the stand-in ETFs as the starting universe, and the columns Performance 1W (%), Performance 1M (%) and Performance YTD (%). `get_zacks_metrics` carries no weekly or monthly ETF performance: do not use it for the scoreboard, and do not conclude from it that the figures are missing. Send at most ten tickers per screen call (United States and International in one call; Bonds, Metals and the two context ETFs in another).
2. Rows, in four groups and in this order. United States: S&P 500 (via SPY), Nasdaq-100 (via QQQ), Dow Industrials (via DIA), Russell 2000 (via IWM). International, in US dollars, each written "closest ETF": Europe VGK, Japan EWJ, China MCHI, emerging markets EEM, Mexico EWW, Brazil EWZ. Bonds, fund price change, each "closest ETF": US bonds AGG, global bonds BNDW, high-yield bonds JNK, emerging-market bonds EMB. Metals, fund price change, each "closest ETF": gold GLD, silver SLV. Show only the rows the screen returns.
3. Sectors: run the ETF screen on the sector scoreboard list with the Performance 1W (%) column, sorted descending, in two calls of at most ten tickers each. The top and the bottom of the combined list are the best and the worst sector of the week, and the full list feeds the exhibit of the week in step 3 when it is used. Sectors are not scoreboard rows in the one-page edition.
4. Use the columns that came back. Head the first column "1 week to <as-of date>". If the 1-week column is missing, show the others and say so in the footer. Never work out a weekly change from other fields. Drop a row that has no data.
5. Context, in the same call as Bonds and Metals: oil (closest ETF: USO) and the US dollar (closest ETF: UUP). They feed the "Other markets" paragraph in step 3 and are not scoreboard rows.

## Step 3: what drove the move

Gather:

1. Market and economy: `get_real_time_news` once with `subcategory` [144, 126, 73] and no tickers. Keep only pieces published in the last 7 days.
2. Trending tickers: `get_zacks_trending_tickers` once with `mode` "trending" (attention growing fastest over the last 3 days) and `count` 5.
3. Earnings that stood out: one `run_custom_screen` with Last EPS Report Date (yyyymmdd) used twice as a range covering the last 7 days, market cap of $10B or more, and Last EPS Surprise (%) and % Price Change (1 Week) as columns, sorted by market cap, descending, ten rows. Keep up to three companies whose result stood out: a large beat or miss against the Zacks consensus, or a stock that moved against its result over the week (a beat with a fall, a miss with a rise), judged against the 1-week change of the S&P 500 (via SPY). A result in line with the consensus, with a stock that moved with the market, is not news: leave it out. Then `get_real_time_news` once with those tickers and `subcategory` [218], `record_count` 1, for one line on why (guidance, one business line, a one-off item). Give a slot to any company the market news names as the week's main mover.
4. Sector view: for the best and the worst sector ETF of the week, call `get_industry_commentary` once each with the closest Zacks industry from the stand-in playbook, and keep one sentence of Zacks' outlook with its date. If nothing comes back, leave it out.

Then write the lead and two paragraphs, and, only when no exhibit of the week is used, the other-markets paragraph and the balance:

- **Lead.** One sentence under the masthead: what happened this week and the main reason. It may carry one figure, the 1-week change of the S&P 500 (via SPY), or none.

- **Stocks: what drove the move.** Start with the week's catalyst (a company event, a policy move, a data release). Then what changed mid-week. Then the earnings that stood out: for each, the reported figure against the Zacks consensus, the stock's change over the week and one line on why. Then the best and the worst sector. End with the five trending companies and each one's Zacks Rank. Do not explain a trending name by saying that it reported earnings: that is not news.
- **Bonds and the economy: what drove the move.** The week's releases with their numbers and dates (growth, inflation, jobs, spending), what Zacks says they mean for interest rates if an article says it, and the direction of the bond rows on the scoreboard.
- **Other markets** (only without an exhibit). Two or three sentences from the International, Metals and context figures: which markets led and which lagged, gold and silver, oil and the dollar. Give a reason for a move only when a Zacks article from the week states it; otherwise give the figures alone.
- **The week's balance** (only without an exhibit). Two sentences, one on stocks and one on bonds. Nothing that is not already above.

**Exhibit of the week.** Decide whether one picture or one small table tells this week better than a paragraph. Use at most one, and only when the week calls for it:

- Sector bars: the 1-week change of the eleven sector ETFs as a bar chart, when the gap between the best and the worst sector is wide, or the week's catalyst hit some sectors far harder than others. Caption: "Ranked by the 1-week performance of each sector's closest ETF."
- Earnings table: the earnings that stood out (company, surprise against the Zacks consensus, change over the week), when company results were the week's main story.
- No exhibit: a quiet week, or a week whose story is a single event.

When an exhibit is used, leave out the other-markets paragraph and the week's balance. When it is not, write both. If the client cannot draw a chart, show the exhibit as a small table.

Zacks market articles quote index points, index levels and futures moves. Do not carry those numbers into the newsletter. Describe the direction in words and let the scoreboard supply the figures. ETF figures quoted in an article may be used, named as the ETF.

## Step 4: Zacks signals

Investor newsletter only. The advisor newsletter has no Zacks signals section: skip this step. The one exception is the two-page advisor edition with a model list, which still runs item 1 of the model-portfolio list below to fill its model table. In the investor newsletter the signals are the main section of the page, with up to five items of one or two lines each, placed directly under the scoreboard; for every company named, give its Zacks Rank, the scores that earned its place, the 4-week change in the current-year estimate and the next earnings date. Order of preference: Rank changes, dividends, insider buying, then movers. Always attempt the dividend and the insider call in both editions. If either tool is not in the session, skip its item and list it in the notes.

**Model-portfolio edition** (the list is the starting universe):

1. One `run_custom_screen` on the list with Zacks Rank, Zacks Rank Change Indicator, 1-week price change, 4-week change in the current-year estimate and next earnings report date as columns.
2. Rank changes: for names whose change indicator is not zero, call `compare_stocks` and keep those whose Rank `last_change_date` falls in the last 7 days. Write "upgraded to" or "downgraded to" with the previous Rank.
3. Movers: the two best and two worst names by 1-week price change.
4. Dividends: one `get_dividend_announcements` call (`days` 7) with the list. Report a raise or a cut as the new amount against the previous amount.
5. Insider buying: one `get_insider_buying` call (`days` 7, no ticker, all pages) and keep only rows for names on the list. Several insiders buying the same name is worth a line.

**General market edition** (no list):

1. Rank upgrades among large companies: one `run_custom_screen` with market cap of $50B or more, Zacks Rank Change Indicator above zero and Zacks Rank of 2 or better. Ask for the VGM, Momentum and Value Scores, the PEG ratio and the 4-week change in the current-year estimate as columns of that same screen (no separate comparison call), sorted by the 4-week estimate change, descending, ten rows. Report `total_matches` as the count and name five companies. The change indicator compares today's Rank with the Rank four weeks ago: write "over the past four weeks", never "this week".
2. Choosing the five names: give each upgraded company one point for each of these: Zacks Rank 1; VGM Score A or B; Momentum Score A or B; Value Score A or B, or a PEG ratio of 1.5 or less; on the trending list from step 3. Name the five with the most points. Break ties by the larger 4-week estimate change, then by market cap. Do not name two companies from the same sector unless fewer than three sectors are available. Beside each name give its reasons in a few words ("Rank 1, Momentum A, trending").
3. Dividends: one `get_dividend_announcements` call (`days` 7, no tickers, all pages). Keep the companies whose new amount is above the previous amount.
4. Insider buying: one `get_insider_buying` call (`days` 7, no ticker, all pages). Keep the companies, and note where several insiders bought the same one.
5. Size filter: one `run_custom_screen` with the companies kept in 3 and 4 as the starting universe (up to 100) and market cap of $10B or more, sorted by market cap, descending, ten rows. From the companies that pass, report up to two dividend raises (new amount against the previous amount) and up to two insider purchases (who, their title, the value). If none pass for an item, leave that item out.

If nothing changed, say so in one line ("No Zacks Rank changes in the model this week") rather than filling the section.

## Step 5: next week, day by day

A table with one row per trading day and two columns.

1. Economic data: the releases the Zacks articles from step 3 named, on the day the article gives. Add a consensus or a previous figure only when the article states it.
2. Company earnings: one `run_custom_screen` with the item Next EPS Report Date (yyyymmdd) used twice as a range (next Monday to next Friday), and Q1 Consensus Est. and Earnings ESP as columns, sorted by market cap, descending. General edition: add market cap of $10B or more and COM/ADR/Canadian not equal to ADR, ten rows. Model-portfolio edition: the list is the starting universe. Show up to four names a day, largest first. For the largest one or two of the week, add the Zacks consensus EPS and whether the Earnings ESP is positive or negative.
3. The data carries the report date only. Do not say "before the open" or "after the close".
4. Leave out a cell, or a day, that has nothing.

## Step 6: write the page

Deliver the format chosen in step 1. For a PDF, build one portrait page (two for the two-page edition), with the firm's logo and colours if the advisor supplied them, and check that nothing spills onto an extra page. If the client cannot create files, write an editable document or put the newsletter in the chat, and say so in the notes. Layout: masthead across the top; the lead sentence under it; the scoreboard on one side with the two "what drove the move" paragraphs beside it; then, across the page, either the exhibit of the week, or the other-markets paragraph and the week's balance; the next-week table; "Our view"; the footer last. The investor newsletter adds the Zacks signals section directly under the scoreboard, and leaves out the firm name, "Our view" and the disclosure. In a chat or a single-column document, keep the same order.

Powered-by line: print "Powered by Zacks Investment Research" once, in the footer at the end of the page, with the Zacks triangle icon before the words. Keep it very small and never dominant: the icon is no taller than the footer text, and the line is in the same small print as the rest of the footer. It never appears in the masthead or beside the firm's logo: the newsletter is the advisor's. Use the icon file `assets/zacks-icon.svg` that ships with this skill, also served at https://raw.githubusercontent.com/ZacksDev/zacks-financial-data-ai-skills/main/skills/weekly-client-newsletter/assets/zacks-icon.svg. If the icon cannot be loaded, or the format is plain text, print the words alone. Never draw, recreate or alter the logo.

Footer: set it in small print, the smallest size that is still readable (about 7 point in a PDF), so that it takes as little of the page as possible. It holds the data as-of date, one method line (market figures are price changes of the ETFs named, not index returns; what is a calculation), one line on what the Zacks Rank is, in the advisor newsletter the disclosure, and last the powered-by line. The source list is never on the page: it goes below the newsletter.

| Block | Limit |
|---|---|
| Masthead: firm, "Weekly market note", week covered, data as-of date | 2 lines |
| Lead: what happened this week and the main reason | 1 sentence, 30 words |
| Market scoreboard, gains and losses marked by colour if the client can | 16 rows |
| Stocks: what drove the move | 110 words |
| Bonds and the economy: what drove the move | 80 words |
| Exhibit of the week, only when the week calls for one | 1 chart or small table |
| Other markets, only without an exhibit | 50 words |
| The week's balance, only without an exhibit | 40 words |
| Zacks signals (investor newsletter) | 5 items, 120 words |
| What to expect next week | 5 rows |
| Our view (advisor newsletter): the advisor's view in 2 to 4 sentences, or the placeholder | 60 words |
| Footer, in small print: data as-of date, the method line, one line on what the Zacks Rank is, in the advisor newsletter the disclosure, and the powered-by line with the small icon | 5 lines |

The two-page edition adds two tables and no prose: the eleven sector ETFs, and a model table (ticker, company, Zacks Rank, 1-week change, next earnings date).

Writing rules:

- Write for investors, not analysts: plain words, short sentences, every term explained the first time or left out.
- Each fact appears once. The lead may repeat one scoreboard figure; the balance sums up and does not repeat figures.
- No empty cells, no dashes for missing values, no placeholder rows.
- Percentages with a sign and one decimal. One as-of date for the whole scoreboard, stated once.
- If the page runs long, cut in this order: the exhibit of the week, the industry-outlook sentence, the last signal (investor newsletter). Never let the newsletter run past its page.

Below the newsletter, outside it, give the advisor four things: a request to confirm or correct the wording of "Our view" (or to supply the view, if the placeholder is showing); a reminder that this is a draft to review and clear with the firm before sending; the full source list; and one offer to adjust (another edition, another length, a recurring weekly run). In the investor newsletter, give only the source list and the offer to adjust.

## Guardrails

- Use only Zacks MCP tools as the data source. Do not search the web or fill gaps from memory.
- Never show index levels, index points, index returns or futures moves, including those quoted inside Zacks articles. Every market figure is a stand-in ETF's figure, named as the stand-in playbook sets out: "S&P 500 (via SPY)" for an exact stand-in, "the closest ETF to ..." for a proxy.
- A bond ETF row is the fund's price change, never a yield. A gold or silver ETF row is the fund's price change, never the metal's price per ounce. US-listed international ETFs are priced in US dollars: never call their figures local-currency returns.
- A Treasury yield, a rate-decision probability or a consensus figure for an economic release appears only when a Zacks article from the last 7 days states it. Never supply one from memory.
- State the as-of date the screen returned. The 1-week column is the screen's rolling week to that date: do not label it with calendar dates the data does not carry. The newsletter only ever shows what the tools returned in this run; anything a tool does not support is left out, never estimated.
- A volatility index and a dollar index are index data: never show their levels. Oil and the dollar appear only as the price change of their ETFs, named as the closest ETF, never as a price per barrel or an index level.
- "Our view" is the advisor's. Never invent a house view, an allocation stance, a forecast or a recommendation to clients. Write up only what the advisor said, no stronger than they said it, and ask them to confirm the wording. Without input, show the placeholder. "The week's balance" is a summary of what happened, never an outlook.
- The newsletter gives no buy, sell or hold advice and promises no return. A Zacks Rank is described as Zacks' rating based on earnings-estimate revisions, attributed to Zacks.
- Zacks opinion is attributed and dated. The Zacks Rank is recomputed daily and an article is a view as of its publish date: never merge the two.
- Any change, count, ranking or percentage you derive (a dividend raise in percent, the number of upgrades, best and worst) is labelled as a calculation, beside the figure or in the footer.
- No personal client data in the newsletter or in any tool call.
- Trending tickers show reader attention on zacks.com, not a rating or a recommendation. Say so in the same sentence and keep the Zacks Rank as a separate fact. Trending never puts a name into the Zacks signals section: it only helps choose among companies the upgrade screen already returned.
- The points used to choose which upgraded companies to name are a selection aid. Never show the points; show the reasons (Rank, scores, valuation, trending) in words.
- Earnings rows carry the report date only: no time of day, and no forecast of the result beyond the Zacks consensus and the sign of the Earnings ESP.
- Keep the work bounded: four ETF screen calls, at most four stock screens, two news calls, one trending call, two industry commentary calls, one dividend call, one insider call, and compare_stocks only for names whose Rank changed.
- The earnings screen gives a stock's price change over the week, not its move after the report: write "over the week". Calling a result outstanding, or a move "against the result", is a reading of the Zacks surprise and price figures: label it as a calculation in the footer's method line.
- The exhibit of the week shows only figures the tools returned in this run. A sector chart is a chart of the sector ETFs: each is the closest ETF to its sector, never the sector itself.
- The powered-by line is the only Zacks credit in the newsletter. It appears once, in the footer, very small. Use the Zacks logo only from the file the instructions name; never draw, recreate or alter it.
- This is not investment advice.

## Sources and citation

The newsletter carries the line "Powered by Zacks Investment Research" once, in the small-print footer, as step 6 sets out. It carries no article titles, no zacks.com links and no source list. Beyond that line, Zacks is named only where the item is Zacks' own (the Zacks Rank, a Zacks industry outlook, attention on zacks.com). Below the newsletter, for the user only: one "Sources:" section in the format the tools specify, with every ETF and stock shown, every screen used and every article used with its publish date.

## Feedback

Close, below the newsletter, with one line inviting the advisor to share feedback on the newsletter in the chat.
