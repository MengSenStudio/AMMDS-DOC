---
title: "Contacts: Address Book, Relationship Graph, and Services"
sidebar_label: "Contacts"
description: "How to use Address Book, Relationship Graph, and Public Services under \"Digital Space → Contacts\": multi-value contact info, groups, vCard import/export, duplicate detection and merge, two-level relationship graph, and classifying/favoriting common service numbers."
---

# Contacts: Address Book, Relationship Graph, and Services

This section is in the admin menu under **Digital Space → Contacts**, with three pages: **Address Book**, **Relationship Graph**, and **Public Services**. The first two work together (store contacts, then view the network); Public Services is an independent list of common numbers. All data stays only in your own AMMDS, visible only to people logged into the admin.

> **Address book**: a container for contacts, like "Contacts / Groups" on a phone. You can create several, color-code them, and filter contacts by it.

> **Contact**: a person in an address book, possibly with multiple phone numbers, emails, and addresses.

> **Related person / relationship**: a link between two contacts, e.g. "Father", "Colleague", used to draw the relationship graph.

> **vCard**: a standard file format for contacts (`.vcf`); phones, Outlook, and Apple Contacts can all export it, and AMMDS can import/export it directly.

## 1. Address Book

Open **Digital Space → Contacts → Address Book**. Four stats cards at top:

| Stat card | What it counts |
| --- | --- |
| Total contacts | Number of all contacts |
| Address books | How many address books exist |
| Added this month | How many contacts added this month |
| Possible duplicate groups | Groups that "look like the same person" |

The left is the "My Address Books" list; the right is the contacts table.

### Left: managing address books (groups)

- Click an address book to switch to only its contacts; "All address books" applies no filter.
- Create / edit: Name (required), Color, Description, Sort order, Show in sidebar.
- Deleting an address book **also deletes its contacts** and cannot be undone; you must keep at least one.

### Right: contact list and details

Columns: name, phones, emails, company / title, groups, updated time. Search by **name, phone, email, or company**, and batch-delete when selected. The "Duplicates" button next to search opens the dedup drawer (see below). Click "View" for a contact's details; "Edit" for the form. The top of the details also offers one-click **view / open relationship graph**.

#### Create / edit a contact

The form is split into Basic, Contact, Other, and Relationships:

| Field | Notes |
| --- | --- |
| Name | Required. Also family, given, middle name, prefix, suffix |
| Address book | Which address book the contact is in |
| Gender | Male / Female |
| Nickname, phonetic | Optional |
| Company, department, title | Organization info |
| Birthday, anniversary | Dates |
| Avatar | Upload an image, **no more than 5 MB**; can be removed |
| Phones / emails / IM / URLs / addresses | All **multi-value**: each carries a "type" (Mobile / Home / Work / Other); click "Add" for more. Addresses further split into state, city, street, postal code, country |
| Categories / groups | Enter to add, multiple |
| Note | Long text |
| Related people | See "Contacts" below |

**Related people** links relationships directly within a contact: pick an existing contact + a relationship type (Father, Mother, Elder Brother, Wife, Colleague, Friend, Partner... or custom such as "Mentor", "Neighbor"). The same person can't be linked twice.

#### My card

You can mark a contact as "My card" to represent yourself; it gets an "Me" tag in lists and the graph. Can be unset anytime.

### Duplicates and merge

Click "Duplicates"; the drawer has **Duplicate groups** and **Merge history**:

- **Duplicate groups**: auto-grouped by "same phone / same email / same name", each group marking which is the primary record.
- Click "Merge" to preview first: primary on the left, the merged record on the right, and below the merged result and **field differences** (which value to use for each). Choose per field, then confirm.
- **Merge history**: lists past merges; each can be **undone** — the merged contact becomes independent again. This is more forgiving than calendar/to-do deletion.

### Import / export (vCard)

- **Export**: supports **vCard 3.0** and **vCard 4.0**.
- **Import**: accepts only `.vcf` files, **preview** first. The preview lists total / new / duplicate / invalid, matched record, score, and warnings, with three duplicate policies: **Skip duplicates / Merge into existing / Import as new**.

## 2. Relationship Graph

Open **Digital Space → Contacts → Relationship Graph** (or click "Relationship graph" in a contact's details).

- Pick a **center contact**, and the graph expands **two levels** of relationships: first their related people, then one more level out.
- Lines are colored by relationship type, with a legend below; you can **filter** by type to draw only some.
- **Clicking any node switches the view to center on that contact**, like browsing outward along the network.
- The graph shows how many **nodes** and **relationships** there are. If the selected center is "My card", its node carries an "Me" tag.
- When read from the other side, it uses the natural reverse label (e.g. the parent line seen from a child shows as the corresponding "child").

:::note[Empty graph]
"That contact has no related people yet" means you haven't linked any relationships for it. First edit its "Related people" in the Address Book, then view the graph. If a center is selected but no lines show, the filter is too narrow—switch to "All".
:::

## 3. Public Services

Public Services is a page of **common service numbers**, such as government hotlines, courier, banks, community, and cloud vendors. It's independent of the address book, only for noting "which number to call".

Top stats: **Total items, Favorited, User categories, Official items**. Browse by category on the left (All / Favorited / Official, plus each category); the right is the item table, searchable by **name, organization, number, or note**.

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Name | Required, ≤128 chars | Service or organization name |
| Category | Optional, can type new | Categories aren't fixed—typing a new one on an item creates it; it disappears when its last item is deleted. Group them yourself: cloud, government, community, bank, courier, etc. |
| Organization | Optional | e.g. "Tencent Cloud", "some sub-district office" |
| Numbers (multiple) | Optional | **Stored exactly as you type, no formatting**; include the area code for landlines, e.g. `010-12345678`, `400-123-4567` |
| Website | Optional | e.g. `https://cloud.tencent.com` |
| Address, tags | Optional | Tags: Enter to add |
| Avatar / Logo | Optional, ≤5 MB | — |
| Favorite | On / off | Favorited ones go under the "Favorited" category |
| Sort | Number, default 0 | Smaller is first |
| Note | Optional | Service content, hours, transfer notes |

The toolbar has a "**Sync official**" button: it pulls built-in official services; synced items go under the "Official" category, counted by the "Official items" stat. Your own additions are "User categories". Batch delete also confirms and cannot be undone.

## Field reference (quick check)

| Field | What to fill | If missing / wrong |
| --- | --- | --- |
| Contact · Name | Required | Can't submit without it |
| Phones / emails / etc. | Each with a type; click "Add" | Won't be added unless you click add |
| Avatar | Image, ≤5 MB | Over 5 MB or non-image fails |
| Service · Number | Write it however you want | No formatting; forget the area code and you must add it yourself |
| Service · Category | Type a new one directly | Categories auto-aggregate from items; there's no separate "new category" entry |
| Merge contacts | Choose per field in the preview | Once merged, undo via "Merge history → Undo merge" |
| Delete address book | — | Deletes its contacts too, not recoverable |

## When something goes wrong

- **Can't find a contact in search**: confirm the keyword matches name, phone, email, or company; try a fuller number or name.
- **Imported `.vcf`, duplicates didn't come in**: likely "Skip duplicates" was chosen, so existing ones weren't touched. To update existing records, switch to "Merge into existing".
- **Relationship graph is empty**: confirm the contact has linked people, then confirm they weren't filtered out by relationship type.
- **Can't find items after "Sync official"**: official items are under the left "Official" category, not your custom ones.
- **Deleted by mistake, want it back**: merges can be undone via "Merge history → Undo"; but **deleting contacts / address books / service items is not recoverable**—export a vCard backup first.

## See also

- [Schedule: Calendar and To-Do](./schedule.md)
- [Digital Assets: Websites, Bookmarks, and Passwords](./assets.md)
- [Life Archive](../life-archive.md)
- [FAQ](../../faq.md)
