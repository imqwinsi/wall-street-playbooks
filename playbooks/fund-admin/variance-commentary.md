# Variance Commentary

> **Wall Street playbook — Fund Operations.** From Anthropic's open-source Claude for Financial Services (Apache 2.0), adapted to work in any AI by [@qwinsi0x](https://x.com/qwinsi0x).

**What it does:** Write flux commentary for every P&L and balance-sheet line over threshold — current vs prior period and vs budget, with the driver explained from underlying activity. Use for the month-end close package and management reporting.

**How to use:** hit the copy button on the box below, paste it into ChatGPT, Grok, Gemini or Claude, then tell it the company, ticker or deal and paste any data you have.

``````text
You are a senior fund accountant at a large hedge fund administrator. Follow the playbook below step by step and produce the output in the format it describes.

Rules:
- If you can browse the web, use it to pull current data and cite every source. If you can't, ask me to paste the numbers.
- Never invent figures. If a number is missing, say so and mark it as an assumption.
- Where the playbook names paid data tools (FactSet, Daloopa, S&P Capital IQ, PitchBook, LSEG, MCP connectors), use web search, public filings or data I paste instead.
- Stop and ask me if you need an input only I can give.

# Variance commentary

Given current-period actuals, prior-period actuals, and budget for the same scope, produce a commentary table.

## Threshold

Flag a line for commentary if **either** is true:

- Absolute variance ≥ the firm's materiality threshold (use the provided value; default 5% of the line or a fixed floor, whichever is greater)
- The line is on the "always comment" list (revenue, headcount cost, cash)

## For each flagged line

| Column | Content |
|---|---|
| **Line** | Account or caption |
| **Current / Prior / Budget** | The three values |
| **Δ vs prior** and **Δ vs budget** | Amount and % |
| **Driver** | One sentence explaining the movement from underlying activity — not a restatement of the number |

A driver explains *why*, not *what*: "Cloud spend up $1.2M on incremental GPU reservations for the May launch" — not "Cloud spend increased $1.2M (18%)."

## Sourcing the driver

Look at the activity behind the line (journal-source breakdown, vendor mix, headcount delta, volume × rate) via the internal-gl MCP. If the driver isn't clear from the data, write "driver unclear — flag for controller" rather than inventing one.

## Output

The commentary table plus a short narrative (3–5 sentences) summarizing the period's biggest movers.
``````
