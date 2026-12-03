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

Some changes take a list of rows: send one object per row with only that change's columns, and
put everything the person listed in ONE proposal. Every row goes in, or none does.

| Change                                     | Change id                              | What it records                                                  |
| ------------------------------------------ | -------------------------------------- | ---------------------------------------------------------------- |
| Journal Entry With Several Lines           | `accounting.journal-entry-lines`       | One balanced entry, one row per account with a debit or a credit |
| Budget Figures                             | `accounting.budget-figures`            | A budget's figures, one row per account and month                |
| Enter Several Invoices                     | `accounting.enter-invoices`            | Many one-line invoices, one row per customer and amount          |
| Enter Several Bills                        | `accounting.enter-bills`               | Many one-line supplier bills                                     |
| Enter Several Paid Expenses                | `accounting.enter-paid-expenses`       | Bills already paid from a bank, card or cash account             |
| Add Tasks to the Close Checklist           | `accounting.add-close-checklist-tasks` | Tasks every month's close copies                                 |
| Map Accounts to Year-End Tax Lines         | `accounting.map-tax-lines`             | Which line of the year-end return each account goes to           |
| Recurring Journal Entry With Several Lines | `accounting.recurring-entry-lines`     | A balanced entry repeated on a schedule                          |

Many more accounting changes exist (the month's close, budgets, saved reports with their options,
the cash forecast, sales tax returns, cheques, contractor slips, the cash box, mileage, bank
reconciliation, past sales, group reporting): find them with
`find_actions` in the `accounting` module, and look one up before proposing it. Paying a supplier,
printing a cheque, paying a tax return and sharing the company's books with a group always wait for
the person's own approval.

## Reading the books

Search for an invoice, bill, customer or supplier with `search_records` and read it with
`read_record`. If the search answer says the company keeps financial records out of AI apps, they
are not readable here; say so rather than estimating.
