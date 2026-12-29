# Congressional-Trading-Market-Outperformance

## Question

Do members of the U.S. Congress pick stocks better than the market? This project cleans hand-typed congressional trade disclosures and measures whether disclosed trades earn abnormal returns after the trade date.

## Data

- **Congressional trade disclosures** (`congress_trades.rds`) — 76,808 reported transactions, one row per reported trade, covering the Senate and House. Columns include member identity, party/state, ticker symbol, asset type, transaction type (purchase/sale/exchange), reported dollar range (`amount`, `amountMin`, `amountMax`), transaction date, disclosure date, and account owner.
- **Daily stock prices** (`stock_prices.rds`) — about 10.9 million rows of daily open/high/low/close/volume from January 2012 to 12 November 2026, adjusted for splits but not dividends. Includes index ETFs such as SPY.

These files come from the course Moodle page and are **not** uploaded to this repository. Only code, outputs, and charts are included.

## Data Cleaning

1. **Missing values** — `symbol` missing for 8,834 rows, overwhelmingly non-equity instruments (Treasuries, corporate/municipal bonds, money-market funds, structured notes, private LLC interests, indices). These have no exchange ticker and no daily close, so they are dropped for a stock-return study.
2. **Trade side** — `Purchase` mapped to Buy; `Sale`, `Sale (Full)`, `Sale (Partial)` mapped to Sell; `Exchange` and `receive` set to NA because neither carries a clean buy-or-sell signal.
3. **Dollar amount** — brackets are log-uniformly distributed, so the geometric mean of `amountMin` and `amountMax` is used as `amountEst`; open-ended top bracket uses the lower bound; exact numeric entries use the stated value.
4. **Dates** — dropped rows where `disclosureDate < transactionDate` (30 rows), `transactionDate > 2026-11-12` (1 row), `disclosureDate > 2026-11-12` (0 rows), and disclosure lag > 1,000 days (363 rows). Clean sample: 76,415 rows.

## Method

1. Match each clean trade to the stock's daily price series on and after the transaction date.
2. Compute abnormal returns relative to a market benchmark (e.g., SPY or CRSP market return) over short post-trade windows.
3. Compare buy vs. sell trades and aggregate by member, chamber, and party.
4. Check whether the most active traders and largest-dollar traders differ, and whether trades are held in the member's own account or a spouse/dependent account.

## Main Findings

- After cleaning, the two "top 10" lists differ: frequency leaders (Ro Khanna, Michael McCaul) are not the same as dollar-volume leaders (Michael McCaul, Suzan DelBene, Darrell Issa).
- Ownership matters: many of the most active traders' trades are in **spouse** or **joint** accounts rather than the member's own account, which changes how the list should be read.

## Files

- `congressional-trading.pdf` — full analysis report (PDF)
- `README.md` — this file

## Note

The original analysis was completed in RStudio. This repository provides the PDF report and summary. The `.Rmd` source file is not included.
