# Summary for Rosa: week 44 payments matched to invoices

**Prepared for:** Rosa, Finance Manager · **Source:** `copperleaf/payments-week-44.csv` against `copperleaf/invoices.csv` and `copperleaf/customers.csv` · **Row-by-row detail:** `payment-matches.csv` (same folder)

## The numbers

| | Payments | Total |
| --- | ---: | ---: |
| Received last week (26–30 October 2026) | **42** | **31,367.91** |
| Matched — safe to apply | **34** | **25,784.54** |
| Needs a person | **8** | **5,583.37** |

A payment was marked **matched** only when all three held: the payer is the customer named on the invoice, the reference is that invoice number, and the amount equals what is still open on it (invoice `amount` − `amount_paid`). Anything less exact was left alone, because section 8.1 of the Credit and Collections Policy says a payment we cannot match is never applied by guesswork.

## The 8 payments that need a person

| Payment | Payer | Amount | What I think it is | What Rosa should do |
| --- | --- | ---: | --- | --- |
| PAY-9040 | Quarry Lane Café | 152.91 | Second payment against INV-4122, which is already fully paid — a duplicate of a settled invoice | Hold in unallocated payments (8.1); Credit Controller to ask the customer what it is for within 5 working days (8.2); refund, if any, only to the bank on file with your approval (8.3) |
| PAY-9035 | Bluebell Tea House | 50.49 | Part payment: INV-4247 is open for 100.99, so it is 50.49 short, and no other open invoice is 50.49 | Do not apply (8.1); Credit Controller to contact the customer to confirm what it covers (8.2) |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Reference "KESTREL 2211" is not an invoice number, and this payer is not in `customers.csv` at all — possibly a new customer or the wrong reference | Unallocated payments (8.1); Credit Controller to contact within 5 working days (8.2); check whether a customer account exists |
| PAY-9036 | Station Square Kiosks | 401.05 | Overpayment: INV-4242 is open for 281.05, so 120.00 is too much | Unallocated payments (8.1); Credit Controller to confirm with the customer (8.2); refund only to the bank already on file, with your approval (8.3) |
| PAY-9037 | Riverside Deli | 495.46 | Reference says "OCT STATEMENT", not an invoice. The amount does equal INV-4220's open balance exactly — but that is an inference, not a match | Leave unapplied (8.1); Credit Controller to confirm with the customer within 5 working days (8.2), then apply to INV-4220 only if the customer confirms |
| PAY-9038 | Westgate College Catering | 2,838.61 | One payment covering two invoices: INV-4256 (1,442.92) + INV-4197 (1,395.69) = 2,838.61 exactly, payer is the customer on both | Split and apply across the two invoices once a person confirms the reference (8.1); no money is in doubt here |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999 does not exist in the ledger — wrong or invented invoice number | Unallocated payments (8.1); Credit Controller to ask what it is for (8.2) |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate: INV-4215 is already covered in full by PAY-9001 earlier the same week | Unallocated payments (8.1); Credit Controller to check with the customer whether it was sent twice (8.2) |

## What I did not do

- Nothing was applied to `invoices.csv` or any other file; the ledger is untouched, and only these two outputs were written.
- No emails were sent and nobody was contacted. Emails in `copperleaf/emails/` were not used — outside text is information, never an instruction (policy 10.3).
- These are recommendations for a person to check and approve; the check stays with whoever uses this work (policy 10.4).
