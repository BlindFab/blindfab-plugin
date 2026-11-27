---
name: blindfab
description: Use whenever the person asks about their BlindFab company or wants something done in BlindFab, such as finding a customer, order, quote, product, stock, invoice, bill, email, text, call, file or note, changing a setting, posting in the books, or setting up a company. Explains how the BlindFab tools fit together, how a change is proposed, approved and undone, and what the connection will never do. Read it before the first BlindFab tool call in a conversation.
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
- The company's AI privacy settings decide which kinds of records you can read. If something the
  person expects is not there, say the company may keep that kind of record out of AI. Never guess
  at what it says.
- `read_help` answers "how do I…" questions from BlindFab's own Help. Use it when the person wants
  to do something in the BlindFab app themselves, or when you cannot make the change for them.

## Making a change: find, look up, propose, confirm, apply

Nothing in BlindFab changes until the person approves it in this chat.

1. **Find the action.** Call `find_actions` with a module, a few words, or both (for example
   module `accounting` with words "journal entry"). With many actions and no filter it answers with
   the list of modules; ask again with one. Only the actions it lists exist for this person. Never
   invent an action, a field or a check.
2. **Look it up.** Call `look_up_action` with the action id and words naming the record the change
   is about (an employee, a product, a rule, a bill). It returns today's values and the choices the
   person may pick from. If more than one record matches, ask which.
3. **Propose.** Call `propose_changes` once with every change the person asked for. Send only the
   action's listed fields, and keep every value the person did not ask to change. If a detail is
   missing (an amount, a date, which account), ask for it instead of guessing.
4. **Show the proposal.** Tell the person, in plain words, what will change: each record, the value
   before and the value after. Mention anything the proposal says about what it will affect.
5. **Wait for a clear yes** to that proposal. Then call `apply_proposal`. A yes to one proposal never
   covers another one. If the person changes their mind, propose again.
6. **Report what happened** and that it can be undone, unless it sent a message.

If time has passed since you proposed, call `read_proposal` before applying: a proposal can expire,
or the record can change underneath it. When it has, look up and propose again.

Some changes are always proposed on their own, so the person approves each one separately: money,
sign-offs, roles and permissions, and messages to people outside the company. Expect several
proposals when the person asks for several of these at once.

## Undo

`undo_proposal` puts back what an applied proposal changed. It is refused when the record has
changed since, or when the proposal sent a message to someone outside the company. A text message
can never be taken back; an email has only BlindFab's few seconds to undo the send.

## Checks

Some modules have checks: reads that find problems in the company's records, each reported with
its evidence and the fix it feeds. `find_actions` lists them beside the actions. `run_check` runs
one and changes nothing. A fix still goes through the same propose, confirm, apply steps.

## When BlindFab can't do it from here

The actions available grow over time. When `find_actions` lists nothing for what the person wants,
say that BlindFab can't make that change from here yet, then use `read_help` to tell them how to
do it in the BlindFab app. Never get close with a different action that was not made for the job.

If a tool refuses because of a permission, the person's role does not allow that change. Tell them
an Owner or Admin can change roles under **Settings → Roles**.

## What the connection never does

- It never permanently deletes anything. Removing a record in BlindFab archives it.
- It never sees, sets or resets passwords.
- It never works in a company that has turned outside AI apps off, or beyond the person's own
  permissions.
- It never applies a change without the person's yes in this chat.

Each connection may make up to 600 requests an hour in each company. Plan bulk work so it fits, and
put related changes into one proposal.

## How to talk about BlindFab

- Use the names, numbers and labels the person sees in BlindFab: "Order 10452 for Smith Blinds",
  not a record id. Show ids only when the person asks for them.
- Give quantities and amounts in the units and currency BlindFab returns. If you convert a unit,
  say so.
- Every change you apply shows in the company's history as made by this person, using this AI app.
