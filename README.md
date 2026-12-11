# 🏛 Wall Street Playbooks

**45 playbooks Wall Street analysts actually follow, turned into prompts you can paste into ANY AI.**

ChatGPT. Grok. Gemini. Claude. No code, no terminal, no paid data terminal.

Built from [Claude for Financial Services](https://github.com/anthropics/financial-services), Anthropic's open-source reference library for banks, hedge funds and private equity (the same AI that Citadel, Millennium and Walleye Capital run on). Every playbook was rewritten to work as a standalone prompt in any AI model.

---

## ⚡ Start here: the one-prompt Wall Street desk

**[MASTER-PROMPT.md](MASTER-PROMPT.md)**: six core equity-research playbooks in one prompt. Paste it, pick a number, give it a ticker.

1. Morning note: what moved overnight + trade ideas
2. Earnings preview: bull, base & bear before a report
3. Idea screen: the value, growth, quality & short screens funds run
4. Catalyst calendar: every event that can move your stocks
5. Thesis check: intact, weakening or broken
6. Sector map: who wins, who loses, what's priced in

## How to use any playbook

1. Open a playbook below
2. Hit the **copy** button on the box
3. Paste it into ChatGPT, Grok, Gemini or Claude
4. Tell it the ticker, company or deal & paste any data you have

**Tips**
- Use an AI with web search on, so it pulls live numbers & cites sources.
- The modeling playbooks (DCF, LBO, 3-statement, comps) build spreadsheets: use an AI that can run code & create files (ChatGPT or Claude), or it will give you the tables & formulas to paste into Excel/Sheets.
- The biggest playbooks (Initiating Coverage, DCF, Earnings Analysis, Pitch Deck, 3-Statement) are long: they work best in models with large context windows.

---

## 📚 All 45 playbooks

### 📈 Equity Research — the desk that covers stocks (9)

| Playbook | What it does for you |
|---|---|
| [Morning Note](playbooks/equity-research/morning-note.md) | What moved overnight + trade ideas, readable in 2 minutes |
| [Earnings Preview](playbooks/equity-research/earnings-preview.md) | Bull, base & bear before a company reports + the 3-5 things that move the stock |
| [Idea Generation](playbooks/equity-research/idea-generation.md) | The value, growth, quality, SHORT & special-situation screens funds run |
| [Catalyst Calendar](playbooks/equity-research/catalyst-calendar.md) | Every upcoming event that can move your stocks, ranked by impact |
| [Thesis Tracker](playbooks/equity-research/thesis-tracker.md) | Is your thesis still intact, or is it time to exit |
| [Sector Overview](playbooks/equity-research/sector-overview.md) | Full sector map: who wins, who loses, what's priced in |
| [Earnings Analysis](playbooks/equity-research/earnings-analysis.md) | Full post-earnings update report: beat/miss, guidance, what changed in the thesis |
| [Model Update](playbooks/equity-research/model-update.md) | Update a model after earnings, guidance or macro changes |
| [Initiating Coverage](playbooks/equity-research/initiating-coverage.md) | A full institutional initiation report, the way banks launch coverage on a stock |

### 🧮 Valuation & Modeling (9)

| Playbook | What it does for you |
|---|---|
| [Comps Analysis](playbooks/financial-analysis/comps-analysis.md) | Comparable-company valuation: multiples, benchmarks, who's cheap vs peers |
| [DCF Model](playbooks/financial-analysis/dcf-model.md) | A real DCF valuation from SEC filings, with WACC & sensitivity tables |
| [LBO Model](playbooks/financial-analysis/lbo-model.md) | Leveraged buyout model, the way private equity prices a deal |
| [3-Statement Model](playbooks/financial-analysis/3-statement-model.md) | Income statement, balance sheet & cash flow, fully linked |
| [Competitive Analysis](playbooks/financial-analysis/competitive-analysis.md) | Competitive landscape: positioning, deep-dives, who has the moat |
| [Audit Xls](playbooks/financial-analysis/audit-xls.md) | Audits a spreadsheet for formula errors & broken model logic |
| [Clean Data Xls](playbooks/financial-analysis/clean-data-xls.md) | Cleans messy spreadsheet data before analysis |
| [Deck Refresh](playbooks/financial-analysis/deck-refresh.md) | Swaps new numbers across an existing presentation |
| [IB Deck Check](playbooks/financial-analysis/ib-check-deck.md) | Banker-grade QC of a pitch deck: numbers, story, wording |

### 🏦 Investment Banking (9)

| Playbook | What it does for you |
|---|---|
| [Buyer List](playbooks/investment-banking/buyer-list.md) | Who could buy this company: strategic & financial buyers, ranked |
| [CIM Builder](playbooks/investment-banking/cim-builder.md) | Drafts the confidential memo used to sell a company |
| [Datapack Builder](playbooks/investment-banking/datapack-builder.md) | Builds a financial data pack from filings, CIMs & web data |
| [Deal Tracker](playbooks/investment-banking/deal-tracker.md) | Tracks live deals, deadlines & action items |
| [Merger Model](playbooks/investment-banking/merger-model.md) | Accretion/dilution: does this deal add or destroy EPS |
| [Pitch Deck](playbooks/investment-banking/pitch-deck.md) | Fills a pitch deck template with real data |
| [Process Letter](playbooks/investment-banking/process-letter.md) | Bid instructions & process letters for an M&A sale |
| [Strip Profile](playbooks/investment-banking/strip-profile.md) | One-page company profiles, the way they appear in pitch books |
| [Teaser](playbooks/investment-banking/teaser.md) | Anonymous one-page teaser to pitch a company to buyers |

### 💼 Private Equity (10)

| Playbook | What it does for you |
|---|---|
| [AI Readiness Scan](playbooks/private-equity/ai-readiness.md) | Where AI creates the most value across a portfolio |
| [Due Diligence Checklist](playbooks/private-equity/dd-checklist.md) | Full due-diligence checklist for any deal |
| [Due Diligence Meeting Prep](playbooks/private-equity/dd-meeting-prep.md) | The questions to ask management, experts & customers |
| [Deal Screening](playbooks/private-equity/deal-screening.md) | Pass/fail on an inbound deal in minutes |
| [Deal Sourcing](playbooks/private-equity/deal-sourcing.md) | Finds target companies & drafts founder outreach |
| [IC Memo](playbooks/private-equity/ic-memo.md) | Investment committee memo to approve a deal |
| [Portfolio Monitoring](playbooks/private-equity/portfolio-monitoring.md) | Tracks portfolio companies vs plan, flags problems early |
| [Returns Analysis](playbooks/private-equity/returns-analysis.md) | IRR & MOIC sensitivity tables |
| [Unit Economics](playbooks/private-equity/unit-economics.md) | LTV/CAC, cohorts, net retention, revenue quality |
| [Value Creation Plan](playbooks/private-equity/value-creation-plan.md) | How to grow EBITDA after buying a company: 100-day plan & KPIs |

### 🗂 Fund Operations (6)

| Playbook | What it does for you |
|---|---|
| [Accrual Schedule](playbooks/fund-admin/accrual-schedule.md) | Period-end accruals with support & draft entries |
| [Break Trace](playbooks/fund-admin/break-trace.md) | Traces a reconciliation break back to its source |
| [GL Reconciliation](playbooks/fund-admin/gl-recon.md) | Reconciles the ledger and classifies every break |
| [NAV Tie-Out](playbooks/fund-admin/nav-tieout.md) | Ties an investor statement to the fund's NAV |
| [Roll Forward](playbooks/fund-admin/roll-forward.md) | Balance-sheet roll-forward schedules |
| [Variance Commentary](playbooks/fund-admin/variance-commentary.md) | Explains every P&L & balance-sheet move over threshold |

### 🛂 KYC & Onboarding (2)

| Playbook | What it does for you |
|---|---|
| [KYC Document Parser](playbooks/operations/kyc-doc-parse.md) | Turns an onboarding packet into structured KYC fields |
| [KYC Rules Check](playbooks/operations/kyc-rules.md) | Runs KYC/AML rules and assigns a risk rating |

---

## ⚠️ Not financial advice

These playbooks produce research drafts, not recommendations. AI models can be wrong and can make up numbers: always check figures against the source. You are responsible for your own decisions.

## 📄 Credits & license

- Original work: [anthropics/financial-services](https://github.com/anthropics/financial-services) by Anthropic, licensed under [Apache 2.0](LICENSE).
- Changes in this repo: each skill was converted into a standalone prompt for any AI model (added a role, usage rules and a copy box; inlined reference files as appendices; removed Claude-specific tool instructions). 4 skills that only control Claude's file tools (pptx-author, xlsx-author, skill-creator, ppt-template-creator) were left out. See [NOTICE](NOTICE).
- Not affiliated with or endorsed by Anthropic.

---

**Part 1 of the Wall Street pack.** Next: hedge fund & quant playbooks.

Built by [@qwinsi0x](https://x.com/qwinsi0x). More drops like this on X. ⭐ Star the repo so you don't lose it.
