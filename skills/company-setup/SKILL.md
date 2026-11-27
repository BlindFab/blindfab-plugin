---
name: company-setup
description: Use when the person wants to set up or adjust how their BlindFab company works, such as human resources and timesheet settings, recruiting messages, purchasing tolerances, lead capture, the customer portal, ledger posting, overdue invoice reminders, product naming, stock placement rules, kiosk profiles or mail rules. Covers how to walk through settings one area at a time and which settings send messages to people outside the company.
---

# Setting up a BlindFab company

Read the `blindfab` skill first: it explains the find, look up, propose, confirm and apply steps
used here.

## How to help

1. Ask what the person wants to set up, or what is not working the way they expect.
2. Use `read_help` to learn how the feature works, so you can explain each setting in plain words.
3. Call `find_actions` for the area's module and `look_up_action` to see today's values. Tell the
   person what is set now before suggesting anything.
4. Propose one area at a time, so each proposal is easy to read and to undo.

## Settings BlindFab can change from here today

Always confirm with `find_actions`: the person may not have permission for all of these, and new
ones are added over time.

| Area                         | Module            | Action                                 |
| ---------------------------- | ----------------- | -------------------------------------- |
| Human Resources Settings     | `hr`              | `hr.settings`                          |
| Recruiting Settings          | `recruiting`      | `recruiting.settings`                  |
| Purchasing Settings          | `purchasing`      | `purchasing.settings`                  |
| Sales Lead Capture           | `sales`           | `sales.lead-capture`                   |
| Customer Portal Settings     | `customer-portal` | `customer-portal.settings`             |
| Accounting Posting           | `accounting`      | `accounting.posting`                   |
| Overdue Invoice Reminders    | `accounting`      | `accounting.reminders`                 |
| Product Naming               | `inventory`       | `inventory.product-naming`             |
| Placement Rule               | `inventory`       | `inventory.placement-rule`             |
| Kiosk Profile (time clock)   | `hr`              | `hr.kiosk-profile`                     |
| Kiosk Profile (warehouse)    | `inventory`       | `inventory.kiosk-profile`              |
| Kiosk Profile (shop floor)   | `manufacturing`   | `manufacturing.kiosk-profile`          |
| Mail Rule Described in Words | `mail`            | `mail.describe-rule`                   |
| Create Equipment Category    | `operations`      | `operations.create-equipment-category` |

## Settings that send messages outside the company

Nothing BlindFab sends on its own to customers, suppliers or job candidates is on until the company
turns it on. Turning one of these on means BlindFab will start writing to those people by itself,
so say that plainly in the proposal summary and make sure the person means it:

- **Overdue Invoice Reminders** email customers about unpaid invoices on the days chosen.
- **Recruiting Settings** can send application confirmations, interview invitations and rejection
  notices to candidates.

## People, roles and permissions

If `find_actions` lists no action for inviting people, roles or permissions, use `read_help` and
walk the person through **Settings → Members** and **Settings → Roles** in BlindFab. Changes to roles
and permissions are always proposed on their own when they are available here.

## Good habits

- Explain what a setting does before changing it, in the words BlindFab's screens use.
- Keep every value the person did not ask to change.
- After applying, say where the setting lives in BlindFab so the person can find it again.
