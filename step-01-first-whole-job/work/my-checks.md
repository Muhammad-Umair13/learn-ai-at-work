# My checks: week 42 payment matching

What I checked before I accepted the work in `work/claude/payment-matches.csv` and `work/claude/summary-for-rosa.md`.

- [x] **All 42 payments are correct.** Every payment in `copperleaf/payments-week-44.csv` appears exactly once in the results file, with the right payer and the right amount.
- [x] **34 match one open invoice exactly, by payer, reference and amount. Eight need a person.** 34 + 8 = 42, and no other result value appears in the file.

| Question | Result | How |
| --- | --- | --- |
| Rows (excluding header) | 42 | Import-Csv returned 42 records; the header line reads "payment_id","payer_name","amount",... |
| Total of amount | 31,367.91 | Parsed each amount as a number and summed with Measure-Object -Sum |
| matched | 34 | Counted records where result equals matched |
| needs a person | 8 | Counted records where result equals needs a person |

- [x] **Every "needs a person" has a correct reason.** I read all eight reasons against the source files: they name the invoice or the reference problem, say what is wrong (already paid, short, over, statement reference, two invoices, no such invoice, duplicate), and cite the policy section that says what happens next.
- [x] **The totals are right, and `amount` and `amount_applied` are calculated by the code, so the sum is a numeric total rather than text.** Both columns are stored as plain numbers (for example `1318.72`, not `"1,318.72"`), so a spreadsheet totals them directly. 25,784.54 (`amount_applied`, non-zero only on matched rows) + 5,583.37 (`amount` on the eight exceptions) = 31,367.91, which equals the total of the `amount` column and the total of the original payments file.
