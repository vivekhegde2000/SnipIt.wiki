# SnipIt User Guide

SnipIt keeps the text you reuse every day in one place: shell commands, SQL queries, code, email
templates and canned replies. Find anything in a couple of keystrokes and copy it with one click.

**Open the app:** [simply-snipit.netlify.app](https://simply-snipit.netlify.app/)

There is no sign-up. Your snippets are saved in your browser on this device. Nothing is uploaded.

**Contents**

1. [Your first snippet](#1-your-first-snippet)
2. [Copying a snippet](#2-copying-a-snippet)
3. [Finding snippets](#3-finding-snippets)
4. [Tags and collections](#4-tags-and-collections)
5. [Templates: fill in the blanks](#5-templates-fill-in-the-blanks)
6. [Sharing a snippet](#6-sharing-a-snippet)
7. [Working with many snippets at once](#7-working-with-many-snippets-at-once)
8. [Trash](#8-trash)
9. [Backup and restore](#9-backup-and-restore)
10. [Install and use offline](#10-install-and-use-offline)
11. [Settings](#11-settings)
12. [Keyboard shortcuts](#12-keyboard-shortcuts)
13. [Your data and privacy](#13-your-data-and-privacy)
14. [Questions and troubleshooting](#14-questions-and-troubleshooting)

---

## 1. Your first snippet

Click **New snippet** (or press `N`) and fill in:

| Field       | Required | Notes                                                                                                  |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------ |
| Title       | Yes      | Up to 120 characters.                                                                                  |
| Content     | Yes      | The text you want to copy, up to 100,000 characters. Spaces and line breaks are kept exactly.          |
| Description | No       | A short note to yourself, up to 500 characters.                                                        |
| Language    | No       | 27 choices, from Plain text and Markdown to SQL, Bash, Python and more. Code gets syntax highlighting. |
| Tags        | No       | Up to 20 keywords for filtering. See [Tags](#tags).                                                     |
| Collection  | No       | A folder for related snippets. You can create one right from this field.                               |
| Favorite    | No       | Favorites get their own view in the sidebar.                                                           |

Save with the **Save** button, `Ctrl S` or `Ctrl Enter` (`⌘` on a Mac).

> Tip: to change the language every new snippet starts with, go to **Settings → Editor**.

## 2. Copying a snippet

- Click **Copy** on any snippet card or row.
- Or open a snippet to see it in full and copy from there.
- Or press `Ctrl K`, type a few letters and press `Enter`. The snippet is copied straight away.

SnipIt counts how often you copy each snippet, so you can sort by **Most copied** and the
**Recent** view shows what you used last.

If the snippet is a [template](#5-templates-fill-in-the-blanks), SnipIt first asks you for the values.

## 3. Finding snippets

### Search

Press `/` (or click the search box) and start typing. Search tolerates typos and highlights the
matching text.

### Views

The sidebar (or the bottom bar on a phone) has these views:

| View                   | Shows                                               |
| ---------------------- | --------------------------------------------------- |
| **All snippets** | Everything in your library.                         |
| **Favorites**    | Snippets you starred.                               |
| **Recent**       | The 50 snippets you copied or edited most recently. |
| **Collections**  | Your collections. Open one to see its snippets.     |
| **Trash**        | Deleted snippets, kept for 30 days.                 |

### Filters and sorting

Narrow a list by **language**, **tags** (a snippet must have every tag you pick),
**collection** and **favorites**. Sort by:

- Best match (while searching)
- Recently updated
- Recently used
- Most copied
- Newest first
- Title A–Z

Your search, filters and sort are part of the page address, so you can **bookmark a filtered
view** and come back to it later.

### Grid or list

Use the view switch, or press `V`, to choose between **cards** with a code preview and a compact
**list** that fits many more snippets on screen.

## 4. Tags and collections

### Tags

Tags are tidied up automatically so the same tag is never saved twice in two spellings:

- They become lower case, and spaces become dashes: `My Tag` → `my-tag`.
- A leading `#` is removed: `#Node.JS` → `node.js`.
- Letters, digits and `- _ . + # /` are kept, so `c#`, `c++` and `ci/cd` work.
- A tag can be up to 32 characters long.

Click a tag on any snippet to see every snippet with that tag.

### Collections

A collection groups related snippets, such as "Git", "SQL" or "Customer replies". Each one has
a name, one of 10 colours and an optional emoji icon.

- **Reorder** collections on the Collections page by dragging them with a mouse, by touch or
  with the keyboard.
- **Deleting a collection does not delete its snippets.** They stay in your library without a
  collection. You can **Undo** right after deleting.
- **Export one collection** from its menu to share it or keep it as a separate backup.

## 5. Templates: fill in the blanks

Put `{{name}}` placeholders in a snippet's content:

```
Hi {{name}}, your order {{orderId}} has shipped.
```

When you copy it, SnipIt asks for each value and shows a live preview of the final text.

- **Defaults:** `{{name=there}}` uses "there" when you leave the field empty.
- **Remembered values:** the values you used last time are filled in for you next time
  (saved on this device only).
- **Copy as-is** copies the text with the placeholders still in it.
- Names use letters, digits and `_`, and can't start with a digit. Spaces inside the braces are
  fine: `{{ name }}`.
- Other tools' syntax is left alone, so these are **not** treated as placeholders:
  `{{ user.name }}` (anything with a dot), `${{ github.ref }}` and `{{{raw}}}`.
- One snippet can have up to 30 different placeholders.

## 6. Sharing a snippet

Choose **Share** from a snippet's menu to copy a link. The snippet is packed **into the link
itself**, so nothing is uploaded and the recipient doesn't need an account.

When someone opens the link, they can **copy** the snippet or **save it to their own library**.
If they already have the same snippet, SnipIt offers to open it instead of saving a duplicate.

Good to know:

- **Anyone who has the link can read the snippet.** Don't share links to anything private.
- Very long snippets make very long links, and some chat and email apps cut them off. SnipIt
  warns you when a link is long.

## 7. Working with many snippets at once

Start selecting in any of these ways:

- Click **Select**.
- Shift-click to select a range.
- Press `X` on the focused snippet, or `Ctrl A` to select everything listed.
- On a phone, press and hold a snippet.

Then **move** the selected snippets to a collection, **add or remove tags**, **favorite**,
**export** or **delete** them in one go. Each bulk change can be undone in one step. Press
`Esc` to stop selecting.

## 8. Trash

Deleted snippets go to the **Trash** and stay there for **30 days**. After that they are removed
for good.

In the Trash you can **restore** snippets, **delete them forever** (one, a selection, or
**Empty trash**).

## 9. Backup and restore

Your snippets live only in this browser, so **back up regularly**. If you clear your browser's
site data, or the browser clears it for you, a backup is the only way to get them back.

### Export

Go to **Settings → Backup & restore** to download your whole library as a `.json` file. You can
also export a single collection (from its menu) or a selection of snippets.

SnipIt reminds you when it's time to back up: 14 days after your last backup, or after 3 days if
you have never backed up (once you have at least 5 snippets). You can snooze the reminder for a
week.

### Import

Choose **Import** in Settings, or simply **drop a backup file anywhere on the page**. SnipIt
shows a preview of what will change before anything is saved, and you pick one of two modes:

| Mode                   | What happens                                                                                                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Merge** (safe) | Adds new snippets. When a snippet exists in both, the **more recently edited** version wins. Collections with the same name are combined instead of duplicated. Snippets in the backup that you had since deleted are restored. |
| **Replace**      | Deletes everything in your library and loads the backup instead.                                                                                                                                                                      |

Every snippet in the file is checked before import. Damaged entries are skipped and listed, so
the rest still import. Backup files can be up to 25 MB.

> **Moving to another device or browser:** export on the old one, then import on the new one.

## 10. Install and use offline

SnipIt can be installed like an app. It then opens in its own window, works without internet,
and appears with your other apps.

- **Chrome or Edge (desktop and Android):** click the install icon in the address bar, or go to
  **Settings → Install app**.
- **iPhone and iPad (Safari):** tap **Share**, then **Add to Home Screen**.
- **Safari on a Mac:** choose **File → Add to Dock**.

Once you have opened it, everything works offline. When a new version is available, SnipIt
shows an **Update** prompt. It never reloads on its own, so you won't lose what you're typing.

Right-click (or long-press) the installed app icon for quick links to **New snippet** and
**Favorites**.

## 11. Settings

| Section                      | What you can do                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Appearance**         | Light, dark, or follow your system theme.                                                                                                                                            |
| **Editor**             | The language new snippets start with.                                                                                                                                                |
| **Backup & restore**   | Export and import (see [Backup and restore](#9-backup-and-restore)).                                                                                                                  |
| **Storage**            | See how much space SnipIt uses and whether the browser has agreed to keep its data permanently.                                                                                      |
| **Install app**        | Install SnipIt, or instructions for your browser.                                                                                                                                    |
| **Keyboard shortcuts** | The full shortcut list.                                                                                                                                                              |
| **Danger zone**        | **Delete all data:** permanently removes every snippet, collection, setting and remembered template value from this browser. Your theme choice is kept. Export a backup first. |

## 12. Keyboard shortcuts

On a Mac, use `⌘` instead of `Ctrl`. Press `?` in the app to see this list at any time.

| Action                                                          | Keys                                                      |
| --------------------------------------------------------------- | --------------------------------------------------------- |
| Command palette                                                 | `Ctrl K`                                                |
| Search snippets                                                 | `/`                                                     |
| New snippet                                                     | `N`                                                     |
| Grid or list view                                               | `V`                                                     |
| Show all shortcuts                                              | `?`                                                     |
| Go to All / Favorites / Recent / Collections / Trash / Settings | `G`, then `A` / `F` / `R` / `C` / `T` / `S` |
| Next / previous snippet                                         | `J` / `K`, or the arrow keys                          |
| Focused snippet: open details                                   | `Enter` or `O`                                        |
| Focused snippet: copy / edit                                    | `C` / `E`                                             |
| Focused snippet: favorite / duplicate / delete                  | `F` / `D` / `Del`                                   |
| Select the focused snippet                                      | `X`                                                     |
| Select all listed                                               | `Ctrl A`                                                |
| Select a range                                                  | `Shift` + click                                         |
| Save in the editor                                              | `Ctrl S` or `Ctrl Enter`                              |
| In the command palette: open details instead of copying         | `Ctrl Enter`                                            |
| Close, clear search, or stop selecting                          | `Esc`                                                   |

## 13. Your data and privacy

- **No account, no tracking, no uploads.** Everything is stored in your browser on this device.
- Share links carry the snippet inside the link, after the `#`. That part of a link is never
  sent to any server, but **anyone who has the link can read the snippet**.
- Data on your device is **not encrypted**. Anyone who can use your browser profile can read it,
  so **don't store passwords, API keys or other secrets** in SnipIt.
- SnipIt asks the browser to keep its data permanently, so the browser is less likely to clear
  it when space runs low. Backups are still the only guarantee.

## 14. Questions and troubleshooting

**Can I use my snippets on another computer or phone?**
Not automatically yet. Export a backup on one device and import it on the other. Sync across
devices is planned.

**My snippets disappeared.**
They are stored per browser and per device. Check that you are in the same browser and profile,
and not in a private or incognito window (private windows delete their data when closed). If you
cleared your browsing data, restore your latest backup.

**A share link says it is "damaged or incomplete".**
The link was cut off on the way, often by a chat or email app. Ask for the whole link again, or
ask the sender to export the snippet as a file instead.

**A share link says it was made by a newer version.**
Reload SnipIt to update it, then open the link again.

**I don't see an Install option.**
Not every browser supports installing web apps, and some only offer it after you've used the site
for a moment. See [Install and use offline](#10-install-and-use-offline) for each browser.

**A template field shows text I didn't type.**
That's the value you used last time, or the placeholder's default. Clear the field or type over
it.

---

Developers: see the [[Developer Guide]].