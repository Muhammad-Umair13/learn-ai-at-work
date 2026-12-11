# **Independent review: Copperleaf bank summary**

**Overall assessment:** The financial calculations appear accurate against `figures.csv`. I found no demonstrable arithmetic or customer-ranking errors. However, there is one important evidence limitation: the actual Credit and Collections Policy (version 4.0) was not available among the supplied files, so the policy statements cannot be independently verified.

I have separated confirmed findings from matters that need checking before Rosa signs.

## **1. Confirmed financial figures**

I checked the invoice-level CSV against the summary, including the disputed invoice and customer-level totals.

No confirmed numerical errors

| Item                           | Summary figure | Review  |
| ------------------------------ | -------------- | ------- |
| Total owed                     | 40,048.40      | Correct |
| Not yet due                    | 19,521.96      | Correct |
| Total overdue                  | 20,526.44      | Correct |
| 1–30 days overdue              | 12,722.96      | Correct |
| 31–60 days, excluding disputed | 5,304.66       | Correct |
| 61–90 days overdue             | 1,414.76       | Correct |
| Disputed, 33 days overdue      | 1,084.06       | Correct |
| Total invoices                 | 43             | Correct |
| Total overdue invoices         | 18             | Correct |

The disputed invoice is included in total owed and total overdue, but separately identified. It is not counted twice.

The Harbourline calculations also check out:

- Total across five invoices: 10,211.79.
- 1–30 days: 5,098.13.
- 31–60 days: 3,698.90.
- 61–90 days: 1,414.76.
- Share of total owed: 25.5%.
- Oldest invoice: 72 days overdue.

**Confidence: High.** These figures can be reproduced from the supplied CSV.

## **2. Findings requiring attention**

### **Finding 1 — Policy source has not been independently verified**



Important

High confidence



**Quoted lines (43–44):**

> "Credit hold: applies when any invoice is more than 60 days overdue, or when a customer owes more than 10% above its credit limit."

> "The Credit Controller proposes a hold and the Finance Manager approves it."

**What is wrong or unclear:**

These are specific policy claims, but the actual policy document is missing from the supplied material.

The grading guide identifies the current Credit and Collections Policy as an essential source. The goal document alone does not establish that these rules are accurately reproduced.

I cannot independently establish:

- Whether both credit-hold triggers are stated correctly.
- Whether the 10% threshold is interpreted correctly.
- Whether the approval and lifting arrangements are current.
- Whether the reminder schedule is from version 4.0 rather than a superseded version.

**What is needed:** Check these statements against the actual policy version 4.0 before approval.

### **Finding 2 — The 10% credit-limit trigger is not applied to the customer balances**

**Quoted lines (49):**

> "It does not report which reminders or holds have been carried out, and it does not compare balances with credit limits."

**What is unclear:**

The summary correctly acknowledges that credit-limit information is unavailable.

However, this means the bank cannot determine whether any customer other than Harbourline also meets the credit-hold threshold.

The statement about Harbourline's credit hold is supported by its 72-day overdue invoice, assuming the stated policy rule is correct. It does not establish that Harbourline is the only account potentially qualifying for a hold.

**Assessment:** This is an acknowledged data limitation, not a numerical error. The limitation is appropriately disclosed.

**Confidence: High.**

### **Finding 3 — The phrase "largest single balance" could be misleading**

**Quoted line (5):**

> "The largest single balance, owed by Harbourline Hotels Group, was 10,211.79, all of it overdue."

**What is unclear:**

10,211.79 is the customer's aggregate balance across five invoices, not one individual invoice.

The later section clarifies this by explicitly saying "on five invoices", so the underlying figure is correct.

Nevertheless, the initial wording could lead a reader to interpret this as one outstanding invoice.

**Suggested correction in principle:** Distinguish the largest customer balance from the largest individual invoice.

**Confidence: High.**

### **Finding 4 — Currency is not identified**

**Quoted line (5):**

> "Customers owed Copperleaf 40,048.40."

**What is unclear:**

No currency is identified.

However, this is not necessarily an error. The grading guide explicitly prohibits introducing a currency that the sources do not provide.

The CSV contains amounts but no currency field.

Therefore, adding a currency symbol without further evidence would be inappropriate.

**Assessment:** Source limitation, not a confirmed defect. Do not invent a currency.

**Confidence: High.**

### **Finding 5 — The reminder and credit-hold descriptions need source verification**

**Quoted lines (37–44):**

> "Friendly reminder email"

> "Second reminder, with a statement of the account"

> "Phone call to the customer's accounts contact"

> "Final notice, signed by the Finance Manager"

> "Account placed on credit hold"

**What is wrong or unclear:**

The summary presents a precise escalation schedule.

The grading guide specifically requires the current policy, not a superseded version.

Without the actual policy document, I cannot confirm that:

- The four reminder thresholds are correct.
- The required actions are described accurately.
- The final notice requires the Finance Manager's signature.
- The credit-hold effect is correctly described.

This is particularly important because an inaccurate policy statement would fail the source-accuracy criterion even if all financial figures were correct.

**Confidence: High that verification is necessary; unable to determine whether the statements themselves are wrong.**

### **Finding 6 — The one-page requirement cannot be confirmed from the Markdown alone**

**Relevant goal line (40):**

> "One page in plain English, with a clear title and date. A banker needs nothing explained."

**What is unclear:**

The summary has several tables and sections. Its actual page count depends on font, margins, spacing and rendering.

The supplied Markdown does not establish that the final document fits on one page.

The content is reasonably organised, but the final PDF or printed layout needs checking.

**Confidence: Medium.**

## **3. Assessment against the grading criteria**

This is my independent assessment based on the supplied evidence, not a repetition of the original grading.

| Criterion                  | Assessment                                                                        | Score           |
| -------------------------- | --------------------------------------------------------------------------------- | --------------- |
| 1. Total owed and ageing   | All figures, age bands, disputed amount and shares reconcile.                     | 3               |
| 2. Largest single exposure | Correct customer, aggregate balance, share, oldest invoice and policy connection. | 3               |
| 3. Late-account policy     | Good coverage, but actual policy version cannot be checked.                       | Provisional 2–3 |
| 4. True to sources         | Financial figures supported; policy statements need primary-source verification.  | Provisional 2   |
| 5. Ready for a bank        | Clear structure and language; one-page rendering unverified.                      | Provisional 2–3 |

## **4. Final reviewer verdict**

Conditional approval

I would not reject the summary on the basis of its financial calculations. They are internally consistent and supported by the supplied invoice data.

However, I would not recommend Rosa sign it until the following checks are completed:

1. **Obtain and verify Credit and Collections Policy version 4.0.** Check every reminder threshold, both credit-hold triggers, the hold effect and approval arrangements.
2. Clarify that Harbourline's 10,211.79 is a five-invoice customer balance, not one invoice.
3. Confirm that the rendered final document fits on one page.

**Most important distinction:** I found no confirmed wrong financial figure. The principal outstanding risk is that the policy statements have not been checked against their primary source.

The grading guide says any unsupported or incorrect claim fails the summary regardless of its other scores. Therefore, policy verification is essential before sign-off.