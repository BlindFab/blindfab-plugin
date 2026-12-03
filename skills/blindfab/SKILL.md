---
name: blindfab
description: Use whenever the person asks about their BlindFab company or wants something done in BlindFab, such as finding a customer, order, quote, product, stock, invoice, bill, email, text, call, file or note, changing a setting, posting in the books, changing the company's website, or setting up a company. Explains how the BlindFab tools fit together, how a change is found, proposed, approved and undone, and what the connection will never do. Read it before the first BlindFab tool call in a conversation.
---

# Working in BlindFab

BlindFab is business software for custom window covering companies. It runs a company's
operations: sales, quotes and orders, products and inventory,
manufacturing, purchasing, accounting, people and HR, and the company's email, texts and calls.
Each company in BlindFab is completely separate, with its own records, people, settings and history.

You work **as the person who connected**, with exactly their permissions and nothing more, and
only in the companies they ticked when they connected.

## Start every conversation the same way

1. Call `list_companies`.
2. If it lists one company, use it. If it lists several and the person has not said which, ask
   them. Never mix records from two companies in one answer or one change.
3. Every other tool takes that company's id. Keep using the same id until the person names
   another company.

If `list_companies` returns no companies, nothing is wrong with the person's question. Either the
company has not allowed outside AI apps, or the person's role cannot connect one. Tell them:

- an Owner or Admin turns on **Allow Outside AI Apps** in BlindFab under
  **Settings → AI → Outside AI Apps**;
- the person needs the **Connect an Outside AI App** permission (Owners and Admins have it; others
  get it under **Settings → Roles**);
- then they reconnect BlindFab in this AI app and tick the company.

## Finding and reading

- `search_records` finds records by words: a customer's name, an order or invoice number, a
  product, a phrase from an email. Search with the words the person would use; try a second
  wording before saying nothing was found.
- `read_record` reads one record that search found. Pass its kind and id exactly as search
  returned them.
- Each result carries a link into BlindFab. Give the person the link when they may want to open the
  record.
- The company's AI privacy settings can keep some kinds of records out of AI apps. When they do,
  `search_records` and `read_record` name those kinds in their answer. Never say a privacy setting
  hid something unless the answer names it: when a record is not found, try other words, or find the
  change that is about it (`find_actions`) and read today's values with `look_up_action`, naming the
  record. Never guess at what a record says.
- `read_stock` reads one product's stock on hand, as its Ownership tab shows it: sealed full units,
  tracked pieces and their measured total. Pass the product's id from a search result.
- `read_help` answers "how do I…" questions from BlindFab's own Help. Use it when the person wants
  to do something in the BlindFab app themselves, or when you cannot make the change for them.

## Making a change: find, look, propose, confirm, apply

Nothing in BlindFab changes until the person approves it in this chat, unless the company has let
its AI make that kind of change on its own in that module. Then the answer says the change was
already applied, and it can still be undone. Money leaving the company, and changes to people and
access, always wait for the person's approval.

Every change has an id made of its module and its name, such as `work.create-reminder`. How you
reach it depends on the app. Look at which BlindFab tools this connection offers.

**If the connection offers `find_actions`** (Claude), every change is reached by its id:

1. **Find it.** Call `find_actions` with a module (such as `accounting` or `inventory`), a few
   words describing the change, or both. Each change comes with its id, its fields and how it is
   approved. Use only the changes and field names it gives; never invent a change or a field.
2. **Look first.** Call `look_up_action` with the change's id. It answers today's values and the
   choices the person may pick from (accounts, profiles, mailboxes). For a change about one record
   (an employee, a rule, a bill), pass words naming it as "about". If more than one record
   matches, ask which.
3. **Propose.** Call `propose_change` with the id and the values the person asked for. A change
   that sends a message outside the company is proposed with `propose_message` instead.
4. **Apply after a yes.** Call `apply_proposal` with the proposal's id, or `send_proposal` for a
   message.

**Otherwise** (ChatGPT, Codex and other apps), every change has its own pair of tools: a preview
tool whose name starts with "preview_" and an apply tool whose name starts with "apply_", followed
by the change's id with each dot and dash turned into an underscore. For example, the change
`work.create-reminder` is `preview_work_create_reminder` and `apply_work_create_reminder`. Only the
tools that exist can be used.

1. **Look first.** Call the change's preview tool with no values. It answers today's values and the
   choices, and takes "about" for a change about one record.
2. **Preview.** Call the same preview tool with the values the person asked for.
3. **Apply after a yes.** Call the matching apply tool with the proposal's id.

Either way:

- Send only the values the person asked to change, and keep everything else as it is. If a detail
  is missing (an amount, a date, which account), ask for it instead of guessing. A proposal writes
  only a proposal unless the company lets its AI go ahead.
- **Show the proposal.** Tell the person, in plain words, what will change: each record, the value
  before and the value after. Mention anything the proposal says about what it will affect.
- **Wait for a clear yes** to that proposal before applying it. A yes to one proposal never covers
  another one. If the person changes their mind, propose again.
- **Report what happened** and that it can be undone, unless it sent a message.

If time has passed since the proposal, call `read_proposal` before applying: a proposal can
expire, or the record can change underneath it. When it has, propose again.

Some changes are always proposed on their own, so the person approves each one separately: money,
sign-offs, roles and permissions, and messages to people outside the company.

## Undo

`undo_proposal` puts back what an applied proposal changed. It is refused when the record has
changed since, or when the proposal sent a message to someone outside the company. A text message
can never be taken back; an email has only BlindFab's few seconds to undo the send.

## Checks

Some modules have checks: reads that find problems in the company's records, each reported with
its evidence and the fix it feeds, such as `inventory.over-full-locations`. A check changes
nothing; a fix still goes through the same find, look, propose, confirm and apply steps. Where the
connection offers `find_actions`, it lists the checks and `run_check` runs one by its id.
Otherwise each check is its own tool whose name starts with "check_", for example
`check_inventory_over_full_locations`.

## The company's websites

Where the connection offers `list_websites` (Claude), it also works on the company's websites,
which BlindFab keeps as code. The `websites` skill says how. In short: `list_websites`, then
`read_website_files` and `search_website_files` to read; `change_website_files` saves the changes
as a new draft version (the live website does not change); `get_website_preview` and
`read_website_checks` say how that version looks and what to fix; and `ask_to_publish_website`
asks a person to publish it. The connection never publishes a website itself.

## When BlindFab can't do it from here

The changes available grow over time. When no change fits what the person wants, say that
BlindFab can't make that change from here yet, then use `read_help` to tell them how to do it in
the BlindFab app. Never get close with a different change that was not made for the job.

If a tool refuses because of a permission, the person's role does not allow that change. Tell them
an Owner or Admin can change roles under **Settings → Roles**.

## What the connection never does

- It never permanently deletes anything. Removing a record in BlindFab archives it.
- It never publishes a website. It can only ask a person in BlindFab to publish one.
- It never sees, sets or resets passwords.
- It never works in a company that has turned outside AI apps off, or beyond the person's own
  permissions.
- It never applies a change without the person's yes in this chat, unless the company has let its
  AI make that kind of change on its own. Money leaving the company, and people and access, always
  wait for the person.

Each connection may make up to 600 requests an hour in each company. Plan bulk work so it fits.

## How to talk about BlindFab

- Use the names, numbers and labels the person sees in BlindFab: "Order 10452 for Smith Blinds",
  not a record id. Show ids only when the person asks for them.
- Give quantities and amounts in the units and currency BlindFab returns. If you convert a unit,
  say so.
- Every change you apply shows in the company's history as made by this person, using this AI app.
