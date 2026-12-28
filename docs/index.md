# US 50-State Auto Total-Loss & Diminished Value Rules Dataset (v2026.12)

Structured tabular dataset of US state auto total-loss statutory thresholds, sales-tax reimbursement rules, and diminished value filing windows across all 50 states and the District of Columbia (51 jurisdictions).

- Canonical dataset hub: [https://vinspecaudit.com/guides/2026-total-loss-and-diminished-value-underpayment-study](https://vinspecaudit.com/guides/2026-total-loss-and-diminished-value-underpayment-study)
- Direct CSV source: [https://vinspecaudit.com/data/us-50-state-total-loss-sales-tax-and-dv-rules.csv](https://vinspecaudit.com/data/us-50-state-total-loss-sales-tax-and-dv-rules.csv)
- License: CC-BY-4.0
- Last verified: 2026-12-28

## Data Dictionary (`data/us-50-state-total-loss-sales-tax-and-dv-rules.csv`)

| Column | Type | Description |
|---|---|---|
| `state_code` | string | Two-letter USPS state/territory abbreviation (51 rows). |
| `state_name` | string | Full state or district name. |
| `tl_threshold_label` | string | Statutory percentage threshold (e.g., 75%) or Total Loss Formula (TLF). |
| `tl_citation` | string | Primary state statute or insurance regulation code. |
| `sales_tax_reimbursable` | string | Summary of state sales-tax reimbursement requirement on total losses. |
| `dv_statute_of_limitations_years` | number | Statutory filing window in years for third-party property damage / diminished value claims. |

## Files

- `data/us-50-state-total-loss-sales-tax-and-dv-rules.csv` — 51-row UTF-8 CSV table.
- `methodology.pdf` — Data compilation notes and canonical reference links.
- `CITATION.cff` — Machine-readable citation metadata.

## Changelog

- **2026.12 (2026-12-28):** Initial public archival release (51 jurisdictions).
