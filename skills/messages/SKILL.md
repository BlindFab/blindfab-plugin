---
name: messages
description: Use when the person asks about the company's email, texts, calls or chat in BlindFab, such as finding what a customer wrote, summing up a conversation, drafting a reply, or setting up a mail rule that files, archives, marks read or silences certain emails.
---

# Messages in BlindFab

Read the `blindfab` skill first.

## Finding and summing up conversations

- `search_records` finds emails, texts, calls and notes by a name, an address, a phone number or a
  phrase. `read_record` reads the whole conversation, oldest first.
- Sum up who said what and when, what was asked, and what is still waiting for an answer. Give the
  link so the person can reply from BlindFab.

## Drafting replies

Write the draft in the chat in the company's tone, and keep the facts to what the records say.

Sending is a change like any other. If `find_actions` lists an action that sends the message, it is
proposed on its own, the person approves it, and then:

- an email keeps BlindFab's few seconds to undo the send, and after that it is gone;
- a text message cannot be taken back at all.

If `find_actions` lists no sending action, give the person the draft to send from BlindFab.

## Mail rules

**Mail Rule Described in Words** (`mail.describe-rule`, module `mail`) sorts incoming email by a
description in plain words: "newsletters and promotions", "automatic delivery notices".

- It needs the mailbox, a rule name, a description of the emails it is for, and what it does: mark
  as spam, archive, mark as read, or skip the notification.
- It can apply only to people nobody in the company has written to before.
- Before proposing, ask for an example or two of emails it should catch and one it should not, and
  put them in the description.
