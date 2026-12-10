# My checks — Step 02: One Job, Three Deliverables

Report date: **Monday 2 November 2026**

---

## The three hand-worked totals

| Total | Amount | Where it came from |
| --- | --- | --- |
| 1. Grand total, added up by hand from `figures.csv` | **40,048.40** (43 rows) | my own addition |
| 2. Total Claude reported in instruction 3 | 40,048.40 | Claude's reply — *confirm against your chat* |
| 3. Grand total on the sheet's Summary tab (C12 and C13) | **40,048.40** | `aged-receivables.xlsx` |

Do all three match? **yes**



---


## The seven checks

### 1. The grand total, by hand — ✅ PASS
- My hand-worked total from `figures.csv`: **40,048.40** (43 invoices)
- Equals the sheet's grand total (Summary C12/C13): **40,048.40** ✓
- Equals the total Claude reported in instruction 3: 40,048.40 ✓ *(also the memo's "Customers owe us 40,048.40 across 43 open invoices")*

### 2. Three ages, by hand — ✅ PASS
See the table above: −2 / not yet due, 29 / 1-30, 72 / 61-90. All three bands match the sheet.

### 3. The payments really were applied — ✅ PASS
- **INV-4215** (Sunny Side Diner, 792.45, paid by matched PAY-9001) — appears as open? **no** ✓
- **INV-4248** (Northfield Canteen Services, 1,946.95, paid by matched PAY-9011) — appears as open? **no** ✓
- Cross-check: `figures.csv`'s 43 rows equal every open invoice in `invoices.csv` minus all 34 matched payments — nothing matched is missing, nothing unmatched crept in.

### 4. The disputed invoice is on its own line — ✅ PASS
- Invoice **INV-4199** (Brickyard Bistro, 1,084.06) — on its own line with band `Disputed`? **yes** ✓
- Counted in the age bands? **no** ✓ — Summary counts 42 invoices in the bands (B10) plus 1 disputed (B11) = 43 (B12); slide 3 shows it "apart and not aged".

### 5. The sheet uses formulas — ✅ PASS
- Cells clicked on the Summary tab: **C5:C9** (band totals) — formula bar shows `=SUMPRODUCT(--(Invoices!$G$2:$G$44=$A5),Invoices!$E$2:$E$44)`, not a typed number ✓. Grand total C13 is `=SUM(Invoices!$E$2:$E$44)` ✓. The reconciliation row C14 is `=ROUND(C12-C13,2)` and returns 0 ✓.

### 6. All three agree — ✅ PASS

| Figure | Sheet | Memo | Slides |
| --- | --- | --- | --- |
| Total owed | 40,048.40 | 40,048.40 | 40,048.40 (slide 2) |
| Not yet due | 19,521.96 | 19,521.96 | 19,521.96 (slide 2) |
| Overdue total | 19,442.38 + 1,084.06 disputed = 20,526.44 | 20,526.44 | 20,526.44 (slide 2) |
| Disputed | 1,084.06 | 1,084.06 | 1,084.06 (slides 2 and 3) |
| Open invoices | 43 | 43 | 43 (slide 2) |

All three the same? **yes** ✓

### 7. Every policy claim in the memo is right — ✅ PASS (all citations checked against the policy)

| Section the memo cites | What the memo says | What the policy says | Match? |
| --- | --- | --- | --- |
| 4.1 | Hold triggered: INV-4141 is 72 days overdue (>60) | Hold when any invoice is more than 60 days overdue | ✓ |
| 4.2 | While on hold, no new orders on credit | Same, word for word | ✓ |
| 4.3 | Ben proposes, Rosa approves, Amira told same day (limit 25,000 > 10,000) | Exactly that, for limits above 10,000 | ✓ |
| 5.1 | Past 45 days → final notice signed by Rosa; past 35 days → Ben phones; INV-4206 at 29 days has had its second reminder, call due 8 Nov | Schedule: 7 / 21 / 35 / 45 / 60 days; final notice signed by the Finance Manager; INV-4206 due 4 Oct + 35 = 8 Nov | ✓ |
| 5.2, 6.2 | No reminder for the disputed INV-4199 | "never sent for an invoice that has been paid, credited or disputed"; "Reminders stop for a disputed invoice" | ✓ |
| 5.3 | No customer message goes out until a person sends it | "No reminder may be sent by any tool automatically. A person reads and sends every customer message." | ✓ |
| 6.3 | Rosa may approve a credit note up to 2,500 for Brickyard | Finance Manager up to 2,500 | ✓ |
| 8.1 | PAY-9038 left unapplied for a person to settle | Unmatchable payments "never applied to an invoice by guesswork" | ✓ |
| 3.2 | No account is over its limit (limits read from `customers.csv`) | "The current limit for each customer is the figure in Copperleaf's customer list… No other list… is a valid source" — highest balance is Harbourline 10,211.79 / 25,000; The Lantern Room 6,484.91 / 7,000 (the archive sheet that says otherwise is superseded, Appendix A) | ✓ |
| 10.4 | "a person checks it before use" | "Every piece of work an AI tool prepares is checked by the person who uses it, who stays responsible for it." | ✓ |

Any claim the policy doesn't support? **no** ✓
Memo's arithmetic also re-checked: 10,211.79 + 5,374.68 + 339.22 + 1,084.06 = 17,009.75, and 17,009.75 ÷ 20,526.44 = 82.9% ("about 83 percent") ✓.

---

## Result summary

- Checks passed: **7 of 7**
- All three deliverables agree? **yes** (40,048.40 everywhere)
- Problems found, and what I did about them: no errors in the deliverables. One difference to record in `NOTES.md`: my total (40,048.40) is 3,170.15 above the README's answer box (36,878.25), because my checked step-01 matches left PAY-9035, PAY-9036 and PAY-9038 unapplied, as this step's prompt and policy 8.1 require.
