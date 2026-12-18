---
title: Blog Diary: Jot This Moment and Auto-Publish
sidebar_label: Blog Diary
description: How "Digital Space → Blog Diary" works — post a short public or private entry with text and images; public entries can auto-publish to Telegraph and sync to interlinked peer sites; how the front-site "Blog" page browses, likes, reposts, comments and shares.
sidebar_position: 7
---

# Blog Diary: Jot This Moment and Auto-Publish

Blog is a short-content **timeline** inside Digital Space: jot down a mood, a fragment, a photo, and they line up by time. It differs from the Information library — that one leans on RSS imports or long articles, while Blog is more like personal updates. It has two traits:

- **It can publish outward**: entries marked **public** can auto-publish to Telegraph and sync to the peer sites you link with.
- **It can stay private**: entries marked **private** are visible only to signed-in users of this instance, and never go out.

> **Telegraph**: a lightweight, anonymous article-publishing service. AMMDS can push a public entry as a Telegraph article and get a `telegra.ph`-style public link.

> **Peer sites**: other AMMDS sites you've recognised after turning on "Interconnection" in system config. Public entries sync to them, and others' likes, reposts and comments flow back to your machine.

## Where to get in

| Where | Path | For |
| --- | --- | --- |
| Admin | Digital Space → Blog Diary | Create, edit, delete; see each entry's Telegraph status and interlink sync; batch-publish to Telegraph |
| Public site | Top nav "Blog" (`/home/blog`) | Scroll the timeline, quick-post, like / repost / comment / share |

Both share the same data. Admin leans toward managing and syncing; the public site leans toward recording and interacting.

## What an entry has

| Part | Notes |
| --- | --- |
| Content | Required |
| Title | Optional; if left blank it uses "Mood diary + date and time" |
| Images | Optional, **up to 4**, each **JPG / PNG / GIF** and **under 10 MB** |
| Visibility | Public / Private |

The admin list can filter by visibility (all / public / private), source (local / interlinked) and Telegraph status, and search the content. The top shows stats: total, public, private, local, interlinked, plus interlink pending / success / failure counts.

:::note[Same comments as everywhere else]
Every entry's detail page carries a [comments area](../../site/comments.md). So a blog entry is both content and one of the federated-comment objects.
:::

## Public or private

| | Public | Private |
| --- | --- | --- |
| Who can see | Signed-in users of this site, guests (latest 10 only), and your peer sites | Only signed-in users of this site |
| To Telegraph | Yes (auto or manual per config) | No |
| To peer sites | Yes | No |

To keep something to yourself, mark it private; to turn it into an outward-accessible public record, mark it public.

## Publishing public entries to Telegraph

The **Telegraph switch lives inside the Telegram integration page**: go to **Integration → Push notifications → Telegram**, and there's a **Telegraph config** block near the bottom.

| Setting | What to fill | If left off / wrong |
| --- | --- | --- |
| Enable | Turn on before publishing via Telegraph | When off, public entries aren't sent to Telegraph |
| Auto publish | On = new public entries queue automatically | When off, you can only publish manually |
| Server URL | The Telegraph endpoint, usually the default | Wrong value means no connection |
| Access token | The token of an existing Telegraph account | No account? Use "Guided setup" below to create one |
| Account / Author name / Author URL | Byline shown on the article | Blank uses defaults |

Rather than paste a token yourself, tap **Guided setup** in that block and choose one: **bind an existing token**, or **create a new account** from an account name / author name / author URL. The block also shows a list of published **Telegraph articles** (pull / publish) and lets you **verify the account / test the link**.

Publishing works on three levels, which you can combine:

1. **Automatic**: with "Auto publish" on, a public entry queues to Telegraph the moment you post it.
2. **Single manual**: in Blog Diary tap **Sync** on one entry, or **Retry** after a failure.
3. **Batch**: use the "Publish to Telegraph" dialog to select all "not yet published" public entries at once.

Each entry has one of four **Telegraph states**: not synced / syncing / synced / failed. After a success, the public detail page lets you "Copy Telegraph link".

:::tip[A failed image won't block the whole post]
When publishing to Telegraph, an image that fails to upload is skipped and the article continues with a fallback address, so one bad image never stops the whole post.
:::

## Syncing with peer sites

Public entries sync to peer sites you've interlinked with; conversely, "Digital Space → Blog Diary" also shows entries from other sites (source marked "interlinked / remote", author shown as "From some-site").

- Likes, reposts and comments you make on **another site's** entry are pushed back to its origin site.
- In admin you can "Sync interlink" a single entry, "Retry this target site", or use "Full backfill" to rebuild missed sync tasks.
- Your interactions aren't lost across devices: likes, reposts and comments live in your own account.

## Using the front-site "Blog"

- The timeline is open even without signing in, but **guests see only the latest 10 public entries**; signing in reveals the full timeline and lets you post.
- There's a quick-post box at the top; write, pick public / private, then publish.
- Each entry supports **like, repost, comment, share**; sharing covers X, Telegram, Weibo, Qzone, QQ, WeChat, Facebook, plus a generated share image or a QR code.
- Images show in a 16:9 container, switchable left/right and click-to-preview.
- Edited entries are marked "Edited"; deleting asks for confirmation and can't be undone.

## If something goes wrong

- **A public entry didn't reach Telegraph**: check the Telegraph "Enable" is on in the Telegram page; if Auto publish is off, publish it manually with "Sync"; retry on failure.
- **Telegraph status keeps failing**: usually a bad token or no account — use "Guided setup" to bind or create one, then "Verify account / test link".
- **You don't see a peer site's entries**: make sure this instance has "Interconnection" on and its prerequisites met (domain bound, profile filled in).
- **A guest can't see older entries**: guests only see the latest 10 public ones; signing in shows everything.
- **Want it private**: set visibility to private — private entries don't go to Telegraph or sync to peer sites.

## Next

- [Schedule: calendar and to-do](./schedule.md)
- [Information library](../media/information.md)
- [Comments: notes on films, series, actors and posts](../../site/comments.md)
- [Push to your phone (incl. Telegram / Telegraph)](../../integration/notification.md)
