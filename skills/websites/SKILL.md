---
name: websites
description: Use when the person wants to look at or change their company's website kept in BlindFab, such as changing words, pictures, pages, colours or code, adding a page, fixing what the checks found, seeing a preview, or getting a change published.
---

# The company's websites in BlindFab

Read the `blindfab` skill first.

BlindFab keeps each company website as code (a React website built with Vite) and hosts it. Every
change is saved as a numbered version. The latest version is the draft; one version is live.
Only a person in BlindFab publishes a version. From here you can ask them to.

## Find the website and read it

1. Call `list_websites`. Each website comes with its id, its address, its latest version (the
   draft) and the live version, each with its id and number. If the company has several websites
   and the person has not said which, ask.
2. Call `read_website_files` with the website's id and no paths to list its files, then with the
   paths you need (up to 50 at a time) to read them. Without a version id it reads the draft.
3. Call `search_website_files` to find where words, a component or a class name appear.

Pages live under `src/pages/`, and the blocks the pages are made of come from BlindFab's blocks
package. Company facts such as products, reviews and the phone number come from BlindFab when the
website is built: change those in BlindFab, not in the code.

## Change it

- Call `change_website_files` with the id of the version you read, a one-line summary
  in plain words ("Darker zebra banner"), and every file you change: its whole new text, or
  "remove". Send all the files of one change in one call, so they become one version.
- It saves a new draft version, recorded as made by the person through this app. The live website
  does not change, and the person can undo or restore any version in BlindFab.
- Never put a secret key (a payment, email or API key) in a file: it is refused, and a person adds
  it in BlindFab under the website's secret keys. Installed packages and build output are never
  kept, so leave them out.
- If the answer says the version needs a merge, someone changed the same files since the version
  you started from. Read the latest version and make the change again from it.

## Check it

- `get_website_preview` gives the version's preview address once it is built (usually a minute
  or two) and says if its build failed, with the reason. A failed build is often fixed
  automatically; read the latest version before changing it again.
- `read_website_checks` lists what to fix before publishing: broken links, pictures without
  descriptions, missing search titles, secret keys in files, and speed and other scores against the
  live version. Offer to fix what it found, as a new change.

## Get it published

Show the person the preview and what the checks found. When they want it live, call
`ask_to_publish_website` with the version's id and, if useful, a short note. The request appears in
BlindFab with the version's checks; a person who may publish websites publishes or declines it,
from the website or from their notification. Tell the person that, and never say the website is
published until BlindFab says so.

## When it refuses

- The person needs the **Edit Website Code** permission to read file contents and change files.
- A company can keep outside AI apps out of its websites under **Settings → AI**. Then the change is
  made in BlindFab's own website studio instead.
- A version that is not built yet, already live, older than the live one, or holding a secret key
  cannot be asked for.
