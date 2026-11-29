# BlindFab for Claude, ChatGPT, Codex, Grok Bot and Cursor

BlindFab is business software for custom window covering companies. It runs a company's
operations: sales, quotes and orders, products and inventory,
manufacturing, purchasing, accounting, people and HR, and the company's email, texts and calls.
This plugin connects your AI app to the BlindFab companies you work in, so you can ask about your
records and make changes from the chat.

## What you can do

- Find and read your company's records: customers, dealers, leads, quotes, orders, products, stock,
  invoices, bills, emails, texts, calls, files and notes, and a product's stock on hand.
- Ask how something works in BlindFab and get the steps from BlindFab's own Help.
- Run checks that find problems in your records, with the fix each one suggests.
- Ask for a change. BlindFab prepares a proposal showing each record before and after, and nothing
  changes until you confirm it in the chat, unless your company lets its AI make that kind of change
  on its own. Money leaving the company, and people and access, always wait for you. Most changes
  can be undone from the chat or in BlindFab.

## What is in this plugin

- **The BlindFab connector**, at `https://app.blindfab.ca/api/public/mcp`. It is BlindFab's own
  server. You sign in to BlindFab when you connect, and you pick the companies the app may use.
- **Skills** that teach the AI how to work in BlindFab: the find, look, propose, confirm and apply
  steps for every change, and guidance for company setup, daily work, sales, inventory, accounting
  and messages. In Claude a small set of tools reaches every change by its id; in ChatGPT, Codex,
  Grok Bot, Cursor and other apps each change has its own preview and apply tool.

The plugin contains no code that runs on your computer. Everything it reads or changes goes between
your AI app and BlindFab's server, signed in as you.

## Before you connect

- Your company must allow outside AI apps. An Owner or Admin turns this on in BlindFab under
  **Settings → AI → Outside AI Apps**. It is off in every company until someone turns it on.
- You need the **Connect an Outside AI App** permission. Owners and Admins have it; others can get it
  under **Settings → Roles**.

## Install

**Claude:** find BlindFab in Claude's plugin directory, or add BlindFab as a custom connector
with the address `https://app.blindfab.ca/api/public/mcp`. In Claude Code, add this repository
as a plugin marketplace and install the `blindfab` plugin:

```
/plugin marketplace add BlindFab/blindfab-plugin
/plugin install blindfab@blindfab
```

**ChatGPT and Codex:** find BlindFab in the ChatGPT apps and plugins directory and connect it.

**Grok Bot and Cursor:** find BlindFab in the plugin marketplace and install it, or add a custom
connector of the kind Remote HTTPS with the server address `https://app.blindfab.ca/api/public/mcp`
and no client id.

Connecting opens BlindFab's sign-in. Sign in, tick the companies the app may work in, and approve.

## Your data and your control

- The app works with exactly your BlindFab permissions, and only in the companies you picked.
- Your company's AI privacy settings decide which kinds of records the app can read.
- The connection never permanently deletes anything and never sees passwords.
- Changes to money, sign-offs, roles and permissions, and messages to people outside the company are
  always proposed on their own. A text message can't be taken back once sent.
- Every change shows in your company's history as made by you, using the AI app.
- Disconnect any time in BlindFab under **Settings → Account → Security → Connected AI Apps**, or for
  everyone in the company under **Settings → AI → Outside AI Apps**.

Privacy policy: https://blindfab.ca/privacy · Terms: https://blindfab.ca/terms-of-service

## Help

Email info@blindfab.ca or visit https://blindfab.ca/support.

## License

MIT. See [LICENSE](LICENSE).
