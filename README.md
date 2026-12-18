# HSA/FSA Year-End Spending Guide

A substantive beginner manual for spending down HSA/FSA balances before the deadline. Plain-English eligible-expense lists, year-end checklist, documentation tips, common missed items, and 60-day rule explanations.

For account holders who forfeit unused funds or pay tax pros to advise. Today they cope by guessing, losing hundreds, or scrambling in March.

---

## Contents

| Document | Description |
|----------|-------------|
| [Introduction](docs/intro.md) | Overview, definitions, and how to use this guide |
| [Eligible Expense Lists](docs/eligible-expenses.md) | 100+ specific items organized by category |
| [Year-End Checklist](docs/year-end-checklist.md) | 60-minute weekend action plan with printable version |
| [The 60-Day Rule](docs/sixty-day-rule.md) | HSA reimbursement timing explained with strategies |
| [Common Missed Items](docs/common-missed-items.md) | What people forget until March with audit checklist |
| [Documentation Tips](docs/documentation-tips.md) | 30-second receipt system that survives an audit |

Also available as a static HTML site (open `index.html` in any browser).

---

## Usage

### View the Guide Locally (HTML Site)

```bash
# Open the static HTML site in your browser
open index.html
# Or on Linux:
xdg-open index.html
# Or on Windows:
start index.html
```

Then navigate using the header links on each page.

### Read the Markdown Source

```bash
# View any document in terminal
cat docs/intro.md
cat docs/eligible-expenses.md
cat docs/year-end-checklist.md
cat docs/sixty-day-rule.md
cat docs/common-missed-items.md
cat docs/documentation-tips.md
```

### Print the Year-End Checklist

```bash
# Option 1: Open in browser and print
open docs/year-end-checklist.html
# Then press Cmd+P (Mac) or Ctrl+P (Linux/Windows)

# Option 2: Convert to PDF with pandoc (if installed)
pandoc docs/year-end-checklist.md -o checklist.pdf
```

### Quick Search for Eligible Expenses

```bash
# Search all docs for a specific item
grep -i "contact" docs/*.md
grep -i "dental" docs/*.md
grep -i "therapy" docs/*.md
grep -i "blood pressure" docs/*.md
grep -i "mileage" docs/*.md
```

### Set Up Your Receipt Tracking System

```bash
# Create the digital receipt folder structure
mkdir -p ~/HSA_FSA_Receipts/2025

# Create a starter tracking CSV
cat > ~/HSA_FSA_Receipts/tracking.csv << 'EOF'
Date,Merchant,Item,Amount,Category,HSA/FSA?,Reimb. Date,Notes
EOF
```

### Run a Monthly Receipt Audit (10 minutes)

```bash
# Set a recurring calendar event: "HSA Receipt Audit — 10 min" on the 1st of each month
# Then:
# 1. Open ~/HSA_FSA_Receipts/2025/ and verify all files match tracking.csv
# 2. Open tracking.csv and check for any Day-45 alerts (60-day deadline warnings)
# 3. Scan for any missing receipts and add them
# 4. Verify cloud backup sync completed
```

---

## Quick Start: 60-Minute Weekend Plan

1. **Check your balance** — Log into your HSA/FSA portal
2. **Run the checklist** — Open `docs/year-end-checklist.html` and complete Phases 1–6
3. **Buy what's missing** — Use the high-priority list from Phase 3
4. **Document instantly** — Photo → rename `YYYY-MM-DD_Merchant_Item_Amount.jpg` → save to `~/HSA_FSA_Receipts/`
5. **Submit claims** — Within 60 days (HSA) or run-out period (FSA)
6. **Set November 1 reminder** — "Start HSA/FSA planning for next year"

---

## Key Features

- **Plain English** — No tax jargon, no condescension
- **Checklist-first** — Printable, actionable, completable in one sitting
- **100+ specific items** — Organized by category with prices and qualification notes
- **60-day rule mastery** — Including the "Let It Grow" multi-year strategy
- **Audit-proof documentation** — 30-second photo + rename + folder system
- **Common missed items** — The "oh, that counts?!" discoveries people make in March
- **Real examples** — Nurse, teacher, engineer scenarios with dollar amounts

---

## Target Audience

- HSA/FSA account holders with unused balances facing year-end deadlines
- Anyone who's paid a tax professional $200+ just to learn what qualifies
- Busy professionals who need a one-weekend system
- First-time HSA/FSA users who want to avoid forfeiting funds

---

## Project Structure

```
hsa-fsa-year-end-spending-guide/
├── LICENSE
├── README.md
├── index.html              # Static HTML landing page
└── docs/
    ├── intro.html
    ├── intro.md
    ├── eligible-expenses.html
    ├── eligible-expenses.md
    ├── year-end-checklist.html
    ├── year-end-checklist.md
    ├── sixty-day-rule.html
    ├── sixty-day-rule.md
    ├── common-missed-items.html
    ├── common-missed-items.md
    ├── documentation-tips.html
    └── documentation-tips.md
```

---

## Credits

**Author**: Dylan Asdale, RN → AI Author, Founder of Asdale Dynamics, LLC  
**Published**: 2026 by Asdale Dynamics, LLC (Indiana)  
**Website**: [dylanasdale.github.io](https://dylanasdale.github.io)

---

## License

MIT License — see [LICENSE](LICENSE)

Copyright (c) 2026 Asdale Dynamics, LLC

---

## Disclaimer

This guide provides educational information about HSA/FSA eligible expenses based on IRS guidelines. It is **not tax, legal, or medical advice**. Rules change. Your specific plan may have additional restrictions. Always verify with your plan administrator or a qualified tax professional for your situation.