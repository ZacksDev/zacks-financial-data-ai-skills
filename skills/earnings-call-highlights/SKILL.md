---
name: earnings-call-highlights
description: Explain what happened on a company's earnings call using Zacks Earnings Call Highlights - results versus consensus, guidance, what the CEO and CFO stressed, analyst questions and KPIs - and compare the latest call with earlier quarters to show how guidance, KPIs and executive language changed. Use when the user asks what management said on a call, how the quarter went, how the message or guidance changed from last quarter, how tone or KPIs are trending, or which reporters' calls stood out.
metadata:
  playbook_id: earnings_call_highlights
  title: "Earnings call highlights: what was said, what changed, what the data shows"
  use_when: User asks what management said on an earnings call, how a quarter went, how guidance or the message changed from earlier quarters, how executive tone or KPIs are trending, or which recent reporters' calls stood out
  tools_used: get_real_time_news, get_zacks_metrics, get_income_statement, get_wall_st_rating, run_custom_screen, get_custom_screen_criteria
  version: "0.1.0"
  updated: "2026-12-23"
---

# Earnings call highlights

Zacks publishes an Earnings Call Highlights article after each covered call: results against the Zacks consensus, guidance, what the CEO and CFO stressed, the analysts' questions and the KPIs management discussed. This workflow reads the latest one, sets it against earlier quarters, and checks the story against Zacks data. The output is Zacks' account of the call plus labelled calculations. It is not investment advice.

## Say this up front, once

- The highlights are Zacks' summary of the call, not the transcript. Tone and wording are Zacks' paraphrase; quote only what the article itself quotes.
- History is short: most companies have two or three quarters of highlights. Say how many quarters were found before comparing.
- KPIs differ by company and by quarter. A KPI can be trended only when it appears in at least two quarters' articles.

## Steps

### 1. Fetch the highlights

Call `get_real_time_news` with `tickers` = [the company], `subcategory` = [661]:

- `record_count` 1 for "what did they say on the call".
- `record_count` 3 to 5 for "what changed" or "trend" questions.

Keep only items whose `category_name` is "Analyst Blog Plus : Earnings Call Takeaways". Take the fiscal quarter from the headline or first paragraph (for example "Q3", "second-quarter fiscal 2027"); fiscal quarters do not always match calendar quarters. Date each article by its `publish_date` and write "published <date>". The call itself is usually a day earlier; do not state a call date the article does not give.

No highlights returned: say "Zacks has no earnings call highlights for <company>". Then offer the latest earnings article (`subcategory` [218]) and label it clearly as a results article, not a call summary.

### 2. Read each quarter into the same frame

For every article, extract the same seven fields so quarters line up:

| Field | What to take |
| --- | --- |
| Results | EPS and revenue versus the Zacks consensus, beat or miss |
| Guidance | Each figure with its period, and the direction the article states (raised, reaffirmed, lowered, introduced) |
| KPIs | Company operating metrics with values (deliveries, same-store sales, backlog, segment revenue, margin in bps) |
| Executive emphasis | What the CEO and CFO stressed, by name and role |
| Tone | The article's own characterization (confident, cautious, measured) and any direct quote it carries |
| Q&A | Analyst firm and the topic of each question reported |
| Zacks signals | Zacks Rank and Style Scores as of the publish date |

### 3. Answer "what happened"

For a single quarter: lead with one sentence on the call's main message, then results, guidance, the two or three points executives stressed, what analysts pressed on, and the risks named. Attribute and date: "Zacks' highlights of the Q3 call, published <date>, report that the CFO lowered...".

### 4. Compare quarters

Show change, not a list of summaries:

- **Guidance ladder**: one row per guided metric, one column per quarter, the direction in each cell. A raise followed by a cut is the headline; say it.
- **KPI trend**: only KPIs present in two or more quarters. Note where the definition changes (for example gross margin with and without a one-off benefit).
- **Language shift**: themes that appeared, faded or reversed between quarters (for example "taking longer than anticipated" replacing "on track"), tone words the article used each time, and questions analysts kept returning to. Present this as a reading of Zacks' summaries.
- **Executive changes**: a new CEO or CFO speaking, or a change in who answers which topic.

Any count, change or direction derived across quarters is a calculation; label it so.

### 5. Check the story against Zacks data

- `get_income_statement` (quarterly) for reported revenue and margins further back than the highlights reach. Use it to extend a KPI trend when the metric is a statement line.
- `get_zacks_metrics` for the current Zacks Rank, estimate revisions and surprise history. Compare with the Rank stated in the article and say what changed since the call.
- `get_wall_st_rating` with `day_range` "0-30" for broker actions after the call.

When the call's tone and the data point different ways (a confident call while estimates fall, or a cautious call while brokers raise targets), say so in one line and label it as a calculation from Zacks data, not a Zacks signal.

### 6. Several companies

For "which calls stood out this week" or a list of holdings:

- Reporters: find who reported with `run_custom_screen` on Last EPS Report Date (look up its item id once with `get_custom_screen_criteria`, `search` "Last EPS Report Date"), with a market-cap floor the user accepts.
- Fetch highlights in batches of up to five tickers per `get_real_time_news` call, `record_count` 1.
- Rank the calls by what changed: guidance raised or cut, a surprise against consensus, a tone shift from the prior quarter, or tone that disagrees with revisions. Show the top five with one line each and offer the rest.

## Output

1. One-line answer: the call's main message, or the main change across quarters.
2. Quarter card (single call), or comparison tables (several quarters): guidance ladder, KPI trend, language shift.
3. Data check: current Rank and revisions versus the article's date, broker actions since the call.
4. A small chart of a KPI or guidance range across quarters, when the client can render charts and three or more points exist.
5. Open questions the highlights cannot answer (exact wording, items not covered), each in one line.

## Worked example (shape only - always pull live values)

User: "How has Stock A's message changed over the last few calls?"

- Fetch: three highlights articles found (Q1, Q2, Q3 of the fiscal year).
- Guidance ladder: full-year sales growth raised in Q1, raised again in Q2, then cut back to the Q1 range in Q3 - "the raise did not hold".
- KPI trend: direct-to-consumer growth reported in all three quarters; gross margin in Q2 included a one-off benefit, so it is shown with and without it.
- Language: Zacks describes Q1 as "more confident than the headline miss suggested"; by Q3 management "remains cautious" on wholesale timing.
- Data check: the Zacks Rank in the Q3 article and today, the 30-day estimate change (calculation) and broker actions since the call.

## Guardrails

- Use only Zacks MCP tools as the data source. Do not search the web or fill gaps from memory.
- Highlights, tone and quotes are Zacks' account of the call: attribute and date them, paraphrase them, and never present them as management's exact words unless the article quotes them.
- Figures in an article are as of its publish date, including the Zacks Rank; never mix them with live figures without saying which is which.
- Cross-quarter changes, counts, indexed values and tone-versus-data flags are calculations and are labelled so.
- Never show index data. Every index means its ETF from the index-to-ETF mapping.
- Keep calls bounded: one news call per company (or per five companies), one statement call and one metrics call per company, broker ratings only when asked about reaction or when tone and data disagree.

## Sources and citation

One "Sources:" section: every highlights article and earnings article used, each with its publish date, plus the quote page for every company covered, in the format the tools specify.

## Feedback

Close with one line inviting the user to share feedback on this call review in the chat.
