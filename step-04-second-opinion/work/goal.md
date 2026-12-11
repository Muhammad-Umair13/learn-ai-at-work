# Step 04: goal and grading guide

## Goal

A one-page summary that lets Copperleaf's bank, with no other documents or explanation, understand what customers owed as of Monday 2 November 2026, how much of it was overdue and how old, where the largest single exposure lies, and what Copperleaf's credit policy does about late accounts. It must be accurate enough for Rosa to sign.

**Sources:** `step-02-three-deliverables/work/claude/figures.csv` and `copperleaf/policies/credit-and-collections-policy.md`. Nothing else.

**Pass:** every criterion scores at least 2. Any wrong or unsupported figure or claim fails the summary, whatever the other grades.

## Criteria

### 1. Total owed and ageing

- **1 (not yet):** The total, the overdue amount or an age band is missing or wrong, the parts don't add up, or disputed money is hidden or counted twice.
- **2 (meets):** Gives the date, total owed, total not yet due, total overdue and each overdue age band. Any disputed amount is shown on its own line, included in the total owed, and included in overdue if past its due date. The parts add up to the totals.
- **3 (exceeds):** Meets, and one clear table also shows each part's share, so the bank sees at once how much is current and how old the rest is.

### 2. Largest single exposure

- **1 (not yet):** No customer is named, the wrong one is named, or the largest invoice is given instead of the largest customer balance.
- **2 (meets):** Names the customer with the largest total balance and gives that balance and how much of it is overdue.
- **3 (exceeds):** Meets, and also gives its share of the total owed, the age of its oldest invoice and what the policy requires for an account in that position.

### 3. What the policy does about late accounts

- **1 (not yet):** Missing, wrong, uses a superseded rule, or says an action has been taken when the sources only say it is required.
- **2 (meets):** Briefly and correctly gives the reminder steps, the credit hold rule (both triggers) and its effect, and that reminders stop for a disputed invoice while other invoices are still chased.
- **3 (exceeds):** Meets, and says who approves a hold and connects the rules to the overdue position shown, without claiming any step has happened.

### 4. True to the sources

- **1 (not yet):** Any figure or claim is wrong, invented or can't be traced. This includes assumed payments, forecasts, reassurances or a currency the sources don't give.
- **2 (meets):** Every figure matches `figures.csv` or is a correct sum from it, and every policy statement matches the current policy.
- **3 (exceeds):** Meets, and it is clear which statements are position (figures) and which are rules (policy), with any limit of the data stated plainly.

### 5. Ready for a bank

- **1 (not yet):** Longer than one page, or uses internal shorthand, unexplained terms, working notes or mentions of AI.
- **2 (meets):** One page in plain English, with a clear title and date. A banker needs nothing explained. A short "Sources" line at the end is allowed.
- **3 (exceeds):** Meets, and the main position is clear from the first few lines.
