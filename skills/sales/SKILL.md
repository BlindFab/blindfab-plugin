---
name: sales
description: Use when the person asks about sales in BlindFab, such as leads, customers, dealers, quotes, orders and deliveries, how lead capture works, response targets for new leads, or what customers see in the customer portal.
---

# Sales in BlindFab

Read the `blindfab` skill first.

## Reading sales records

- Find a customer, dealer, lead, quote or order with `search_records` by name, number or a phrase
  from a message, then `read_record` for the details.
- When asked about open work ("which quotes are waiting", "what's due this week"), search with the
  words the person used, read the matches, and say plainly if the list may not be complete.
- Report amounts with their currency and dates as BlindFab shows them.

## Changes BlindFab can make from here today

Each change is named by its id; the `blindfab` skill says how to reach it in this app. Use only
the changes that exist here.

| Change                   | Change id                  |
| ------------------------ | -------------------------- |
| Sales Lead Capture       | `sales.lead-capture`       |
| Customer Portal Settings | `customer-portal.settings` |

- **Sales Lead Capture** decides whether leads BlindFab's AI picks up are added automatically or held
  for someone to review, how sure it must be before adding one by itself, the target time for a
  first response to a new lead, and a switch that pauses lead capture.
- **Customer Portal Settings** decide whether customers can use the portal and which of their
  orders, quotes, invoices, appointments and documents they can see there, and how long a portal link
  lasts.

## When there is no action for it

If the person wants to create or change a quote or an order and no change exists here for
it, explain that it is done in BlindFab for now, use `read_help` for the steps, and link the customer
or order you found.
