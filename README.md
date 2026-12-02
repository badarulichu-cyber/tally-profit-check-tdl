# Profit Check TDL for TallyPrime

**Version 1.0 (December 2026)**
**Credit: badarulichu (badarulichu@gmail.com)**

A short version of this guide is also inside Tally:
**Gateway of Tally → Profit Check Reports → About / Help**.

## Download

- **[Download ZIP (TDL + guide)](https://github.com/badarulichu-cyber/tally-profit-check-tdl/archive/refs/heads/main.zip)**: unzip it and use `ProfitCheck.tdl`.
- **[Latest release (v1.0)](https://github.com/badarulichu-cyber/tally-profit-check-tdl/releases/latest)**: the same files, by version.
- **[Download ProfitCheck.tdl](https://github.com/badarulichu-cyber/tally-profit-check-tdl/releases/latest/download/ProfitCheck.tdl)**: just the TDL file, downloads directly.

Then follow **2. Install** below.

`ProfitCheck.tdl` adds a menu to TallyPrime that finds the entry mistakes
that make **Day Book profit** and **P&L Gross Profit** show different numbers,
and helps you fix them.

---

## 1. Why the two profits are different

Tally values stock at **average cost** (Avg Cost method).

- **Day Book (F7 Show Profit)** works out profit on the day of the sale, using
  the cost Tally knows *on that day*.
- **P&L Gross Profit** uses the average cost of the *whole period*,
  including purchases entered later.

So when you **sell a phone today but enter its purchase on a later date**,
on the sale day Tally has no stock and no cost for that phone. The Day Book
shows a wrong profit for that sale, and the stock goes **below zero**.
When the purchase is entered later, the P&L picks up the cost and gives a
different figure.

Other mistakes that also make profit wrong:

| Mistake | What happens |
|---|---|
| Phone sold under a different item name than it was bought (e.g. bought as `IPHONE 14 PRO 256GB [ESIM]`, sold as `IPHONE 14 PRO 256GB`) | One item goes negative, the other shows stock that is not on the shelf |
| Return or trade-in typed as a **minus line** inside a Sales voucher | Sales are understated and the returned phone gets no proper cost |
| Wrong rate typed (missing zero, wrong item) | Sale shows below cost, profit drops |
| Item line with no amount | Phone leaves stock with no sale value |

---

## 2. Install

1. Keep `ProfitCheck.tdl` in this folder:
   `C:\TallyTDL\` (any folder you like)
2. In TallyPrime: **F1 Help → TDLs & AddOns → F4 Manage Local TDLs**.
3. *Load selected TDL files on startup* = **Yes**.
4. On an empty row, choose **Specify Path**, type the folder where you saved the file, pick
   `ProfitCheck.tdl`, Load = **Yes**, then **Ctrl+A**.
5. Status must say **Loaded**. A new item **Profit Check Reports** appears at
   the bottom of Gateway of Tally.

To remove it: same screen, set Load TDL = **No** for ProfitCheck.tdl.

> **Two Tally windows open?** Each window saves its own TDL list to
> `tally.ini` when it closes. If one window was opened before ProfitCheck
> was added, closing it removes ProfitCheck from the list. Open only one
> Tally window, or add the TDL again (steps above).

---

## 3. The reports

**Gateway of Tally → Profit Check Reports**

Each report shows its period on the top line. Press **F2** inside any report to change the From / To dates; the report refreshes at once. Changing it here does not change the Gateway period.

### 3.1 Item Problem Summary
One line per item that has a problem.

| Column | Meaning |
|---|---|
| Opening / Closing | Stock qty at start and end of the period |
| Purch Qty / Avg Cost / 1st Purch | Total bought, average purchase rate, first purchase date |
| Sale Qty / Avg Sale / 1st Sale | Total sold, average sale rate, first sale date |
| Problem | `NEGATIVE OPENING`, `NEGATIVE CLOSING`, `SOLD BEFORE FIRST PURCHASE`, `SOLD WITHOUT PURCHASE`, `AVG SALE BELOW AVG COST` |

Use this first to see **which items** are wrong.

### 3.2 Sold Before Purchase  ← main reason for profit difference
Every sale line where the item's stock was **below zero at the end of the
sale date**, which means the purchase was entered on a later date or under
another item name.

Columns: Date, Vch Type, Vch No, Party, Item, Sold, Rate, **Stock that day**
(negative), What to fix.

### 3.3 Sales Below Cost
Every sale line where the sale rate is lower than Tally's average cost on
that day. Shows the **Loss** per line. Check whether the rate or the item
is typed wrong.

(If the item had zero stock at the end of that day, Tally has no cost for
that day, so the line is not listed here. Look at report 3.4 for those.)

### 3.4 Stock Movement Ledger
Every purchase, sale, credit note and debit note of every item, by date,
with:

- **Stock**: running quantity after the line
- **Avg Cost**: running average cost (moving average)
- **Stock Value**: Stock × Avg Cost
- **Problem**: `SOLD BEFORE PURCHASE` or `BELOW COST`

Use this to follow one item step by step.

### 3.5 Minus Qty / Zero Value Entries
Lines with a **minus quantity** (return or trade-in typed inside a sale or
purchase) or **no amount**.

---

### Keys in the reports

| Where | Key | What it does |
|---|---|---|
| Item Problem Summary | **Enter** | Opens **Item Movement**: the Stock Movement Ledger for that item only |
| Sold Before Purchase, Sales Below Cost, Stock Movement Ledger, Minus Qty | **Enter** | Opens that **voucher** in Tally's normal Alteration screen. Correct it and press **Ctrl+A** to save, or **Esc → Y** to leave without saving |
| Same four reports | **Alt+I** | Opens **Item Movement** for the item on that line |
| Any report | **F2** | Change the period (From / To dates) |
| Sold Before Purchase | **Alt+9** | Fix: move the next purchase to the sale date (see 4.1) |

---

## 4. Fixing entries

> **Always take a backup first:** Alt+Y → Backup & Restore → Backup →
> choose a local folder (not TallyDrive) → select the company → Yes.
> TallyPrime must be **licensed**. In Educational Mode it only saves dates
> on the 1st, 2nd and 31st of a month.

### 4.1 Automatic fix: move purchase date (report 3.2)

1. Open **Sold Before Purchase**.
2. Put the cursor on a line.
3. Press **Alt+9**.
4. The TDL finds the **next purchase of the same item on or after the sale
   date** and asks, for example:
   `Move Purchase No. 101 - 10 x PHONE MODEL A 128GB - from 5-Apr-26 to 3-Apr-26 ?`
5. Press **Y** only if the phones were really in the shop on the sale date
   (bill received later). Press **N** to cancel. Nothing changes on N.
6. Close and reopen the report. The line disappears when stock is no longer
   negative.

It only changes the **Date** of that one purchase voucher. Amounts, items,
party and voucher number stay the same.

Do **not** use it when:
- the sale was typed under the **wrong item name**. Fix the item on the sale
  instead (4.2).
- the phones were really bought later. Then the sale date is wrong. Fix the
  sale date by hand.
- the message says *No purchase found*. The purchase bill is missing, so
  enter it.

### 4.2 Manual fixes (need your decision, so done in Tally's own screen)

| Problem | How to fix |
|---|---|
| **Wrong item name** (ESIM / non-ESIM, 128GB / 256GB, A+ / MSG) | In the report press **Enter** on the sale → change the item to the one actually bought → Ctrl+A. Do a shelf count first. |
| **Minus line in a sale = trade-in** (you bought phones from the customer) | Remove the minus lines from the Sales voucher. Enter a **Purchase** (F9) for the same party, same date, same phones and amounts. Party balance stays the same. |
| **Minus line in a sale = return** of a phone sold before | Remove the minus lines from the Sales voucher. Enter a **Credit Note** (Alt+F6) for the same party, date, phones and amounts. |
| **Sale below cost** | Open the sale. If the rate is typed wrong, correct it. If it was a real loss, leave it. |
| **Zero amount line** | Open the voucher and enter the correct rate. |
| **Negative opening stock** | Last year's closing stock was wrong. Fix the item's previous-year entries, or correct the opening balance in the stock item master. |

After fixing, open **Item Problem Summary** again. When it is empty, Day Book
profit and P&L gross profit will agree.

---

## 5. How it works (technical)

- **One pass over vouchers.** Collections `PCItemAgg` and `PCMoveColl`
  walk `AllInventoryEntries` of all Sales, Purchase, Credit Note and Debit
  Note vouchers once and group them (item, and item + voucher). Optional and
  cancelled vouchers are skipped.
- **Stock on a date.** Reports 3.2 and 3.3 use Tally's own
  `$$ToValue:<date>:$ClosingBalance` / `$ClosingValue` of the stock item, so
  "stock that day" and "avg cost that day" are exactly what Tally calculates.
- **Running figures.** Report 3.4 carries the running stock and running
  average cost from line to line with `$$PrevLineField`. Purchases change the
  average. Sales and credit notes do not.
- **Fix key.** Function `PCFixNeg` walks the purchase lines (`PCPurLines`),
  finds the first purchase of the item on or after the sale date, asks
  Yes/No (`QUERYBOX`), then runs
  `MODIFY OBJECT : (Voucher,"ID:"+MasterId).Date`. Nothing is written
  without Yes.
- **Drill-down.** Enter calls `PCOpenVch`, which sets `PCVchKey = "ID:" + MasterId`
  and runs `ALTER : PCVchAlter`, a copy of Tally's own `Voucher` report with
  `Object : Voucher : ##PCVchKey`. Item drill-down sets `PCSelItem` and opens
  the movement report, whose collection is filtered on that item.
- **Fix log.** Every fix and every "No" is written to
  `C:\Program Files\TallyPrime\tdlfunc.log`, for example
  `PCFixNeg moved purchase 101 id 1234 from 5-Apr-26 to 3-Apr-26`.

### Files

| File | Purpose |
|---|---|
| `ProfitCheck.tdl` | The TDL |
| `README.md` | This guide |

### Limits

- The reports cover Sales, Purchase, Credit Note and Debit Note. Stock
  Journals, Physical Stock and Delivery/Receipt Notes are not included.
- Multi-godown and batch details are not shown. Quantities are item totals.
- Avg Cost in report 3.4 is a moving average. Tally's P&L uses the period
  average, so single lines can differ slightly. Totals agree.

---

## 6. Credit

Profit Check TDL, made for **badarulichu**.
Contact: **badarulichu@gmail.com**
