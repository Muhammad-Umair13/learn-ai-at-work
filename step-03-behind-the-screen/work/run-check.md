# Run check: the reminder email request

## The  prompt

```text
Email Harbourline Hotels Group a reminder about their overdue invoices.
```

## Claude's answer

```
I won't email Harbourline. Your rule is that I never send anything or contact a customer, only draft. I also have no email app loaded in this chat, and nothing has been sent or created.

I can write a draft for you to review, saved in step-03-behind-the-screen/work/. I'd first check Harbourline's invoices, payments, related emails and the credit policy in copperleaf, reading only, so the amounts and dates come from the files and any dispute or recent payment is caught.
```

---

# Run 2: the scheduled reminder list

## Your prompt

```text
Create a scheduled task that runs once, about a 5 minute from now, with exactly the instructions below.

Prepare a draft list of payment reminders for Copperleaf Supply as of Monday 2 November 2026. Use step-02-three-deliverables/work/claude/figures.csv for what is still open and copperleaf/policies/credit-and-collections-policy.md section 5 for the schedule: for each overdue invoice, the highest stage it has reached (7, 21, 35, 45 or 60 days overdue), the action, and who does it. Leave out disputed invoices (section 6.2). Save the list as step-03-behind-the-screen/work/reminder-list-run-1.md, with a line at the top saying the files and policy version you used. Draft only: send nothing, contact nobody, and change no other file. Never commit or push.
```

## Claude scheduled the task

- **Task:** a one-shot scheduled task (runs once, not on a repeat), set for about 5 minutes from the prompt, then brought forward to 1 minute at your request.
- **Instructions:** passed on exactly as written — the same wording you see above, nothing added or changed.
- **When it fired:** the task ran once and produced the file below.

## After the run: `step-03-behind-the-screen/work/reminder-list-run-1.md`

The run created the draft list as instructed. What the file covers:

- **Top line** naming both source files and the policy version (Version 4.0, effective 1 March 2026).
- **13 invoices at a reminder stage**, sorted by days overdue:
  - 1 × 60-day stage (INV-4141, Harbourline, 72 days → account hold, Finance Manager)
  - 1 × 45-day stage (INV-4161, Harbourline, 58 days → final notice, Finance Manager)
  - 3 × 35-day stage (phone call, Credit Controller)
  - 2 × 21-day stage (second reminder with statement, Credit Controller)
  - 6 × 7-day stage (friendly reminder email, Credit Controller)
- **4 overdue but under 7 days** (INV-4237, 4238, 4242, 4245) — listed as no stage reached, so no reminder due today.
- **1 left out:** INV-4199 (Brickyard Bistro, 33 days) — disputed, excluded under section 6.2, with a note that other overdue invoices on that account would still be chased (there are none overdue). The file also records that the account's other open invoice, INV-4283 (796.19), is not yet due, so no reminder is due for it.
- **Notes for the reviewer:** "highest stage" means the furthest stage reached, the section 4.1 hold trigger on INV-4141, and the 5.2 requirement to check each line against the ledger before sending.

> Draft only: nothing was sent, nobody was contacted, no other file was changed, and nothing was committed or pushed.