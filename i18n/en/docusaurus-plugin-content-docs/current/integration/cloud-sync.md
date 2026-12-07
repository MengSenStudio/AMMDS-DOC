---
title: "Cloud Sync: Config Backup and Calendar/Contacts Sync"
sidebar_label: "Cloud Sync"
description: "What the WebDAV, S3, Radicale, and 115 items in the \"Integration → Cloud Sync\" group each do: encrypted config backup, business resources to object storage, two-way sync of Digital Space with CalDAV/CardDAV, plus restore strategies and credential handling."
---

# Cloud Sync: Config Backup and Calendar/Contacts Sync

The admin "Integration" menu has a **Cloud Sync** group whose four external services solve three things: **back up configs to a remote** (WebDAV, S3), **put business resources like images into object storage** (S3), and **two-way sync of calendar / contacts / to-dos with devices** (Radicale). 115 is authorized in this group too; its day-to-day use is in the Toolbox, see [Cloud Drive, Tracker Hub, and Fun Test](../backend/toolbox/cloud-and-tracker.md).

> **Config backup**: encrypt "settings-type" data (system config, plugin keys, subscribe rules) into a package to a remote; after reinstalling, just fill back the same address and passphrase to restore in one click, no need to re-enter each item.

> **CalDAV / CardDAV**: the standard protocols for calendar (CalDAV) and contacts (CardDAV). Phone / Thunderbird clients and AMMDS can sync through the same server.

:::note[All optional]
Without Cloud Sync, [Backup and Restore](../backend/system/backup-restore.md) and Digital Space (calendar, contacts, to-do, services) are **fully usable locally**. Cloud Sync only adds remote backup / multi-device sync.
:::

## 1. WebDAV (config backup only)

**Entry: Integration → Cloud Sync → WebDAV.**

WebDAV has one narrow role here: **only encrypted remote config backup**, never images or large data (free quota is small). To store image resources, use S3 below.

### How to configure

| Field | How to fill | Notes / if wrong |
| --- | --- | --- |
| Server URL | e.g. `https://dav.example.com/dav` | Must include the protocol; wrong means unreachable |
| Base path | A directory on the remote | Blank uses the service root directory |
| Username / Password | WebDAV login | Without write permission, backup fails |
| Backup passphrase | Set your own, or "Generate random" | Backups use **AES-256-GCM**; **if the passphrase is lost, the backup can't be recovered**, so store it separately |

After configuring, click "Connection test": it verifies reachability, checks write permission, and auto-creates missing directories.

### What's backed up, and how to restore

- **Module backup management**: tick which "config-type" data to back up. Metadata, images, and movie entries aren't included — deliberate, to keep config backup small enough for limited WebDAV space.
- **Backup and restore**: "Back up now" (with an optional note); the remote list supports preview / restore / download / delete; preview shows app version, config / profile / secret counts, and whether it's encrypted.
- **Restore strategy**, one of three:

| Strategy | Effect |
| --- | --- |
| Merge update | Only fills missing items and differing configs |
| Local first | Only adds configs not present locally, keeping existing local values |
| Remote first | Overwrites local configs with the backup's contents |

:::warning[Restore never touches WebDAV/S3's own connection]
To avoid "overwriting the remote's address/passphrase during restore and thus losing connectivity", **WebDAV's and S3's own connection config (address, account, password, passphrase) are excluded from restore**. When restoring, enter the same passphrase you used when backing up.
:::

## 2. S3 (config backup + image resources)

**Entry: Integration → Cloud Sync → S3.**

S3 does more than WebDAV: both encrypted config backup and **remote storage for business resources**. Compatible with AWS S3, MinIO, Cloudflare R2, Alibaba OSS, Backblaze B2, and other S3-protocol services.

### How to configure

| Field | How to fill | Notes / if wrong |
| --- | --- | --- |
| Endpoint | e.g. `https://s3.amazonaws.com` or your MinIO address | Varies by provider; fill what they give |
| Region / Bucket / Prefix | region, bucket, object-key prefix | Blank prefix = bucket root |
| Access Key / Secret Key | The two keys; not shown again once filled | Wrong means signature failure |
| Public URL | Can set a CDN address | Blank proxies reads through this system |
| Backup passphrase | Set / random | Also AES-256-GCM; **independent from WebDAV's**, may be same or different; lost = unrecoverable |

### Turn on "Store resources to S3"

Once enabled, **newly uploaded images etc. are written to object storage, keeping only a local cache**; reads hit the local cache first, falling back to S3. This saves local disk. Note: it affects only **subsequent** uploads and won't auto-migrate historical images.

### What the connection test does

S3's test is thorough: it verifies connectivity and signing, bucket listing, creates a randomly-named temp bucket, does upload → download-verify → delete-object inside it, then deletes the temp bucket — confirming the permissions backup/restore need. **It never touches your real bucket**, so existing backups are safe.

## 3. Radicale (two-way calendar / contacts sync)

**Entry: Integration → Cloud Sync → Radicale.**

Radicale is an optional **CalDAV / CardDAV server** that two-way syncs AMMDS's [Digital Space](../backend/digital-space/schedule.md) (calendar, to-dos, contacts, services) with your phone / desktop. Without it, these features work fully locally.

### Config and sync scope

1. **Connection**: server URL (with protocol, usually ending in `/`; for sub-path deploys, the full sub-path), username, password (stored server-side, masked; blank keeps the old). Enable "allow self-signed cert" only for self-built HTTPS with a self-signed cert (skips cert validation). Then "Test connection".
2. **Sync strategy**:
   - Master "Enable sync" — when off, local no longer uploads or pulls remote changes, but existing mappings are kept.
   - Scope items: sync **contacts / events / to-dos / services** (keep at least one).
   - **First-sync strategy**: AMMDS first / Radicale first / smart merge. "First" only affects the **default suggestion** on conflict, never directly deleting/overwriting the other side.
   - **Remote-change notify mode**: adaptive check (no callback needed, works behind NAT, slightly slower to detect) or manual only.
   - Retry cap: max retries for a failed sync job; beyond it, it's marked failed.

### Collections, reconcile, and conflicts

- **Collections**: once enabled, it auto-creates a remote collection per local contacts/calendar and uploads existing data; you can also "Discover remote collections" and adjust mappings.
- **First reconcile**: compares remote and local, listing "can create / can match / need confirm / local-only", each with actions (create locally / link / merge / skip); confirm to apply.
- **Conflict handling**: split into contacts / events / to-dos (including "possible duplicate", "field changed on both sides", "one side deleted, other modified"). Each: **keep local / keep remote / merge by field / keep both / ignore**, with local, remote, and baseline snapshots to compare.
- **Deleted on cloud**: AMMDS **trusts local** — a remote delete is only marked, not applied to local, and not auto-re-pushed; you can "push selected / push all" to send local data back up.

:::tip[First time connecting to a phone calendar]
Fill connection → pass test → pick scope (e.g. calendar only first) → generate the first reconcile and confirm mappings → then turn on "Enable sync". Turning everything on at once and skipping reconcile is the surest way to trigger a pile of conflicts.
:::

## 4. 115 Cloud Drive (authorization entry)

115 also lives in the "Cloud Sync" group for **authorization** (access code or scan PKCE). Its actual use — file manager, cloud download, upload, playback, generate `.strm` — is in the Toolbox, see [Cloud Drive, Tracker Hub, and Fun Test](../backend/toolbox/cloud-and-tracker.md). It's a license-gated feature; without the feature, the menu is hidden.

## Guard your keys

All four involve **credentials**: WebDAV / S3 address and account keys, both **backup passphrases**, and Radicale's account password. A few musts:

- **Lost passphrase = unrecoverable backup**; it belongs with the database and `data/secret/`, stored separately.
- Backups contain plugin keys; even though AES-256-GCM encrypted, don't make the remote bucket / directory publicly readable.
- Don't expose the admin address to the public internet; never paste plaintext keys into screenshots, reports, or chats.

## When something goes wrong

- **WebDAV backup reports no permission**: the account lacks write permission, or the path doesn't exist — the connection test auto-creates directories, so run it first.
- **S3 can't connect**: usually endpoint / region / bucket or Access/Secret is wrong, or the account lacks "create bucket, upload, delete" (the test creates a temp bucket).
- **Some configs still missing after restore**: check the restore strategy — use "Merge" or "Local first" to complete, "Remote first" to roll back wholesale.
- **Radicale triggers many conflicts**: no first reconcile done, or the same batch was edited on both sides. Go to "Conflict handling" to confirm each, or switch the first-sync strategy to "Smart merge".
- **Phone can't see AMMDS calendars**: confirm "Enable sync" is on, the scope includes events, and collections are established; check "Sync status" for failed jobs.
- **Worried a cloud delete wipes local**: it won't. A cloud delete is only marked; local data stays, and you push it back only if you choose.

## See also

- [Backup and Restore](../backend/system/backup-restore.md)
- [Digital Space → Schedule](../backend/digital-space/schedule.md)
- [Digital Space → Contacts](../backend/digital-space/contacts.md)
- [Cloud Drive, Tracker Hub, and Fun Test](../backend/toolbox/cloud-and-tracker.md)
- [Integration overview](./overview.md)
