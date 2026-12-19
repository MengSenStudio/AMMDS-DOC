---
title: Logistics: Track Shipments and Proof of Delivery
sidebar_label: Logistics
description: How to use "Store → Logistics" in the admin area — subscribe to a waybill, read its tracking and status, estimated delivery, route map, and upload proof-of-delivery photos; it depends on the SF Express and AMap integrations, with polling, notifications, auto-archiving and privacy-masking rules.
sidebar_position: 2
---

# Logistics: Track Shipments and Proof of Delivery

Logistics is a **personal shipment-tracking centre** in the admin area. You enter "provider + waybill number (+ a phone number for verification)", and AMMDS periodically queries that shipment's tracking, advances its status, gives an estimated delivery, and notifies you of new progress.

It lives **only in the admin area** (Store → Logistics); the public store has **no** logistics entrance. It is a pure "query" model — it does **not** place orders, print labels, cancel shipments, settle freight, or manage a sender account system. All data stays on your own machine.

> **Waybill number**: the tracking number a courier assigns to a parcel, e.g. SF's `SF5176881733233`. The system uses it to fetch tracking from the provider.

## Where to open it

In the left menu: **Store → Logistics** (order in the menu: Orders → Logistics → Cart). The top shows four stats — All / In transit / Delivering / Done — and the top-right has search, a direction filter, a status filter and refresh.

:::note[Not an extension of store orders]
The v2 store is now a read-only official-store entrance. Logistics is a separate "I subscribe to waybill numbers to follow them" feature — you can track any shipment, not just what you bought here.
:::

## Subscribing to a shipment

Tap "Subscribe to a shipment" and fill the minimum:

| Field | Notes |
| --- | --- |
| Provider | The dropdown lists connected providers (currently SF Express); typing a number auto-detects and **preselects** the provider, but you can still change it |
| Waybill number | Required, 4–64 letters/digits/hyphens; spaces stripped and upper-cased before storing |
| Phone number | An 11-digit full number, used for **shipment verification** and **estimated delivery**; type it or pick from past shipments |
| Direction | Inbound (default) or outbound; affects only display and filtering |
| Note | Optional, for yourself |

One combination of "user + provider + waybill" can exist only once. After you confirm, the system **queries once right away**, then enters periodic polling. Alias, sender/recipient and origin/destination go in "Edit".

## Reading status and direction

Each shipment has one standard status:

| Status | Meaning | Terminal? |
| --- | --- | --- |
| Pending pickup | No tracking yet | No |
| Picked up | Courier has the parcel | No |
| In transit | Moving between hubs | No |
| Out for delivery | With the delivery courier | No |
| Signed | Received / delivered | **Yes** |
| Exception | Voided, delivery-exception, etc. | No |
| Cancelled | Cancelled | **Yes** |

"Signed / Cancelled" are **terminal**: polling stops, but the data is kept permanently and can still be refreshed or deleted manually.

Each row shows: waybill (an "Archived" tag after delivery), phone (a "Verified / Unverified" tag), direction, status, latest update, estimated delivery, and actions. **Verified** = a phone number is set and the last query succeeded; otherwise it shows "Unverified".

## Estimated delivery

Only shipments that are **not terminal** and have a **full phone number** get an estimated delivery time. If it can't be fetched, that column just stays empty — your tracking still works.

## Tracking, map, profile, proof of delivery

Clicking a row opens a right-side drawer with four tabs; its action bar is fixed to Refresh / Edit / Delete. Clicking "Tracking" in the row opens the map dialog on its own.

- **Tracking**: nodes in time order. If the last query failed, it shows "Last query failed; previous tracking kept" — old nodes aren't lost.
- **Route map**: connects addressable nodes into "origin → nodes → destination", solid lines for travelled route and dashed for estimated links; a parcel pin marks the origin, a truck pin the latest node, a house pin the destination. The map needs an **AMap Web (JS API) key**; without it you're prompted to fill it under "Integration → AMap". SF only returns "origin → current node" tracking (no recipient address), so the destination is taken from the shipment's destination field or your default "frequent address"; if neither exists, no destination pin is drawn.
- **Profile**: provider, direction, waybill number, verification phone (masked as first 3 + `****` + last 4), addresses, sender, recipient, linked order, product info, last query time, notes, and more.
- **Proof of delivery**: tap "Record" to upload delivery photos (JPG / PNG, 1:1 preview, the dialog caps at 9). Confirming "Signed / Delivered" sets the shipment to **Signed** and archives it (stops polling). Photos are stored under `data/images/courier`, separate from product images. Once saved, the row's "Record" entry is hidden.

## Polling, archiving and refresh limits

- The backend scans unarchived, non-terminal shipments every 60 seconds, but the **real query cadence is set by each provider's poll interval** (SF defaults to 30 minutes, configurable 5–1440). The whole thing is governed by the "scheduled-task master switch".
- Signing archives automatically and stops polling; there is no "show archived" toggle — archiving is only shown as a tag.
- Manual refresh has a 15-second minimum interval; too frequent asks you to wait.

## Notifications

You get one notification when tracking is added/changed or the status advances (no notification on the first import). It's a "subscription"-type notification, and exceptions use a warning level. Whether it's actually delivered is decided centrally by **System config → Notification → message types** with "subscribe" ticked; the shipment itself no longer has its own switch.

## The two integration plugins it relies on

- **SF Express** (Integration → SF Express): queries shipment routes through the SF Open Platform. Settings: enable (off by default), customer code, check word, gateway URL, poll interval. When disabled or credentials are incomplete, queries report "not enabled". This plugin page offers only **connection test** and **shipment query** (waybill number + full phone number) — there's no account-info lookup.
- **AMap** (Integration → AMap): the logistics map uses the **Web (JS API) key and its security secret**, which are different from the **Web-service key** used by the dashboard weather card. See [AMap and other tools](../../integration/auxiliary.md).

## If something goes wrong

- **Stuck at "Pending pickup / no tracking"**: check the waybill number and provider; sandbox and production numbers can't be mixed; wait for the provider or use "Query now".
- **"Verified" flips to "Unverified"**: usually the last query failed — read the "Last query failed" reason.
- **Estimated delivery always empty**: no full phone number, or the shipment is already terminal.
- **Map blank / missing-key prompt**: add the Web (JS API) key and secret under "Integration → AMap"; nodes without any address can't be plotted.
- **No logistics notifications**: confirm the notification master switch is on and the "subscribe" message type is ticked.

## Next

- [Profile and store](./overview.md)
- [Push to your phone](../../integration/notification.md)
- [AMap and other tools](../../integration/auxiliary.md)
