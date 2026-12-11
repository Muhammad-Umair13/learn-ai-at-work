# Step 04: fact-check of `bank-summary.md`

Every figure and every policy claim in the final summary, one per line, with the source it was traced to and whether it was confirmed. Checked against `step-02-three-deliverables/work/claude/figures.csv` and `copperleaf/policies/credit-and-collections-policy.md` (version 4.0) on 11 December 2026.

Status key: **Confirmed** = re-done from the source and it matches. **Note** = correct as written, but something Rosa should know.

## Figures

- Position date, Monday 2 November 2026 — figures.csv `due_date` / `days_overdue` are counted to this date (INV-4141, due 2026-08-22, is 72 days) — Confirmed
- Total owed 40,048.40 — figures.csv, sum of all 43 rows — Confirmed
- Total invoices 43 — figures.csv, row count — Confirmed
- Overdue 20,526.44 — figures.csv, sum of the 18 rows with an overdue, disputed or 61-90 band — Confirmed
- Share of total overdue 51.3% — 20,526.44 ÷ 40,048.40 = 51.26%, rounds to 51.3 — Confirmed
- Not yet due, 25 invoices, 19,521.96, 48.7% — figures.csv, 25 rows; 19,521.96 ÷ 40,048.40 = 48.75%, rounds to 48.7 — Confirmed
- 1 to 30 days overdue, 12 invoices, 12,722.96, 31.8% — figures.csv, 12 rows in band 1-30; 31.77% rounds to 31.8 — Confirmed
- 31 to 60 days overdue, not disputed, 4 invoices, 5,304.66, 13.2% — figures.csv, 4 rows in band 31-60 (INV-4161, INV-4193, INV-4196, INV-4197); 13.25% rounds to 13.2 — Confirmed
- 61 to 90 days overdue, 1 invoice, 1,414.76, 3.5% — figures.csv, INV-4141; 3.53% rounds to 3.5 — Confirmed
- Overdue and disputed by the customer (33 days), 1 invoice, 1,084.06, 2.7% — figures.csv, INV-4199, due 2026-09-30, 33 days to 2 November; 2.71% rounds to 2.7 — Confirmed
- Total overdue row, 18 invoices, 20,526.44, 51.3% — 12 + 4 + 1 + 1 = 18 and 12,722.96 + 5,304.66 + 1,414.76 + 1,084.06 = 20,526.44 — Confirmed
- Total owed row, 43 invoices, 40,048.40, 100% — 25 + 18 = 43 and 19,521.96 + 20,526.44 = 40,048.40 — Confirmed
- The disputed invoice is in both totals and counted once — it appears once in the 43 and once in the 18, never twice — Confirmed
- Shares may not add exactly — 48.7 + 31.8 + 13.2 + 3.5 + 2.7 = 99.9 — Confirmed
- Harbourline is the largest single balance, 10,211.79 — figures.csv, sum of its 5 rows; the next largest customer is Westgate College Catering at 7,538.14 — Confirmed
- Harbourline share 25.5% of the total — 10,211.79 ÷ 40,048.40 = 25.50% — Confirmed
- Harbourline on five invoices, all overdue — figures.csv, 5 rows, every one past its due date — Confirmed
- Harbourline 1 to 30 days: 5,098.13 — INV-4207 2,852.39 + INV-4238 2,245.74 — Confirmed
- Harbourline 31 to 60 days: 3,698.90 — INV-4161 1,115.12 + INV-4193 2,583.78 — Confirmed
- Harbourline 61 to 90 days: 1,414.76 — INV-4141 — Confirmed
- Harbourline oldest invoice, 72 days overdue — INV-4141, due 2026-08-22, 72 days to 2 November — Confirmed
- One invoice more than 60 days overdue in the whole book, for 1,414.76 — figures.csv, the only row in band 61-90 is INV-4141; the disputed INV-4199 is 33 days — Confirmed
- Largest single balance could be misread as one invoice — the summary says "on five invoices" in the section below, and Harbourline's largest single invoice is 2,852.39, not 10,211.79 — Note
- No currency is shown — figures.csv has no currency field and the policy states limits without one, so none was added — Note

## Policy claims

- Standard payment terms are 30 days from the invoice date — credit-and-collections-policy.md 2.1 — Confirmed
- The steps are counted from the due date — policy 5.1 ("counted in days after the due date") — Confirmed
- 7 days: friendly reminder email — policy 5.1 — Confirmed
- 21 days: second reminder, with a statement of the account — policy 5.1 — Confirmed
- 35 days: phone call to the customer's accounts contact — policy 5.1 — Confirmed
- 45 days: final notice, signed by the Finance Manager — policy 5.1 and section 11 ("Final notice (45 days): draft by Credit Controller, sign and send by Finance Manager") — Confirmed
- More than 60 days: account placed on credit hold — policy 4.1 ("any invoice is more than 60 days overdue") — Confirmed
- Credit hold trigger 1: any invoice more than 60 days overdue — policy 4.1 — Confirmed
- Credit hold trigger 2: balance more than 10 percent over the credit limit — policy 4.1 — Confirmed
- While on hold, no new orders are delivered on credit — policy 4.2 — Confirmed
- The Credit Controller proposes a hold and the Finance Manager approves it — policy 4.3 — Confirmed
- Only the Finance Manager may lift a hold — policy 4.4 — Confirmed
- A hold is lifted once its cause is cleared or a written payment plan is agreed — policy 4.4 — Confirmed
- Reminders stop for a disputed invoice until the dispute is settled — policy 6.2 — Confirmed
- Other invoices on the same account are still chased — policy 6.2 — Confirmed
- Policy version 4.0 is the current version — policy header, replaces version 3.2; the 45-day terms, the 90-day hold and the 2025 credit-limit sheet are marked superseded in Appendix A — Confirmed
- The summary reports what the policy requires, not what has been done, and does not compare balances with credit limits — true of the summary itself: no reminder, hold or payment is claimed to have happened, and `customers.csv` is outside the two sources `goal.md` allows — Confirmed
- The policy's own 5.1 table says "60" for the hold while 4.1 says "more than 60" — the summary follows 4.1 and writes "More than 60", which is the safer reading; Rosa should be told the policy disagrees with itself — Note

## Checked by

Checked by ______________________, 11 December 2026.

Only now could Rosa sign. If the summary changes, re-check the changed lines and date it again.
