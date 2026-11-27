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
3. Call the area's preview tool with no values to see today's values. Tell the person what is set
   now before suggesting anything.
4. Propose one area at a time, so each proposal is easy to read and to undo.

## Settings BlindFab can change from here today

The person may not have permission for all of these, and new ones are added over time: use the
preview tools that exist. Each has a matching apply tool.

| Area                         | Preview tool                                   |
| ---------------------------- | ---------------------------------------------- |
| Human Resources Settings     | `preview_hr_settings`                          |
| Recruiting Settings          | `preview_recruiting_settings`                  |
| Purchasing Settings          | `preview_purchasing_settings`                  |
| Sales Lead Capture           | `preview_sales_lead_capture`                   |
| Customer Portal Settings     | `preview_customer_portal_settings`             |
| Accounting Posting           | `preview_accounting_posting`                   |
| Overdue Invoice Reminders    | `preview_accounting_reminders`                 |
| Product Naming               | `preview_inventory_product_naming`             |
| Placement Rule               | `preview_inventory_placement_rule`             |
| Kiosk Profile (time clock)   | `preview_hr_kiosk_profile`                     |
| Kiosk Profile (warehouse)    | `preview_inventory_kiosk_profile`              |
| Kiosk Profile (shop floor)   | `preview_manufacturing_kiosk_profile`          |
| Mail Rule Described in Words | `preview_mail_describe_rule`                   |
| Create Equipment Category    | `preview_operations_create_equipment_category` |

## Settings that send messages outside the company

Nothing BlindFab sends on its own to customers, suppliers or job candidates is on until the company
turns it on. Turning one of these on means BlindFab will start writing to those people by itself,
so say that plainly in the proposal summary and make sure the person means it:

- **Overdue Invoice Reminders** email customers about unpaid invoices on the days chosen.
- **Recruiting Settings** can send application confirmations, interview invitations and rejection
  notices to candidates.

## People, roles and permissions

If no preview tool exists for inviting people, roles or permissions, use `read_help` and
walk the person through **Settings → Members** and **Settings → Roles** in BlindFab. Changes to roles
and permissions are always proposed on their own when they are available here.

## Good habits

- Explain what a setting does before changing it, in the words BlindFab's screens use.
- Keep every value the person did not ask to change.
- After applying, say where the setting lives in BlindFab so the person can find it again.
