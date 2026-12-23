# Zacks Financial Data

The plugin adds Zacks Investment Research workflows to Claude (claude.ai chat, Cowork and Claude Code), on top of the Zacks Financial Data connector:

- **getting-started**: a guided walkthrough for new users, by investor goal (advisor, portfolio manager, individual investor, analyst). It runs one live step at a time on the user's own tickers and has no end state. Uses one or two calls per step, on at most five tickers. It lists the ready-made workflows first and offers them as goals, so a new workflow shows up in the tour as soon as it ships.
- **market-extremes**: finds overbought and oversold US stocks with four Zacks screens, then charts and tables them. Uses up to 40 distinct tickers of the plan's daily ticker budget.
- **portfolio-report**: reviews a portfolio or watchlist. It covers return attribution, sector and industry weights, a comparison with benchmark ETFs (SPY and QQQ by default), Zacks Rank changes with the estimate revisions and Street actions behind them, Zacks' industry outlook for the largest exposures, and Zacks' view on the holdings that changed.
- **portfolio-rebalance**: proposes Zacks-ranked replacement candidates and new weights for flagged holdings (weak Rank, recent downgrade, bottom-quartile industry or over a concentration cap), and shows the portfolio before and after. Uses one custom screen per flagged holding.
- **tax-loss-harvest**: helps with tax-loss harvesting from a portfolio or a single stock. It shortlists losing positions, finds Zacks-ranked replacement candidates in the same industry (or the stand-in ETF) to hold during the wash-sale window, backs each one with dated Zacks research and sets aside any that recent research argues against, and gives a buy-back view on the sold stock. Tax questions are listed as open checks for the tax professional.
- **earnings-call-highlights**: explains what happened on a company's earnings call from Zacks Earnings Call Highlights (results versus consensus, guidance, what the CEO and CFO stressed, analysts' questions and KPIs) and compares it with earlier quarters: a guidance table showing raises and cuts, KPIs that repeat across quarters, and shifts in executive language. It checks the story against reported financials, estimate revisions and broker actions, and can rank the week's reporters by what changed.
- **market-index-etf-standins**: the ETF that stands in for each market index, each Zacks sector (an 11-ETF sector scoreboard) and each leading industry, plus international markets, bonds, gold, silver, oil and the dollar (exact stand-ins, closest-ETF proxies, and indices, sectors or industries with no stand-in), with SPY and QQQ as default benchmarks. Uses one distinct ticker per stand-in ETF.
- **etf-portfolio-construction**: builds or re-weights an ETF-only portfolio in sleeves (stocks, bonds, sectors, industries, regions and styles), so every later change is one ETF weight, with proposed weights and a look-through of the holdings.
- **stock-ideas**: a short list of stock ideas by strategy (hidden gems, fresh upgrades, momentum leaders, blue-chip income, contrarian rebounds, Zacks-versus-Street disagreements, theme and industry leaders), each with the reason it surfaced, the signal that agrees or disagrees, and what Zacks has written about it.
- **pick-me-a-stock**: researches 5 to 10 stock picks through an iterative funnel: a wide start from screens, Zacks' Wide Moat list, estimate momentum, under-the-radar quality, insider buying, dividend raises and Zacks editorial, then cuts on hard data, analyst revisions and broker actions, a moat test and an attempt to kill each pick. It shows the counts at every stage, a moat verdict per pick, the case for and against, and near misses.
- **strategy-shortlist**: narrows the stock universe to about five names that fit a strategy (core, income, growth and income, or a size or sector fill) and hold up against their own industry. It ranks on return on capital and earnings yield, counts scored checks on estimates, surprises and broker conviction, compares each name with its industry, tries to disconfirm it with dated Zacks research and news, and can add a one-page research brief on a single stock. It shows the counts at every stage and says which names it could not judge.
- **weekly-client-newsletter**: drafts a one-page weekly market note, for an advisor to send to clients or for an active investor: a stand-in ETF scoreboard, a one-sentence lead, what drove the week with the earnings that stood out, an optional exhibit of the week and next week's earnings calendar. The advisor's view stays theirs; the investor edition adds a Zacks signals section. It carries a "Powered by Zacks Investment Research" line.

Each Zacks plan has a daily budget of distinct tickers; calling the same ticker again that day is free. The API enforces it: when the budget runs out it still answers HTTP 200, with a `plan_notice` naming what was not returned and when the budget resets.

## How to use it

Install the plugin, open its Connectors tab, connect **Zacks Financial Data** and sign in with your Zacks account. Then ask Claude, for example, "what can Zacks do?", "show me this week's market extremes" or "review my portfolio: AAPL 30, MSFT 25, NVDA 20, JPM 15, XOM 10", then "suggest a rebalance".

## What data it sends

The plugin itself stores nothing. Your requests (tickers, screen criteria and portfolio symbols) go only to the declared Zacks connector at `https://mcp.zacksdata.com/`, which answers with Zacks data. The skills tell Claude to use only Zacks data, to label any number it derives as a calculation, and to cite zacks.com sources. See the [privacy policy](https://zacksdata.com/privacy/).

## For maintainers

This repository is the plugin. It is also the only home of the playbook text: the Zacks MCP gateway downloads `main` when its image is built, and serves each `skills/*/SKILL.md` through its `get_zacks_playbook` tool to every assistant, not only Claude. So:

- Keep each skill's body client-neutral. Make chart, artifact and code steps conditional ("if your client can render charts...").
- Keep the frontmatter `metadata` fields (`playbook_id`, `title`, `use_when`, `tools_used`, `updated`) and the `## Guardrails`, `## Sources and citation` and `## Feedback` sections, which the tool returns as separate fields. If one is missing, the gateway build fails.
- To release, raise `version` in `.claude-plugin/plugin.json` and merge to `main`. The Claude directory publishes the plugin, and the next gateway deploy serves the new text.
- To check a change, run `claude plugin validate --profile directory .`.

## License

MIT. See [LICENSE](LICENSE).
