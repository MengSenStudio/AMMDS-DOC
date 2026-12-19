---
title: "Cloud Drive, Tracker Hub, and Fun Test"
sidebar_label: "Cloud and Tracker"
description: "The three more independent parts of the Toolbox: 115 Cloud Drive (files, cloud download, upload, playback, generate .strm), Tracker Hub (resource discovery, tracker health, collection and push), and Fun Test Color Bottle (acceptance self-test and result image)."
---

# Cloud Drive, Tracker Hub, and Fun Test

Beyond the batch-processing tools in the [overview](./overview.md), the Toolbox has three more independent parts: **115 Cloud Drive**, **Tracker Hub**, and **Fun Test (Color Bottle)**. Each is its own group, independent of the others; this page covers what each does and what to watch out for.

> **Async task**: click to submit, and it runs in the background; come back to check results in the task list. Collection, probing, transcoding, and uploads in these three parts all work this way.

## 1. 115 Cloud Drive

**Entry: Toolbox → 115 Cloud Drive**, with sub-pages Plugin info, File manager, Cloud download, File upload, Video playback.

:::note[Need the license feature first, and authorization]
- 115 Cloud Drive is **granted by license feature**; without it the menu is hidden and can't be reached.
- Before use, finish authorization under **Integration → Cloud Sync → 115** (supports **access code** and **scan-to-authorize (PKCE)**). Any page that says "115 authorization expired" means go there and re-authorize.
:::

### Plugin info

Start here: it summarizes account status — nickname and user ID, membership level and expiry, **token status** (auth method, bound time, expiry, days left), disk total / used / remaining, and the **cloud download quota**. Quick entries jump to file manager, cloud download, upload, and playback. If no account is bound, it prompts you to authorize first.

### File manager

- Two tabs at top: **Files** and **Recycle Bin**.
- Supports new folder, search by name (up to 40 chars), open / detail / play / copy / move / rename / star / multi-select.
- **Delete moves to the Recycle Bin**, not permanent removal; in the bin you can **restore** or **delete forever** (irrecoverable).
- Each video file can:
  - **Get download link** — note **the link is time-limited, don't share it**;
  - **Generate .strm** — writes the cloud video into `.strm` files; a media server (Jellyfin / Emby) that mounts them can stream directly from 115, generating locally and optionally overwriting same-named files. This keeps the source in the cloud and the library local, using no local space.
- Supports "locate by path": enter a path like `/Movies/2024` or `>Movies>2024` to jump directly.

### Cloud download

"Feed" resources to 115 so it downloads them to your cloud drive. Two tabs:

| Tab | How to submit | Limits |
| --- | --- | --- |
| Link tasks | One download URL per line | **Up to 115 per batch** |
| BT tasks | First pick a `.torrent` from the cloud drive (or upload it via File upload first), parse it, select the files to download, then fill the in-drive save path and add | If the torrent isn't in the drive or was deleted, it errors |

Tasks show status (allocating / downloading / done / failed), progress, name, and add time. You can clear by scope: done / in progress / failed / all.

:::tip[Zero quota is refused outright]
Cloud download requires **offline quota**. When quota is used up, tasks are refused directly (not submitted), and you wait for it to recover — the same rule as pushing to 115 via [Telegram commands](../../integration/telegram-commands.md).
:::

### File upload

Upload local files to 115: pick files, pick a target directory, enter the queue. Each item shows status, size, progress, speed, and can be paused / resumed / retried / removed.

Some behaviors are normal for 115's upload mechanism:

- **Instant upload**: if it matches, it succeeds instantly without a full transfer.
- **Secondary auth**: some files require 115 secondary authentication and a signature to continue.
- **If browser direct upload is blocked by CORS, it automatically switches to backend relay**, which may be slower than direct.
- The check value is computed via SHA1 in a browser Web Worker; very old browsers may fail.
- Size limits: **non-member 5 GiB per file, member 15 GiB**.

### Video playback

Play cloud videos online: enter a file's `pick_code` (or jump from File manager via "Play"), choose resolution, audio track, and subtitles, with resume support (asks "last played to X, continue?").

- Wanting higher resolution than your account allows shows "current account has no permission to play this resolution".
- Without a ready transcode, "Submit transcode" (members and non-members use different transcoding channels); submit, then refresh later.
- If the play URL is empty / expired, re-fetch it.

## 2. Tracker Hub

**Entry: Toolbox → Tracker Hub**, with Overview, Resource library, Tracker, and Jobs. It's a **self-hosted BT resource discovery and management hub**: feed it magnets / hashes / torrents, and it discovers, collects metadata, and evaluates availability via DHT and trackers, then pushes reliable resources to a downloader. The integration-side config is under "Integration → Site Indexer → Tracker Hub"; this is the operating side.

### Overview

One screen for the whole picture: engine status, total / active / candidate resources, tracker count, pending jobs, probe success rate, with DHT nodes, job queue, resource state distribution, metadata completeness, and discovery/metadata trend charts. At the top you can "Discover now" by pasting magnets or hashes. With no data it guides you to submit magnets or import a public tracker list.

### Submit (discover resources)

Supports pasting **Magnet or InfoHash** (accepts 40-char hex, 32-char Base32, and 64-char v2 hashes), or selecting a `.torrent` file (from the server directory, or upload first). After submitting, it reports **accepted / duplicate / invalid** counts.

### Resource library

- Three tabs: **Active resources, Candidate hashes, All**.
- Each shows name, size, seeders / leechers, score, health, state, tags, source, publish date, etc.
- State meanings: **Active** (metadata collected, availability good), **Candidate** (discovered, not yet collected/confirmed), **Stale / Dead / Blocked**.
- Source may be **Magnet, Torrent, DHT sample, DHT peer, Tracker**.
- Actions: view / detail, Scrape now, recollect, push to downloader (choose qBittorrent or Transmission, set save path, tag, pause-after-add), batch collect / block / unblock / delete.
- Sort by score / health / size / most recent. If no downloader is enabled, pushing warns "qBittorrent / Transmission not enabled".

### Tracker management

Maintain the tracker list used for probing / publishing:

| Column | Notes |
| --- | --- |
| Protocol / Type | http / https / udp; public / private / custom |
| Status | Healthy / Degraded / Failing / Quarantined / Unknown / Disabled |
| Avg latency / Success rate | Quality metrics to decide whether to keep using it |
| Enable / Probe | Single, or "quick probe / batch probe", which enters a queue |

Supports **import** of tracker lists (one http/https/udp address per line), and delete (with related records).

### Jobs

Metadata collection, Scrape, availability checks, and tracker probes run as queued jobs with states pending / running / success / failed / canceled, single or batch retry / cancel / delete, showing queue wait and run time. Auto-refresh is on by default and pauses when the page is hidden.

## 3. Fun Test · Color Bottle

**Entry: Toolbox → Fun Test → Color Bottle**. A **self-assessment tool** (adult-oriented, consistent with AMMDS's scope; data stays local).

- Click "Start test", then pick a **game (test set)**; each has a number of questions, labeled with gender (Male / Female) and orientation (S / M).
- Answer with a **slider** for your acceptance of each item, low to high: **Hard limit, Reluctant, Neutral, Curious, Like**; you can also directly mark an item as **NG (hard limit)**.
- On completion it generates a **result image**; the detail shows the image, answer breakdown, and the **question snapshot used this time** (for traceability).
- Records can be sorted newest / oldest / by name, searched, viewed / downloaded / deleted; **deleting also deletes the result image**, not recoverable.
- "Sync remote config" fetches the latest question / game config; it fails if the remote address or network is unreachable.
- If the result image is missing, clicking "Download" regenerates it.

## Field reference (quick check)

| Feature | Key point | If not met |
| --- | --- | --- |
| 115 Cloud Drive | Needs license feature + authorize in Integration first | Without the feature the menu is hidden; if auth expires, pages prompt re-auth |
| 115 cloud download | ≤115 links per batch; needs offline quota | Over-limit refused; zero quota refused outright |
| 115 upload | Non-member 5 GiB / member 15 GiB per file | Over-limit fails; CORS-blocked direct upload falls back to backend relay |
| 115 playback | Uses `pick_code`; resolution gated by membership | Insufficient permission shows "no permission to play this resolution" |
| Tracker Hub | Enable qBittorrent / Transmission before push | Without a downloader, push does nothing |
| Color Bottle | Records and images stored locally | Delete is irrecoverable; remote sync depends on network |

## When something goes wrong

- **Can't find 115 Cloud Drive menu**: likely the deployment has no 115 feature granted — a normal hidden state, not broken.
- **115 keeps saying authorization expired**: go to Integration → Cloud Sync → 115 and re-authorize (access code or scan).
- **Generated `.strm` but the player doesn't show it**: the `.strm` must land in a directory mounted by the player and trigger a library scan to appear.
- **Tracker Hub resources stay "candidate", never active**: candidates haven't collected metadata; select and click "Collect" or "Scrape now", then wait for the job.
- **Push to download does nothing**: confirm qBittorrent / Transmission is enabled and connected in "Integration".
- **Color Bottle sync fails**: check the remote config address and network; existing local records are unaffected.

## See also

- [Toolbox: batch file processing](./overview.md)
- [Media server: libraries and covers](./media-server.md)
- [Telegram commands](../../integration/telegram-commands.md)
- [Where to find resources](../../integration/indexer.md)
