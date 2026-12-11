# Step 04: review rounds

## Round 1

Reviewed on 11 December 2026: `bank-summary.md` against `goal.md`. Figures checked against `figures.csv`, policy statements against `credit-and-collections-policy.md` (version 4.0). The summary was not edited.

**Result: pass.** Every criterion scores at least 2, and I found no wrong or unsupported figure.

| Criterion | Grade |
| --- | ---: |
| 1. Total owed and ageing | 3 |
| 2. Largest single exposure | 3 |
| 3. What the policy does about late accounts | 2 |
| 4. True to the sources | 3 |
| 5. Ready for a bank | 3 (only if laid out to fit one page) |

### 1. Total owed and ageing: 3

Earns it:

> | **Total owed** | **43** | **40,048.40** | **100%** |

> | Overdue and disputed by the customer (33 days) | 1 | 1,084.06 | 2.7% |

One table gives the total, the amount not yet due, the overdue total, each age band and each share. The disputed amount has its own line and is counted once, in both totals.

Weakness: "31 to 60 days overdue | 4 | 5,304.66" leaves out the disputed invoice, which is 33 days old, and the label does not say so.

### 2. Largest single exposure: 3

Earns it:

> Harbourline owed **10,211.79, or 25.5% of the total**, on five invoices, all overdue

> 61 to 90 days overdue: 1,414.76 (the oldest invoice, 72 days overdue)

> Because one invoice is more than 60 days overdue, Copperleaf's policy requires the account to be put on credit hold.

Balance, overdue amount, share, oldest age and the policy requirement are all there, without saying a hold has happened.

### 3. What the policy does about late accounts: 2

Earns the 2:

> **Credit hold:** applies when any invoice is more than 60 days overdue, or when a customer owes more than 10% above its credit limit. No new orders are then delivered on credit.

> **Disputes:** reminders stop for a disputed invoice until the dispute is settled. Other invoices on the same account are still chased.

Loses the 3:

> The policy requires these steps, counted from the due date:

The approver is named, but this section never ties the rules to the overdue position. The only link is the Harbourline sentence in the section before. The disputed 1,084.06 is never connected to the dispute rule.

### 4. True to the sources: 3

Earns it:

> This summary states what the policy requires. It does not report which reminders or holds have been carried out, and it does not compare balances with credit limits.

Position and rules are under separate headings, the limits of the data are stated, and no currency, payment or forecast is added.

### 5. Ready for a bank: 3, with a condition

Earns it:

> Customers owed Copperleaf **40,048.40**. Of this, **20,526.44 (51.3%) was overdue**, meaning past its due date.

The main position is clear from the first lines and the English is plain.

Condition: I test-printed a re-typed copy on A4. It fitted one page at 10 pt with 15 mm margins and compact spacing, but ran to two pages at 11 pt. If the version Rosa signs runs to two pages, this grade is 1 and the summary fails.

### Figures checked

| Figure in the summary | From `figures.csv` | Match |
| --- | --- | --- |
| Total owed 40,048.40, 43 invoices | 40,048.40, 43 | Yes |
| Not yet due 19,521.96, 25, 48.7% | same | Yes |
| 1 to 30 days 12,722.96, 12, 31.8% | same | Yes |
| 31 to 60 days 5,304.66, 4, 13.2% (without the disputed invoice) | same | Yes |
| 61 to 90 days 1,414.76, 1, 3.5% | same | Yes |
| Disputed 1,084.06, 1, 33 days, 2.7% | same (INV-4199) | Yes |
| Total overdue 20,526.44, 18, 51.3% | same | Yes |
| Harbourline 10,211.79, 25.5%, five invoices, all overdue | same; the next largest balance is 7,538.14 | Yes |
| Harbourline bands 5,098.13 / 3,698.90 / 1,414.76 | same | Yes |
| Harbourline oldest invoice 72 days | INV-4141, 72 | Yes |

Policy statements checked and matching: 30-day terms, the five reminder steps, both hold triggers and the effect of a hold, who proposes, approves and lifts it, and the dispute rule.

### Three changes that would most improve it

1. **Tie the policy to the position.** For example, under the policy heading: "Of the invoices shown, only one, for 1,414.76, is more than 60 days overdue. For the disputed 1,084.06, the policy stops reminders until the dispute is settled." This is what criterion 3 needs for a 3.
2. **Make the age bands unambiguous.** Label the row "31 to 60 days overdue, not disputed", or add a note that including the disputed invoice the band is 6,388.72 on 5 invoices.
3. **Make the 60-day rule agree with itself.** The table says "60 | Account placed on credit hold" and the bullet says "more than 60 days overdue". Write "More than 60" in the table. The policy has the same mismatch (section 5.1 against 4.1), so Rosa should be told.

### Smaller points

- "The largest single customer" could be read as the biggest buyer. "The largest single balance" is exact.
- The Sources line shows file names (`figures.csv`, `credit-and-collections-policy.md`). Plain document names would read better to a bank.
- No currency is shown, correctly, because the sources give none. A banker will ask, so Rosa should have the answer ready or add it from a source she approves.
