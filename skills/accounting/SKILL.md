---
name: accounting
description: Use when the person asks about the books in BlindFab, such as journal entries, moving ledger lines to another account, writing off invoices, recurring or scheduled entries, budget figures, recording a bill payment, automatic ledger posting, or overdue invoice reminders.
---

# Accounting in BlindFab

Read the `blindfab` skill first. Every change that touches money is proposed on its own and
approved on its own.

## Before proposing anything in the books

- Call the preview tool with no values to get the company's own accounts, bills and budgets. Never invent an account
  name or number; pick from the choices it returns, and ask when two could fit.
- Confirm the amount, the date and the accounts with the person before proposing. If they gave no
  date, ask whether today is right.
- Read the proposal back with the debit account, the credit account and the amount, so the person
  can check it the way an accountant would.

## Changes BlindFab can make from here today

Each preview tool has a matching apply tool; use the ones that exist.

| Change                        | Preview tool                         | What it records                                                           |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| Journal Entry                 | `preview_accounting_journal_entry`   | One amount from a debit account to a credit account on a date             |
| Move Lines to Another Account | `preview_accounting_reclassify`      | Existing ledger lines moved to another account, with a reason             |
| Write Off Invoices            | `preview_accounting_write_off`       | Unpaid invoices written off to an account, with a reason                  |
| Recurring Journal Entry       | `preview_accounting_recurring_entry` | An entry repeated weekly, monthly, quarterly or yearly                    |
| Scheduled Entry               | `preview_accounting_scheduled_entry` | Pause, resume or end a recurring entry                                    |
| Budget Figure                 | `preview_accounting_budget_figure`   | One account's budget amount for one month                                 |
| Bill Payment                  | `preview_accounting_bill_payment`    | A payment against a supplier bill, paid from a bank, cash or card account |
| Accounting Posting            | `preview_accounting_posting`         | Whether entries post to the ledger automatically                          |
| Overdue Invoice Reminders     | `preview_accounting_reminders`       | Whether customers are emailed about overdue invoices, and when            |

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
