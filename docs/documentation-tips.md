# Documentation Tips: 30-Second Receipt System

## The System That Survives an Audit (And Keeps Your Sanity)

**The problem**: You buy eligible items with your HSA/FSA card or personal card. Then 8 months later, tax time rolls around, you can't find the receipts, and panic sets in. **This system takes 30 seconds per purchase and eliminates that stress.**

---

## The 30-Second Rule

**Immediately after every HSA/FSA purchase**, do these 3 things in order:

1. **Snap a photo of the receipt** — before you leave the store or close the browser tab
2. **Rename the file** — standardized format, 3 seconds flat
3. **Save to your folder** — one digital location

**Total**: 30 seconds. No exceptions.

---

## Step 1: The Receipt Photo

### What to Capture

| Required Element | How to Capture |
|------------------|----------------|
| **Store name** | Make sure it's visible, not cut off |
| **Date** | Must be readable |
| **Itemized list** | Whole receipt; at minimum, the item description |
| **Total amount** | Visible |
| **Payment method** | Optional but helpful: "HSA card," "personal card" |

### Best Practices

- **Phone camera, top-down** — flat, even light
- **Include hand** if needed for scale (don't obscure info)
- **If digital receipt** → save the .PDF or email, same naming convention
- **Multiple items on one receipt** → crop photo to just that item if it's long, OR photo the whole thing
- **No receipt?** → Write info on paper immediately: date, merchant, amount, item. Then photo that paper.

### What to Do With Video Receipts

Some Amazon/online orders show a "receipt" page. **Same rules apply:**
- Screenshot the complete order summary
- Save with same naming convention

---

## Step 2: The Filename Standard

**Format**: `YYYY-MM-DD_Merchant_Item_Amount.jpg`

| Field | Example | What to Put |
|-------|---------|-------------|
| **YYYY** | `2025` | 4-digit year |
| **MM** | `12` | 2-digit month |
| **DD** | `15` | 2-digit day |
| **_Merchant** | `CVS` or `Amazon` | First few words |
| **_Item** | `ContactSolution` or `Thermometer` | Main item, underscore-separated if multi-word |
| **_Amount** | `45.99` | Without dollar sign |
| **_jpg** | `.jpg` or `.pdf` | File extension |

### Examples

| What You Bought | Filename |
|-----------------|----------|
| Contact lens solution $45.99 at CVS on Dec 15, 2025 | `2025-12-15_CVS_ContactSolution_45.99.jpg` |
| Dentist cleaning $120.00 on Jan 3, 2025 | `2025-01-03_Dentist_Cleaning_120.00.pdf` |
| Amazon thermometer $22.50 on Nov 10, 2025 | `2025-11-10_Amazon_Thermometer_22.50.jpg` |
| Blood pressure monitor $67.88 on Oct 22, 2025 | `2025-10-22_HomeDep_BloodPressureMonitor_67.88.jpg` |

### Pro Tips

- **If multiple items**: Put the primary eligible item first
  - *Receipt*: "CVS - Contact solution $18 + Thermometer $22 + Bandages $8"
  - *Filename*: `2025-12-15_CVS_ContactSolution_18.00.jpg` (or crop to just the solution)
- **No clear item name**: Use the merchant name + "receipt"
  - `2025-12-15_CVS_Receipt_45.99.jpg`
- **Include currency**: Always use `.00` format for consistency
- **Special characters**: Only underscore `_`, dash `-`, dot `.`, numbers, letters
- **Case**: Doesn't matter, but lowercase is easiest

---

## Step 3: The Digital Folder

### Folder Structure

```
~/HSA_FSA_Receipts/
├── 2025/
│   ├── 2025-01-01_to_2025-01-31/
│   │   ├── 2025-01-03_Dentist_Cleaning_120.00.pdf
│   │   └── 2025-01-15_CVS_ContactSolution_18.00.jpg
│   ├── 2025-02_01_to_2025-02-28/
│   └── 2025-03_01_to_2025-03-31/
├── 2024/
│   └── same structure
└── tracking.csv  ← your reimbursement log (from the year-end checklist)
```

### Quick Setup (30 seconds total)

```bash
# Create folder structure
mkdir -p ~/HSA_FSA_Receipts/2025
# Then each time you buy something:
# 1. Photo receipt
# 2. Rename as YYYY-MM-DD_Merchant_Item_Amount.jpg
# 3. cp to ~/HSA_FSA_Receipts/2025/
```

### Cloud Backup (Optional but Recommended)

- **Dropbox/Google Drive/iCloud**: Sync the folder
- **One copy on phone**, **one copy in cloud**
- **Never lose receipts again**

---

## Step 4: The Tracking Log (Your Reimbursement Dashboard)

Create (or use) a simple spreadsheet with these columns:

| Date | Merchant | Item | Amount | Category | HSA/FSA? | Reimb. Date | Notes |
|------|----------|------|--------|----------|----------|-------------|-------|
| 2025-12-15 | CVS | Contact solution | 45.99 | Vision | HSA | 2025-12-20 | 60-day deadline: 2026-02-13 |
| 2025-01-03 | Dentist | Cleaning | 120.00 | Dental | HSA | 2025-01-08 | Submitted via portal |

### Spreadsheet Setup (Google Sheets or Excel)

```csv
Date,Merchant,Item,Amount,Category,HSA/FSA?,Reimb. Date,Notes
```

**Sort by**: Date (newest first) or Amount (biggest first) or Category.

### Tracking Log Columns

| Column | What to Put |
|--------|-------------|
| **Date** | Date of purchase |
| **Merchant** | Store/provider name |
| **Item** | Main eligible item |
| **Amount** | Dollar amount |
| **Category** | Medical/Dental/Vision/Transportation/etc |
| **HSA/FSA?** | Which account (or "Both") |
| **Reimb. Date** | Date you submitted/received reimbursement (leave blank if pending) |
| **Notes** | Anything: "LMN attached," "60-day deadline: 2026-xx-xx," "Gift for dad" |

### Benefits of the Log

- **Never miss the 60-day window** — see all deadlines at a glance
- **Track total spent vs. balance** — know how much you've reimbursed
- **Audit trail** — if IRS asks, you have a map
- **Tax time** — one file, everything there
- **Spotting patterns** — "I always forget thermometers, buy 2 next year"

---

## When to Reimburse (The 60-Day Check)

**Every month**, check your tracking log for expenses within 10 days of the 60-day deadline:

| Expense Date | 60-Day Deadline | Calendar Reminder Should Fire On |
|--------------|-----------------|----------------------------------|
| 2025-12-15 | 2026-02-13 | 2026-01-29 (Day 45) |
| 2025-11-01 | 2026-01-01 | 2025-12-17 (Day 45) |
| 2025-10-20 | 2026-12-18 | Wait, that's wrong — 60 days from Oct 20 is Dec 19 |

**Quick math**: Add 60 days to each expense date in your log. Set calendar reminders 15 days before the deadline (the "Day 45" alert gives you time to submit).

---

## Handling Lost or Faded Receipts

### Scenario 1: Digital receipt, can't find it
1. Check email (most retailers email receipts)
2. Check credit card/bank statements (has date/amount)
3. Contact retailer — most can reprint with last 4 digits of card + date

### Scenario 2: Paper receipt, faded
1. **This is why we go digital!**
2. If you have the photo but it's faint: enhance in phone editor (increase contrast)
3. If no photo: reconstruct from memory + bank statement
4. **Going forward**: Photo within 30 seconds. Always.

### Scenario 3: Retailer won't reprint
1. Use credit card statement as backup
2. Note in your log: "Reconstructed from bank stmt, 2025-12-15, CVS, $45.99"
3. For HSA audit purposes: **reconstructed receipts are acceptable if reasonable**

---

## Audit-Proofing Your System

The IRS may ask for receipts up to **3 years after you file** (6 years if they suspect underreporting). Follow these:

### 1. Digital + Physical Backup
- Photo → save digitally → also print once and file in accordion folder
- Or: photo → save to cloud → print to "HSA Receipts 2025" folder

### 2. Organized Naming = Faster Audit
If IRS asks: "Show receipt for $45.99 on Dec 15, 2025":
- You: "Folder ~/HSA_FSA_Receipts/2025/, file `2025-12-15_CVS_ContactSolution_45.99.jpg`"
- VS. - Searching 12 months of credit card statements

### 3. The Tracking Log is Your Map
If IRS asks: "How much HSA reimbursement did you take this year?":
- You: "Open tracking.csv → Filter by Year = 2025 → Total = $2,847"
- VS. - Reconstructing from memory

### 3. Keep Receipts 7 Years
- Minimum: 3 years after filing
- Better: 7 years (IRS statute of limitations)
- Best: Keep until HSA is depleted + 7 years

---

## Monthly Maintenance (10 Minutes)

Set a recurring calendar event: **"HSA Receipt Audit — 10 min"** on the 1st of each month.

| Task | Time | How |
|------|------|-----|
| Review last month's receipts | 3 min | Open folder, verify all files match tracking log |
| Check 60-day deadlines | 3 min | Open tracking log, note any Day-45 alerts |
| Add any missing receipts | 2 min | Scan old receipts, add to folder + log |
| Backup to cloud | 2 min | Verify sync worked |

**Total**: 10 minutes / month. **Peace of mind**: year-round.

---

## Special Cases

### HSA Provider Auto-Submits
Some HSA banks auto-import transactions from your HSA debit card.
- Still photo the receipt — the auto-import may miss items or mis-categorize
- Use tracking log to reconcile

### FSA with Run-Out Period
FSA claims must be submitted by the run-out period (usually March 31 for prior plan year).
- Tracking log is **critical** — deadlines are firm
- Set calendar for March 15: "Final FSA claim deadline"

### Family Members' Expenses
- Spouse/dependent expenses count
- **Filename**: Include name if helpful
  - `2025-12-15_CVS_ContactSolution_45.99_Spouse.jpg`
- Keep notes: "For: spouse, [name]"

### Reimbursement to Someone Else
- Can reimburse spouse/dependent directly from HSA
- Track in log: "Reimb. to: Jane Asdale"
- Keep documentation of who paid originally

---

## Templates

### Email Template to Doctors for LMN

```
Subject: Letter of Medical Necessity — [Patient Name]

Dear [HSA/FSA Administrator],

This letter confirms that [Patient Full Name] has a medical need for 
[Item/Service] as treatment for [Diagnosis/Condition].

The expense is primarily for the diagnosis, cure, mitigation, treatment, 
or prevention of the above condition, as outlined in IRS Publication 502.

Please accept this as documentation for HSA/FSA reimbursement.

Sincerely,
[Doctor Name, MD]
[License Number]
[Practice Name]
[Phone]
[Email]
```

### Receipt Photo Checklist (keep in wallet)

```
☐ Store name visible
☐ Date visible
☐ Item description visible
☐ Total amount visible
☐ Payment method noted
☐ Photo taken — saved to: ~/HSA_FSA_Receipts/YYYY/
☐ Filename: YYYY-MM-DD_Merchant_Item_Amount.jpg
☐ Added to tracking.csv
```

---

## Key Takeaways

- **30 seconds flat**: photo → rename → save folder
- **Format**: `YYYY-MM-DD_Merchant_Item_Amount.jpg`
- **Folder**: `~/HSA_FSA_Receipts/YYYY/`
- **Log**: tracking.csv with Date, Merchant, Item, Amount, Category, HSA/FSA?, Reimb. Date, Notes
- **Monthly 10-min audit**: catches missed deadlines, verifies backup
- **Audit-proof**: organized naming + log = fast response if IRS asks
- **Never lose a receipt again**: digital + cloud backup

---

## Further Reading

- [Year-End Checklist](year-end-checklist.md) — Complete weekend plan
- [The 60-Day Rule](sixty-day-rule.md) — Reimbursement timing
- [Common Missed Items](common-missed-items.md) — Things people forget
- [Eligible Expense Lists](eligible-expenses.md) — What you can claim