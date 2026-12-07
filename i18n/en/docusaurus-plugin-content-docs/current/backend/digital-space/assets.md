---
title: "Digital Assets: Websites, Bookmarks, and Passwords"
sidebar_label: "Digital Assets"
description: "How to use the Websites, Bookmarks, and Passwords pages under \"Digital Space → Digital Assets\": site info and auto-fetch, browser bookmark import/export, the weak link between site / bookmark / password, and password encryption, 2FA, generator, and the consequence of losing the key."
---

# Digital Assets: Websites, Bookmarks, and Passwords

This section is in the admin menu under **Digital Space → Digital Assets**, with three cooperating pages: **Websites** is the unified site archive, **Bookmarks** collects URLs like a browser, and **Passwords** stores accounts and 2FA encrypted. The three are "weakly linked" — bookmarks and passwords can point to a site, but **deleting a site won't affect them**. This area is visible only to logged-in admins, and passwords are stored encrypted, never sent out.

> **Website**: an archive of a site, recording its name, URL, icon, and thumbnail. Bookmarks and passwords can attach to a site.

> **Weak link**: a bookmark / password records "which site it belongs to", but if the site is deleted, these records only **lose the reference** and are not deleted.

> **2FA / TOTP**: a type of two-factor dynamic code, usually 6 digits, refreshed every 30 seconds, computed from a key (Base32).

## 1. Websites

Open **Digital Space → Digital Assets → Websites**. Top stats: **Total sites, With bookmarks, With passwords**. Search by name, URL, or description; switch card / table view; sort by recently added / updated / name A-Z.

Columns: site, URL, description, bookmarks (how many), passwords (how many), updated time.

### Add / edit a site

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Site name | Required | e.g. "GitHub" |
| Site URL | Required | e.g. `https://github.com` |
| Description | Optional | A one-line note of its purpose, to help searching later |
| Logo / Thumbnail | Optional | Enter an image URL, or click / drag to upload |
| Auto-fetch | A button | After filling the URL, it grabs the title, description, icon, and share image, **filling only empty fields, never overwriting what you typed** |

The site's detail page lists "linked bookmarks" and "linked passwords" below, and lets you add a bookmark / password right there.

:::note[Deleting a site ≠ deleting bookmarks / passwords]
Deleting a site says "linked bookmarks and passwords won't be deleted, they'll only lose the reference". Batch delete is the same. Conversely, bookmarks and passwords don't disappear just because you deleted the site.
:::

## 2. Bookmarks

Open **Digital Space → Digital Assets → Bookmarks**. Left is the bookmark directory (folder tree) + "All bookmarks"; right is the bookmark list. Top stats: **Total bookmarks, Folders, Linked sites**. Search by name, URL, or description; switch card / table; sort by manual order / recently added / name A-Z.

### Build folders and bookmarks like a browser

- **Folders**: create / edit / rename / delete folders, with parent folders for hierarchy. Folder types:

| Type | Purpose |
| --- | --- |
| Normal folder | Everyday grouping |
| Bookmarks bar | Maps to the browser's "Bookmarks bar" — **only top-level folders** can be set to this |
| Other bookmarks | Maps to the browser's "Other bookmarks" — also top-level only |

  When exported to a browser, these markers are written back to the right place. Deleting a folder **also deletes the bookmarks inside** (the dialog tells you how many), not undoable.

- **Bookmarks**: create / edit a bookmark with name (required), URL (required), description, icon, thumbnail, and folder. After the URL, "Auto-fetch" grabs title / description / icon / thumbnail (empty fields only). On save it **auto-links to an existing site by hostname**; multiple bookmarks of the same name go under the same site. Supports "Move" to another folder and "View linked passwords".

### Import / export browser bookmarks

| Operation | Notes |
| --- | --- |
| Import | Supports `bookmarks_*.html` exported from **Chrome, Edge, Firefox**. Folder hierarchy, order, icons, and descriptions are all preserved. Import mode is one of two: **Merge** (add without touching existing) or **Replace** (delete all existing bookmarks and folders first, then write — **not undoable**). "Auto-create sites" can be checked: when on, bookmarks not matching an existing site create one by hostname; when off, only existing sites are linked. |
| Export | Exports to an HTML bookmark file a browser can re-import |

After import it reports a result: folders created / merged, bookmarks imported / skipped, sites created / linked, and which items failed.

## 3. Passwords

Open **Digital Space → Digital Assets → Passwords**. This is the most sensitive of the three: **password plaintext is stored encrypted; the list shows only a summary, and only the detail decrypts on demand.**

Top stats: **Total entries, With 2FA configured, Linked sites**. Search by name, username, URL, or note; filter by site; sort by recently updated / added / name A-Z. Columns: entry, site, username, password, capability (marks 2FA / QR / N keys), updated time.

### Add / edit a password entry

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Entry name | Required | e.g. "GitHub main account" |
| Username / account | Optional | Email, phone, or username |
| Password | Optional | Can be left blank; click "Generate" to make one |
| Linked site | Pick one | Once chosen, you can one-click "fill site URL" |
| Site URL | Optional | e.g. the login page URL |
| Notes | Optional | Security hints, recovery methods, etc. |

**Password generator**: pick character count and whether to include digits / symbols; click refresh to generate, then "Use password" to fill it back, or copy. It gives a "Weak / Medium / Strong" strength hint.

### Two-factor authentication (2FA)

You can attach 2FA to a password entry; once saved it **computes the current code live**, like an authenticator app:

- Enter the **2FA key**: paste a Base32 key, or a whole `otpauth://totp/...` link (click "Parse link" to split issuer, account, etc.).
- Or **upload a 2FA QR image** (PNG / JPG); if recognized, the 2FA info is auto-filled; if not, the image is stored and you enter the key manually.
- Advanced fields: **digits, period (seconds), algorithm**, defaults follow common standards.
- After saving, the detail's "current code" shows the live code and "N seconds remaining".

### Extra keys

Beyond the login password, one entry can hold multiple **extra keys**: recovery codes, API keys, SSH private keys, etc., as name + content pairs. These contents are **also stored encrypted**. The list's "capability" column shows "N keys".

:::warning[The vault's key lives in data/secret]
Passwords and 2FA keys are encrypted/decrypted by a key file under `data/secret/` in the program directory. If this key file is **lost or replaced**, the original passwords **cannot be decrypted**, and the page shows "vault key unavailable". So back up `data/secret/` together with `db/` — lose the backup and the password entries are effectively locked. See [Backup and Restore](../system/backup-restore.md).
:::

## How the three work together

```mermaid
flowchart LR
    W["Websites (site archive)<br/>name/URL/icon"] -.weak ref.-> B["Bookmarks<br/>URL/folder/browser import"]
    W -.weak ref.-> P["Passwords<br/>account/encrypted password/2FA/keys"]
    B -.auto-link by host.-> W
    P -.fill URL from site.-> W
```

- First set up the sites you visit often (or let them auto-create during bookmark import).
- **Bookmarks** attach to sites by hostname; **Passwords** linked to a site can auto-fill its URL.
- Deleting a site only removes the reference; bookmarks and passwords remain — clean sites freely.

## Field reference (quick check)

| Field | What to fill | If missing / wrong |
| --- | --- | --- |
| Site · Name / URL | Both required | Can't submit without one |
| Auto-fetch | Fill URL first, then click | Fills empty fields only, won't overwrite what you wrote; a wrong URL fetches nothing |
| Bookmark · folder type | Bookmarks bar / Other bookmarks only on **top-level** folders | Setting them on non-top-level folders is meaningless; export handles them per Chrome's rules |
| Bookmark · Replace import | One of two, choose carefully | Deletes all existing bookmarks and folders first, **not undoable** |
| Password · plaintext | Not shown in list | Only the detail decrypts on demand; the list gives only a summary |
| 2FA · key | Base32 or otpauth link, or upload QR | If recognition fails, the image is saved and it asks you to enter the key manually |
| Password · data/secret | Back up with the database | Losing / replacing the key means original passwords can't be decrypted |

## When something goes wrong

- **Site wasn't auto-created after bookmark import**: you didn't check "Auto-create sites", so it only links existing sites. Re-import and check it, or create the site first.
- **Can't open password detail / "key unavailable"**: the key file under `data/secret/` is lost or replaced. Only recovering that key directory can decrypt; otherwise the entries can't be restored — reset them.
- **Worried bookmarks/passwords vanish after deleting a site**: they won't; only the reference is removed (see above).
- **2FA code doesn't match the site's**: check that algorithm, digits, and period match the site; most use defaults (SHA-1 / 6 / 30s).
- **Auto-fetch got no icon**: the site may have no share image / favicon, or requires network access. Enter the URL or upload an icon manually.

## See also

- [Schedule: Calendar and To-Do](./schedule.md)
- [Contacts: Address Book, Relationship Graph, and Services](./contacts.md)
- [Life Archive](../life-archive.md)
- [Backup and Restore](../system/backup-restore.md)
