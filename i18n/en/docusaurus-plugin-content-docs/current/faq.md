---
title: "Common questions: by symptom"
description: The questions people hit most often, sorted by what you see — won't install, won't open, uploads fail, scraping returns nothing, subscriptions stall, restore errors, watermark, each with the cause and the fix.
sidebar_position: 9
---

# Common questions: by symptom

This page is organised by what you're seeing. Find the entry closest to your symptom and follow it; most issues are pinned down within a few minutes.

Before you ask anyone for help, have three things ready: the **version** (shown on the system check page), the **time it happened**, and the **matching log lines**. With those, the cause is usually obvious at a glance.

## Three things to do first

1. Open **System check** in the avatar menu and run it once, looking for red or yellow items.
2. Check the run log for errors around that time. Log files live under `data/logs/` in the program directory.
3. Note the version on the System info card of the dashboard, so you know you're reading the right docs.

## Won't install, page won't open

| Symptom | Likely cause | Try this |
| --- | --- | --- |
| Exits partway through startup with `inotify` in the log | The system ran out of file-watch slots; the app stops rather than let monitoring silently fail | Raise the system limit and restart; if you don't need folder monitoring, turn off the directory-monitor switch on the scan task |
| Page won't open after a first install | Dependencies such as FFmpeg are still downloading, so the API isn't ready yet; or the port isn't mapped, or a firewall is blocking it | Wait a few minutes and see whether the log keeps producing output; check the port mapping matches the service port; allow the port in the firewall; then hard-refresh (`Ctrl` + `F5`) |
| Log says the CPU doesn't support `x86-64-v2` | The default image and some release packages are built for newer CPU instruction sets, so older machines can't run them | Use the `ol8` tagged image, or switch to a binary release built for older CPUs |
| The page looks wrong after an upgrade, buttons don't match the docs | Cached page files | Hard-refresh once (`Ctrl` + `F5`); same for the docs site |
| Windows says the client lacks the required privilege | Not enough permission | Start the program as administrator |

:::note[About upload limits]
`Maximum upload size exceeded` means you hit the limit. Raise the single-file limit and the per-request limit together, keeping the request limit at or above the file limit. If a reverse proxy sits in front, raise its body limit too. Restart afterwards — see [Change the port or upload limit](./getting-started/settings.md).
:::

## Signing in and passwords

- **Forgot the admin password**: click **Forgot password** on the sign-in page and enter the recovery key. The key is at `data/secret/recovery.key` in the program directory, generated on first start.
- **Password changes keep being rejected**: the new password must be 6–22 characters, contain both upper and lower case, and include a digit or special character.
- **It signs you out after a password change**: that's expected — sign in with the new password.
- **Can the username be changed?**: not from the UI. Pick it in the setup wizard or set `ADMIN_USER` at startup; changing it later means recreating the instance.

> **Recovery key**: a key stored in a file that lets you reset your password if you forget it. It doesn't depend on the database — if you only back up `db/` on a reinstall and lose `data/secret/`, the password can never be recovered.

## Client and images

| Symptom | Cause and fix |
| --- | --- |
| The client can't find the server | Auto-discovery uses UDP, so Docker deployments must map both discovery ports separately; allow them in the firewall; AP isolation, corporate Wi-Fi, mesh networks and VLANs drop broadcasts, so do the first discovery on a plain network; as a fallback use "add server manually" in the client |
| Images broken on phone or client | Images are always served through the server proxy; older servers have no proxy endpoint, so upgrade the server |
| Images broken when browsing the admin pages directly | Usually hotlink protection on the remote image host; the proxy already handles this, so if it still breaks after upgrading, open an issue |

## Scraping

- **The scrape task says success but the data is empty**: the ID number wasn't recognised (it's missing from the filename or written unusually), the data source has no entry for it, or it returned empty fields. Check the detected ID in the scan results first, then retry with a different enabled source.
- **Scraping always fails with a connection error**: wrong source address, the service isn't running, the token expired, or the site blocked you. Run the connectivity test on the plugin page, then use system check to see whether it's reported as failing or incomplete.
- **Scraping is slow and only handles part of a batch**: there's a per-batch item limit by design; just run it again.

## Subscriptions and downloads

| Symptom | Cause and fix |
| --- | --- |
| A subscription stays "subscribing" and never downloads | No resource matched, the subscription is paused, no downloader is available, or the search order has no enabled site. Check each: status is subscribing, the search order includes an enabled site, at least one downloader is enabled and reachable, and search the ID manually to confirm the resource exists |
| The matched title doesn't look like the ID | Site titles carry quality, subtitle and volume prefixes; matching uses the identifier, not the whole title. Judge by the identifier; if it's genuinely wrong, adjust the subscription rules |
| Download finished but the library didn't update | The downloader's save folder isn't inside a scanned folder, or no scan ran. Make sure the download folder is inside a scanned folder, then run a scan manually |

## Network and proxy

- **Most domains unreachable in system check**: the server can't get out, or the cross-border route is restricted. Try reaching an overseas site from the host to tell network from program; if you need a proxy, turn it on in **System config → Network** with protocol, host and port, save, then retest.
- **Time validation fails after enabling a proxy**: the check went through the proxy, whose clock differs too much, or which blocks the validation domain. Make sure the default time-validation domains are still in the bypass list — don't clear them.
- **A SOCKS proxy ignores the username and password**: SOCKS doesn't support authentication; those fields only apply to HTTP. Use an HTTP proxy that supports auth, or allow the source IP on the proxy.
- **Internal addresses (NAS, player) unreachable**: internal traffic is going through the proxy too. Add the private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) or the specific host IP to the bypass list.

## Backup and restore

- **Import says the backup package failed validation**: the structure or manifest is off — missing manifest or data file, item count mismatch, type not allowed, image paths outside the images folder. Use the parse preview to see which item is wrong; **one package may only hold one type**, so never combine types by hand.
- **Images missing after a restore**: you didn't tick "export image files too", so the package still holds the old machine's local paths or external links. Keeping the original `data` folder reuses them directly; otherwise re-export with images, or re-scrape the missing items.
- **I want to back up my configuration too**: backup and restore only handles film data, not system config or plugin keys. Use the cloud storage integration for config backups, and store the encryption passphrase separately.
- **My backup is huge — will import blow up memory?**: no. Uploads stream to a temporary file and are read on demand, never loaded whole; just watch the task progress and free disk space.

## Logs and troubleshooting

- **The run log page is empty**: the log file is missing, it just rotated, or the current lines can't be parsed (those aren't shown in the table). Read `data/logs/AMMDS.log` on the host, or use "export log" to get the raw text.
- **Exported logs are incomplete**: export drops the oldest content past a size limit to keep the newest. Export a narrower time range in batches, or copy the whole `data/logs` folder from the host.
- **A task failed but the run log shows no error**: business failures are usually only written to the task log's execution details, not as an error-level run log. Open the task log, click **details** on that task, and read the failure reason and the last successful step.

## Licence and watermark

- **A watermark shows everywhere**: this deployment has no valid licence or trial. **The watermark only affects display; nothing is locked.** Sign in as admin and go to **Profile → Licence** to activate. Without internet, use offline activation: copy the instance identifier, call the activation endpoint from a connected device, save the full response and upload it back.
- **The "start 7-day trial" button is greyed out**: you already have a full licence, or this data has used its trial. Each set of persistent data may only start one trial; restarting, upgrading or reusing the same database doesn't reset it. Only wiping all deployment data and initialising a new database counts as new.
- **It says the activation slots are full**: the licence has run out of slots. Release an old device in the licence portal, or deactivate the online licence on the old instance first. One AMMDS deployment takes one slot regardless of user count.
- **I moved servers or restored a backup — how is the licence counted?**: the install identifier is stored with the database, so migrating or cloning is seen as the same instance. Deactivate on the old instance first, or release the slot in the portal.
- **What if the licence service is unreachable?**: an activated instance keeps running on its signed, unexpired token, followed by an offline grace period. After that only the watermark returns; sign-in, configuration and backup keep working.

## If something goes wrong

- **No entry matches your symptom**: run **System check** from the avatar menu first — yellow and red items can almost always be fixed on the matching config page.
- **Nothing changed after fixing it**: revert the setting, restart, confirm the problem is gone, then change one thing at a time.
- **Every online feature is broken**: suspect the network or proxy — the four entries in that section above are the usual suspects.
- **Genuinely stuck**: bring the version, timestamp and log lines to GitHub: https://github.com/QYG2297248353/AMMDS-Docker/issues/new

## Next

- [What is AMMDS?](./intro.md)
- [Words you might not know](./glossary.md)
- [Change the port or upload limit](./getting-started/settings.md)
