---
name: accounting
description: Use when the person asks about the books in BlindFab, such as journal entries, moving ledger lines to another account, writing off invoices, recurring or scheduled entries, budget figures, recording a bill payment, automatic ledger posting, or overdue invoice reminders.
---

# Accounting in BlindFab

Read the `blindfab` skill first. Every change that touches money is proposed on its own and
approved on its own.

## Before proposing anything in the books

- Look up the change first to get the company's own accounts, bills and budgets. Never invent an account
  name or number; pick from the choices it returns, and ask when two could fit.
- Confirm the amount, the date and the accounts with the person before proposing. If they gave no
  date, ask whether today is right.
- Read the proposal back with the debit account, the credit account and the amount, so the person
  can check it the way an accountant would.

## Changes BlindFab can make from here today

Each change is named by its id; the `blindfab` skill says how to reach it in this app. Use only
the changes that exist here.

| Change                        | Change id                    | What it records                                                           |
| ----------------------------- | ---------------------------- | ------------------------------------------------------------------------- |
| Journal Entry                 | `accounting.journal-entry`   | One amount from a debit account to a credit account on a date             |
| Move Lines to Another Account | `accounting.reclassify`      | Existing ledger lines moved to another account, with a reason             |
| Write Off Invoices            | `accounting.write-off`       | Unpaid invoices written off to an account, with a reason                  |
| Recurring Journal Entry       | `accounting.recurring-entry` | An entry repeated weekly, monthly, quarterly or yearly                    |
| Scheduled Entry               | `accounting.scheduled-entry` | Pause, resume or end a recurring entry                                    |
| Budget Figure                 | `accounting.budget-figure`   | One account's budget amount for one month                                 |
| Bill Payment                  | `accounting.bill-payment`    | A payment against a supplier bill, paid from a bank, cash or card account |
| Accounting Posting            | `accounting.posting`         | Whether entries post to the ledger automatically                          |
| Overdue Invoice Reminders     | `accounting.reminders`       | Whether customers are emailed about overdue invoices, and when            |

- **Bill Payment records** a payment in the books. It does not move money from a bank account.
  Ask how it was paid (cheque, bank transfer, credit card, cash or other) and for a reference such as
  a cheque number.
- **Write Off Invoices** reduces what customers owe. Name each invoice and the reason in the
  proposal summary.
- **Overdue Invoice Reminders** email customers when they are on. Say so before turning them on.

## Reading the books

Search for an invoice, bill, customer or supplier with `search_records` and read it with
`read_record`. If the company keeps financial records out of AI in its privacy settings, they will
not be readable here; say so rather than estimating.
