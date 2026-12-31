# Data Quality Studio

A browser-based **data profiling, validation and cleansing tool** for SAP Vendor Master data and any other Excel/CSV dataset. It is a single HTML file and runs entirely in the browser, with no installation, server or login.

**🔗 Live demo:** https://aditya-kapse.github.io/Data-Quality-Studio/

**📘 Full SOP (step-by-step guide with screenshots):** [[SOP.pdf]
](https://aditya-kapse.github.io/Data-Quality-Studio/SOP.pdf)
---

## Overview

Vendor master cleansing usually means pulling several SAP tables, joining them in Excel and checking every field by hand against governance rules. Data Quality Studio automates that workflow:

1. Upload the SAP extracts (**LFA1, ADRC, ADR6, LFB1**). Each file is recognised automatically.
2. The reports are combined into **one row per vendor**.
3. Every field is validated against the vendor-master governance rules.
4. You get a **quality report/dashboard**, a **working-format Excel sheet** with *Final / To Update* values, an issue list and a duplicate check.

A second mode, **Other Datasets**, cleans and profiles any Excel/CSV file with **Auto** or fully configurable **Advanced** rules.

---

## Key Features

### Vendor Master
- **Multi-report merge:** LFA1 + ADRC (via ADRNR/ADDRNUMBER) + ADR6 (default email) + LFB1 (company codes, INTAD). Join keys and the company-code filter are configurable.
- **Automatic report detection:** each file is identified from its file name and column headers and can be reassigned manually.
- **Field-level validation rules:**

| Field group | Rule |
|---|---|
| Counterparty / CDD ID | 10 digits, or an approved exemption code (CDDX000001–7, CDDB000001), highlighted |
| Name (NAME1–4) | UPPERCASE, no punctuation except the allowed legal list, max 35 characters |
| Tax / VAT (STCD1–6, STCEG) | UPPERCASE, no spaces, country-specific VAT format check |
| DUNS (KRAUS) | 9 digits (leading zeros lost in Excel are restored) |
| Phone (TELF1/2) | Digits only, no "+" or country code, length per country; leading 0 adjusted only when needed |
| Email (General / Remittance) | lowercase, no special characters, valid format; blank Remittance Email is filled from General Email |
| Street / City | Proper Case |
| Postal code | Country format check (e.g. AE 999999, SN 99999), with optional **online verification** |
| Country | 2-letter ISO code |

- **Status per field group:** *Existing data good in system* · *To update in system* · *Missing*.
- **Exclude any field group** (e.g. Tax) from the analysis and the report.
- **Duplicate detection:** same name + country, tax/VAT number, DUNS, CDD ID, email, phone or address.
- **Remembers your settings** between sessions, with a **Same as last time** option.

### Other Datasets
- **Auto mode:** detects column types (text, number, date, email, phone, ID) and cleans them automatically.
- **Advanced mode:** per-column rules for null handling, case, special characters, max length, trimming, spelling unification, unique keys and outliers.
- Exact-duplicate and key-duplicate detection, column profiling and a change log.

### Reports & Outputs
- An interactive **quality dashboard**: readiness score, field health, issue matrix, completeness, country analysis, vendors needing the most work and an action plan.
- **Excel export:** Working Format (56 columns, colour-coded), Summary, Issues, Duplicates, Top Vendors To Fix, Combined Data and Rules Applied.
- **Print / Save as PDF** and a **standalone HTML report**.

---

## Impact

- Replaces manual multi-table Excel lookups and field-by-field checks with a single guided workflow.
- Produces a consistent, rule-based working sheet that is ready for SAP updates and supplier outreach.
- Scales to thousands of vendor records in the browser.

---

## Getting Started

### Use online
Open the live demo: **https://aditya-kapse.github.io/Data-Quality-Studio/**

### Use offline
1. Download or clone this repository.
2. Open `index.html` in Microsoft Edge or Google Chrome.

### Try with sample data
Download the sample files from the [`docs`](docs) folder and upload them in the tool, or select **Try sample reports** / **Try sample data** inside the tool.

| File | Purpose |
|---|---|
| `sample_LFA1.xlsx` | Vendor general data |
| `sample_ADRC.xlsx` | Addresses |
| `sample_ADR6.xlsx` | Email addresses |
| `sample_LFB1.xlsx` | Company code data |
| `sample_generic_dataset.csv` | Example for the Other Datasets mode |

---

## Workflow

**Vendor Master:** Upload reports → Combined sheet → Rules → File summary → Quality report → Working format → Issues → Duplicates

**Other Datasets:** Upload → Rules (Auto / Advanced) → File summary → Quality report → Cleaned data → Issues → Duplicates → Column profile

See the [[SOP.pdf]
](https://aditya-kapse.github.io/Data-Quality-Studio/SOP.pdf) for detailed instructions with screenshots.

---

## Data Privacy

- All processing happens **locally in your browser**. Files are never uploaded to any server.
- The only exception is the optional **online postal-code verification**. When it is switched on, street, city and country values are sent to public lookup services (ArcGIS, Zippopotam.us, Open-Meteo, OpenStreetMap Nominatim). Leave it off for confidential data, or check your organisation's policy first.

---

## Tech Stack

- HTML, CSS and vanilla JavaScript in a single self-contained file
- JSZip (embedded) for reading and writing Excel files
- No backend, no external dependencies at runtime

---

## Repository Structure

```
├── index.html          # The application
├── README.md
├── SOP.pdf             # Standard Operating Procedure with screenshots
└── docs/               # Sample SAP extracts and a generic dataset
    ├── sample_LFA1.xlsx
    ├── sample_ADRC.xlsx
    ├── sample_ADR6.xlsx
    ├── sample_LFB1.xlsx
    └── sample_generic_dataset.csv
```

---

## Author

**Aditya Kapse**, Data Cleansing / Vendor Master Data
