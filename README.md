# Mutual Fund Portfolio Overlap Analyser

Quantifies stock-level overlap between mutual fund portfolios using ISIN-based
holdings matching. Applied to HDFC Large Cap Fund, HDFC Small Cap Fund, and
Mirae Asset Flexi Cap Fund (May 2026 factsheets), confirming **39.8% overlap**
between HDFC Large Cap and Mirae Flexi Cap despite the funds having different
stated mandates.

## Why this matters

Flexi Cap and Large Cap funds are marketed as differentiated exposure, but
mandate labels don't guarantee distinct holdings. An investor paying two
expense ratios for what is functionally ~40% the same portfolio is paying for
diversification they don't have. This tool makes that overlap measurable
instead of assumed.

## Live Dashboard

[INSERT LINK HERE — only after confirming 0 data-source alerts in Tableau
and independently verifying in an incognito browser that Top Holdings and
Position Sizing Comparison show the same 20 companies]

## Data Sources

- HDFC Large Cap Fund — monthly portfolio disclosure, HDFC AMC, 31 May 2026
- HDFC Small Cap Fund — monthly portfolio disclosure, HDFC AMC, 31 May 2026
- Mirae Asset Flexi Cap Fund — monthly portfolio disclosure, Mirae Asset AMC, May 2026

All three are publicly disclosed factsheets. No proprietary or paywalled data used.

## Method

1. **Extraction** — Parsed raw AMC-published Excel factsheets. Each AMC uses
   a different layout (header row offset, column order), so extraction logic
   is fund-specific rather than generic.
2. **Validation** — Filtered to rows with valid ISINs (`INE`-prefixed) to
   exclude section headers, subtotal rows, and non-equity instruments (cash,
   debt, derivatives) that appear interleaved in the raw files.
3. **Matching** — Joined fund pairs on ISIN, the unique global identifier for
   a security, rather than company name (which varies in formatting across
   AMC filings — e.g. "Ltd." vs "Limited" vs "Ltd").
4. **Overlap metric** — For each shared stock, overlap weight =
   `min(weight_in_fund_A, weight_in_fund_B)`. The smaller of the two weights
   is the portion of NAV that is genuinely duplicated — if Fund A holds a
   stock at 5% and Fund B holds it at 2%, only 2% of each portfolio's value
   is "the same bet twice"; the other 3% in Fund A is still differentiated
   exposure.
5. **Aggregation** — Summed overlap weights per fund pair for a single
   headline overlap percentage.

## Results

| Fund Pair | Common Stocks | Overlap % |
|---|---|---|
| HDFC Large Cap vs Mirae Flexi Cap | 27 | 39.8% |
| HDFC Small Cap vs Mirae Flexi Cap | 3 | 1.9% |
| HDFC Large Cap vs HDFC Small Cap | 1 | 1.3% |

Top contributors to the Large Cap–Flexi Cap overlap: HDFC Bank and ICICI Bank
alone account for roughly a quarter of the total overlap weight — both funds
are running near-identical top-line financial sector bets.

## Tech Stack

- **Python** (Pandas) — extraction, cleaning, ISIN matching, overlap calculation
- **AMFI / AMC factsheets** — data source
- **Tableau Public** — dashboard and visualization layer

## Repository Structure

```
mutual-fund-overlap-analyser/
├── README.md
├── notebook.ipynb
├── requirements.txt
├── data/
│   └── (sample cleaned CSVs — raw AMC files not redistributed, see below)
└── dashboard/
    └── MutualFunds.twb
```

## Running Locally

1. Clone the repo and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Download current-month factsheets directly from HDFC AMC and Mirae Asset
   AMC's official portfolio disclosure pages (not redistributed here — AMC
   factsheet formats change without notice, so always pull the current file
   rather than relying on a stale copy).
3. Open `notebook.ipynb`. **Before running**, verify the header-row offset
   for each fund matches your downloaded file — this notebook was built
   against May 2026 layouts (`iloc[8:]` for Mirae, `iloc[5:]` for HDFC
   funds). Print `df.iloc[0:12]` for any new file before trusting the
   existing offsets.
4. Run all cells. Outputs three CSVs used by the Tableau workbook.

## Known Limitations

- **Hardcoded column positions** — extraction relies on fixed column indices
  per AMC template. This breaks silently (wrong data, not an error) if an
  AMC changes their factsheet layout. No schema-validation guardrail is
  currently implemented.
- **No automated refresh** — this is a point-in-time snapshot (May 2026).
  Re-running for a new month requires manually re-downloading factsheets and
  verifying row offsets haven't shifted.
- **Two-fund overlap only per pair** — does not currently support N-way
  overlap across more than two funds simultaneously.
- **Cash/debt allocation excluded** — overlap is computed on equity holdings
  only; a fund's non-equity allocation (typically 2–10% of NAV) is not
  factored into the overlap percentage.

## License

Data used is publicly disclosed regulatory filing information. Code is
available for reference; not intended as investment advice.
