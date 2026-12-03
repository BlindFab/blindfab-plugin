---
name: daily-work
description: Use for everyday questions and chores in BlindFab, such as what is happening with a customer or order, what was said in the last email or call, where a file is, summing up a record's history, setting a reminder, adding an equipment category, or asking BlindFab support for help.
---

# Everyday work in BlindFab

Read the `blindfab` skill first.

## Answering "what's going on with…"

1. `search_records` with the name or number the person gave: a customer, an order, a quote, an
   invoice, a product, a person.
2. `read_record` on the best match to get its passages, oldest first, and the records linked to it.
3. Answer with the facts that matter: status, dates, amounts, who is involved and the latest
   message. Give the record's link so the person can open it in BlindFab.

If several records match, list them briefly and ask which one. If none match, try another wording
(a last name, a number without its prefix, a phrase from an email) before saying it was not found.

## Summing up across records

For a question that needs several records ("what did Smith Blinds order this year and what's still
open"), search more than once, read the records that answer it, and say what you looked at. If the
search answer names kinds of records the company keeps out of AI apps, say the answer may be
incomplete for those.

## Changes BlindFab can make from here today

Each change is named by its id; the `blindfab` skill says how to reach it in this app. Use only
the changes that exist here.

| Change                    | Change id                              |
| ------------------------- | -------------------------------------- |
| Create Reminder           | `work.create-reminder`                 |
| Create Equipment Category | `operations.create-equipment-category` |
| Send to BlindFab Support  | `support.handoff`                      |

- **Reminders** need a title, a time and a time zone. Ask for the time if the person was vague
  ("tomorrow morning"), and use the company's time zone unless they say otherwise.
- **Send to BlindFab Support** sends a message to BlindFab's support team and cannot be undone. Write
  a clear summary of the problem, what the person was doing and which record it concerns, show it,
  and send it only after a yes.

## When there is no action for it

Creating orders, quotes, invoices and most other records may not be available from here yet. Say
so, use `read_help`, and give the person the steps in BlindFab, with the link to the record or page
where they start.
