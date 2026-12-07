---
title: "Schedule: Calendar and To-Do"
sidebar_label: "Schedule"
description: "How to use the Calendar and To-Do pages under \"Digital Space → Schedule\": four views, recurrence rules, reminders, iCalendar import/export, external calendar subscriptions, plus to-do priorities, statuses, and due rules."
---

# Schedule: Calendar and To-Do

Schedule lives in the admin menu under **Digital Space → Schedule**, with two pages: **Calendar** and **To-Do**. Calendar manages "what happens when"; To-Do manages "what's not done yet". Both share the same concepts of "calendar / category / recurrence rule", so learn one and you've basically learned the other.

This whole area is visible only to people logged into the admin. It has no front-site entry, and the data stays only in your own AMMDS.

> **Calendar**: a container that holds events, like "Work" or "Family". You can create several, color-code them, and filter lists/views by calendar. Each calendar holds a number of events.

> **Event**: a record on a calendar, with a start and end time, optional recurrence, and optional reminders.

> **To-Do**: something to do but not yet finished, focused on "done or not" and "when due", rather than a specific time slot like an event.

> **RRULE**: a standard international way to express "recurrence", like `FREQ=WEEKLY;BYDAY=MO,WE` (repeat every Monday and Wednesday). The page offers quick options; you rarely need to write it by hand.

## 1. Calendar

Open **Digital Space → Schedule → Calendar**. Four stats cards sit at the top, a calendar rail on the left, and the calendar body on the right.

| Stat card | What it counts |
| --- | --- |
| Total events | Number of all events |
| Today | Events to attend today (by date) |
| Next 7 days | Events within the next 7 days from today |
| Recurring | Events with a recurrence rule |

### Left rail: managing calendars

- Click a calendar name to filter events by it; **you can select multiple**. "All calendars" applies no filter.
- The first calendar is selected by default. When only one remains, you're told "at least one calendar must be kept" — you can't delete them all.
- Create / edit a calendar with these fields:

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Name | Required | The calendar's name, e.g. "Work" |
| Color | Pick one | Events of this calendar use this color in views |
| Description | Optional | A one-line note, optional |
| Sort order | Number | Controls the calendar's position in the list |
| Show in sidebar | On / off | When off, the calendar shows as "Hidden" in the rail |

- Deleting a calendar **also deletes all its events**; the dialog states "this action cannot be undone" — think before you act.

### Right body: four views

The toolbar switches among **Month / Week / Day / List**, plus "Today", "New event", "Import", "Export", and a search box (searches **title, location, or description**).

| View | What it shows | Notes |
| --- | --- | --- |
| Month | The whole month's layout | Days that overflow show "N more"; all-day events listed separately |
| Week / Day | A time axis for one week or day | Shows "No events" when there are none |
| List | A one-by-one list, clearest | Top shows "N events total"; columns are title, calendar, start/end time, location, recurring, actions |

Cancelled events carry a "Cancelled" tag. Each can be viewed, edited, or deleted.

### Create / edit an event

Click "New event", or edit an existing one; the dialog fills three sections:

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Calendar | Required, dropdown | Which calendar the event belongs to and its color; a **subscribed** calendar can't be edited here |
| Title | Required | What the event is called |
| All day | On / off | When on, only the day is recorded, not the clock time |
| Start / End | Pick date (and time if not all-day) | **End must be later than start**, or you can't submit |
| Time zone | Defaults to the local time zone | Affects display and calculation |
| Location | Optional | — |
| Description | Optional | Detail text |
| Categories | Optional | Press Enter after typing to add; multiple allowed |
| Recurrence | See below | One-time means "Does not repeat" |
| Reminders | Optional | You can add several reminder times |

**Recurrence** offers common options and also allows an advanced RRULE:

| Recurrence | What you can set |
| --- | --- |
| Daily | Interval "every N days" |
| Weekly | Interval "every N weeks" + which days (Mon–Sun) |
| Monthly | Interval "every N months" + which day of month |
| Yearly | Interval "every N years" |
| Custom (advanced) | Write RRULE directly, e.g. `FREQ=WEEKLY;BYDAY=MO,WE` |

All of them let you pick an **end**: never, after N times, or until a date. The quick settings and the advanced RRULE box stay in sync both ways: choose in quick settings and the RRULE updates; edit the RRULE directly and it parses back on blur; rules it can't recognize are kept and submitted as-is.

:::tip[Editing a recurring event asks for scope]
When you "edit" or "delete" an event that belongs to a recurring series, the page asks: **This event only** / **The entire series**. To change just this one, pick "This event only" (it becomes a separately-modified record, shown as "this occurrence was modified individually"); to change it and all future ones, pick "The entire series".
:::

### Reminders

An event can have multiple reminders: **5 / 15 / 30 minutes, 1 hour, or 1 day before**. Reminder times appear in the details; if none, it shows "No reminders".

### Import / export (iCalendar)

- **Export**: writes the calendar's events to a `.ics` file, for backup or moving to another calendar app. With nothing to export it says "No events to export".
- **Import**: accepts only `.ics` files, with a **preview** first, listing total / new / duplicate / invalid, plus each item's title, time/location, matched record, match score, and warnings. You choose which to import, then pick a **duplicate policy**:

| Duplicate policy | Meaning |
| --- | --- |
| Skip duplicates | Leave existing ones untouched |
| Merge into existing | Fold the `.ics` info into the existing record |
| Import as new | Add as a new record regardless of duplicates |

### Subscribe to external calendars

The rail also has "Subscription management", which pulls in others' calendars (holidays, team schedules, etc.) for automatic sync:

| Field | How to fill | Notes |
| --- | --- | --- |
| Subscription URL | A `webcal://...` or `http(s)://...ics` | The URL must directly return iCalendar (`.ics`) content; after entering, "Parse" first shows how many events it recognizes |
| Name | Optional | If blank, uses the subscription source's own name |
| Color | Pick one | — |
| Auto refresh | Manual only / hourly / every 6h / daily / weekly / every N minutes | How often to pull; the "scheduled auto refresh" switch controls whether it runs automatically |
| Show in sidebar | On / off | — |

- Subscribed calendars are **read-only**: events sync from the subscription and can't be edited manually. Their details show source "Subscribed".
- Each subscription has a status: never synced / sync succeeded / sync failed, plus last-sync time and synced event count. You can "Sync now" a single one, or "Sync all". The result tells you how many were **added / updated / removed**.
- **Unsubscribing** deletes the subscription calendar and its synced events; it cannot be undone.

:::note[Relation to "Integration → Radicale"]
Calendar can also connect to CalDAV (Radicale) for two-way sync; when the remote changes, the page refreshes automatically, and conflicts create records for you to handle. Radicale is an optional sync endpoint — without it, the local calendar works fully. See [Messages, RSS, Sharing and Interop](../information/center.md) and [Handy tools that improve recognition](../../integration/auxiliary.md) for related notes.
:::

## 2. To-Do

Open **Digital Space → Schedule → To-Do**. Four stats cards at top: **Pending, Today, Overdue, Completed**.

The toolbar has scope switches (All / Unfinished / Today / Overdue / Completed), filters by **calendar** and "recurring only", and a search by **title or note**.

### To-Do columns

| Column | What it shows |
| --- | --- |
| Done | A checkbox; click to toggle "Completed / Unfinished" |
| Title | The task text |
| Due | The due time; shows "No due date" if none |
| Next due | For recurring to-dos, the next due date |
| Priority | High / Medium / Low / None |
| Categories | The category tags |

Overdue items are tagged "Overdue", recurring ones "Repeat", cancelled ones "Cancelled".

### Create / edit a to-do

| Field | How to fill | Notes / limits |
| --- | --- | --- |
| Title | Required | — |
| Calendar | Dropdown | To-dos also live under a calendar |
| Due date / time | Both optional | You can pick just the date, or add a time |
| Priority | High / Medium / Low / None | — |
| Status | Not started / In progress / Completed / Cancelled | — |
| Categories | Optional, Enter to add | Multiple allowed |
| Note | Optional | — |
| Recurrence | Same set as Calendar | Supports daily / weekly / monthly / yearly / custom RRULE, with end: never / after N times / until a date; a "recurrence summary" explains it in plain words |

Ticking the "Done" checkbox toggles the to-do's status, and shows "To-do status updated".

### Import / export

- **Export**: writes to-dos to a `.ics` file.
- **Import**: accepts only `.ics` files. The file content is **read and parsed in the browser only** (no full upload); click "Preview" to see what can be imported (list with add / merge / skip actions, next-due and status), then "Import" to write. Duplicate handling again has three tiers: **Skip same-UID / Merge into existing / Still create new**. The preview uses a one-time token; if it expires, click "Re-preview" before importing.

:::warning[Deletions are not recoverable]
Calendars, events, and to-dos all confirm before delete, and once confirmed cannot be undone. Before bulk delete, double-check what's selected. To keep a copy, export an `.ics` first.
:::

## Field reference (quick check)

| Field | What to fill | If missing / wrong |
| --- | --- | --- |
| Calendar · Name | Required | Can't save without it |
| Event · Calendar | Must pick one | Can't submit without it; picking a subscribed calendar is rejected (subscribed calendars are read-only) |
| Event · Start / End | End must be later than start | Reversed fails with "End time must be later than start time" |
| Event · Recurrence | As needed, default does not repeat | An RRULE that can't be parsed is submitted as-is; it may not match your intent—check the "recurrence summary" after |
| To-Do · Due date | Optional | Without it, it's treated as no due date and excluded from "Today / Overdue" |
| To-Do · Status | Default not started | Same thing as the "Done" checkbox via a different entry; don't confuse it with recurrence rules |
| Subscription · URL | A `webcal`/`http(s)` URL returning `.ics` | A wrong URL fails "Parse" or sync |
| Subscription · Auto refresh | Pick an interval, or manual only | "Manual only" means you must click "Sync now" yourself |

## When something goes wrong

- **Calendar is blank**: first check whether the selected calendar really has events, or the date range / view switched to a period with none; use "Today" to jump back and re-check.
- **Top search finds nothing**: confirm the keyword matches a title, location, or description; try a fuller phrase.
- **A subscribed calendar won't let me edit**: by design — subscribed events are read-only; to change them, edit the source calendar.
- **Imported `.ics` but nothing changed**: likely the duplicate policy was "Skip duplicates", so existing ones weren't touched. Switch to "Merge" or "Import as new" and import again.
- **Deleted a calendar, its events are gone too**: normal — deleting a calendar also deletes its events. Export `.ics` regularly for important calendars.
- **A to-do shows overdue but you forgot to handle it**: "Overdue" just reflects "due < today"; finish it (tick Done) or adjust the due date.

## See also

- [Life Archive](../life-archive.md)
- [Contacts: Address Book, Relationship Graph, and Services](./contacts.md)
- [Digital Assets: Websites, Bookmarks, and Passwords](./assets.md)
- [FAQ](../../faq.md)
