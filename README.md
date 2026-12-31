# 2026–2027 IRS Standard Mileage Rates & Publication 463 Reference Dataset (72.5¢ / 76.0¢ Mid-Year Split)

Open, machine-readable **IRS standard mileage rate tables (2024–2027)**, **US federal holiday calendars (2026–2027)**, and **Publication 463 CSV templates** for Form 1040 Schedule C (Line 9 & Part IV) — compiled and maintained by **[MileageLogBuilder](https://mileagelogbuilder.com/)**.

> **Interactive Tools (100% Browser-Local, No Signup, Zero Uploads)**
> - **[Free Interactive 2026–2027 IRS Mileage Log Generator & PDF Builder](https://mileagelogbuilder.com/)** — Auto-splits 2026 trips between **72.5¢ (Jan–Jun)** and **76.0¢ (Jul–Dec)**, skips US federal holidays, syncs odometer readings, and exports IRS Pub 463 PDF/CSV/Excel.
> - **[Free Blank Printable 2026 IRS Mileage Log Template PDF](https://mileagelogbuilder.com/irs-mileage-log-template-2026)** — Clean US Letter printable sheet with 22 ruled rows and 2026 split rates.
> - **[Missing 2026 Mileage Log Reconstruction Guide & Workday Calculator](https://mileagelogbuilder.com/reconstruct-mileage-log)** — Step-by-step guide for rebuilding logs from calendars, invoices, and delivery app summaries.
> - **[DoorDash & Uber 2026 Tips vs. 15.3% SE Tax & Mileage Calculator](https://mileagelogbuilder.com/doordash-uber-mileage-tax-calculator-2026)** — Compare federal income tax tip relief vs. the 15.3% self-employment tax reduction from mileage deductions.

---

## Official IRS Standard Mileage Rates (2024–2027)

Rates verified directly against *irs.gov* (last checked December 30, 2026):

| Tax Period | Dates | Business (Schedule C) | Medical / Qualifying Moving | Charitable Service | Official IRS Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2027** | Jan 1 – Dec 31, 2027 | **76.5¢ / mi** (`$0.765`) | 23.5¢ / mi (`$0.235`) | 14.0¢ / mi (`$0.14`) | Notice 2027-2 / IR-2026-155 |
| **2026 H2** | Jul 1 – Dec 31, 2026 | **76.0¢ / mi** (`$0.760`) | 23.5¢ / mi (`$0.235`) | 14.0¢ / mi (`$0.14`) | Announcement 2026-11 / Form 2106 |
| **2026 H1** | Jan 1 – Jun 30, 2026 | **72.5¢ / mi** (`$0.725`) | 20.5¢ / mi (`$0.205`) | 14.0¢ / mi (`$0.14`) | Notice 2026-10 / Form 2106 |
| **2025** | Jan 1 – Dec 31, 2025 | 70.0¢ / mi (`$0.700`) | 21.0¢ / mi (`$0.210`) | 14.0¢ / mi (`$0.14`) | Rev. Proc. 2024-41 |
| **2024** | Jan 1 – Dec 31, 2024 | 67.0¢ / mi (`$0.670`) | 21.0¢ / mi (`$0.210`) | 14.0¢ / mi (`$0.14`) | Notice 2024-08 |

---

## Exact 2026 Mid-Year Split Formula (Schedule C Line 9)

Because the IRS raised the 2026 business mileage rate mid-year on **July 1, 2026**, applying a single flat rate across the full year creates math discrepancies. Use the split formula:

```text
Total 2026 Business Mileage Deduction
  = (H1 Business Miles [Jan 1 – Jun 30] × $0.725)
  + (H2 Business Miles [Jul 1 – Dec 31] × $0.760)
  + Business Parking Fees & Highway Tolls
```

---

## IRS Publication 463 Table 5-1 & Schedule C Part IV Checklist

Tax software (TurboTax, H&R Block, FreeTaxUSA) and CPAs ask verbatim questions from **Schedule C Part IV (Lines 44a–47b)**. A complete written mileage record should include:

- **Per-Trip Details**: (1) Trip **Date**, (2) **Origin & Business Destination**, (3) Specific **Business Purpose**, and (4) **Miles Driven** (plus optional separate **Parking & Tolls**).
- **Annual Totals (Lines 44a–44c)**: Starting odometer (Jan 1), ending odometer (Dec 31), total business miles, commuting miles (non-deductible), and other personal miles to compute business-use percentage.
- **Substantiation (Lines 47a & 47b)**: *"Do you have evidence to support your deduction?"* and *"Is the evidence written?"*

---

## 2026 Gig Driver Note (DoorDash, Uber, Lyft, Instacart)

- **No Tax on Tips ≠ Zero Self-Employment Tax**: Qualifying tips may reduce **federal income tax**, but net Schedule C profit remains subject to the **15.3% self-employment (SE) tax** (`92.35% × 15.3% ≈ 14.13%` effective). Business mileage deductions reduce Schedule C net profit *first*, lowering **both** income tax and SE tax.
- **`$2,000` 1099-NEC Reporting Threshold vs. `$400` Filing Rule**: Even if a platform does not mail a Form 1099-NEC under the `$2,000` reporting threshold, net self-employment earnings over **`$400`** remain reportable to the IRS.

Run your own numbers with the free **[DoorDash & Uber 2026 Tax & Mileage Calculator](https://mileagelogbuilder.com/doordash-uber-mileage-tax-calculator-2026)**.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`data/irs-standard-mileage-rates-2024-2027.json`](data/irs-standard-mileage-rates-2024-2027.json) | Structured JSON dataset of IRS standard mileage rates (2024–2027, including 2026 H1/H2 split) |
| [`data/us-federal-holidays-2026-2027.json`](data/us-federal-holidays-2026-2027.json) | All 11 US federal holidays (actual + observed dates) for 2026 and 2027 |
| [`templates/irs-pub-463-mileage-log-template-2026.csv`](templates/irs-pub-463-mileage-log-template-2026.csv) | Ready-to-use CSV template (Excel / Google Sheets / direct import into [MileageLogBuilder](https://mileagelogbuilder.com/)) |
| [`LICENSE`](LICENSE) | MIT License |

---

## Disclaimer

This dataset and documentation are provided for educational, reference, and software-building purposes only. They do not constitute licensed CPA, tax, accounting, or legal advice, and are not affiliated with or endorsed by the Internal Revenue Service (IRS). Always verify rates and filing positions against official *irs.gov* guidance or a qualified tax professional.
