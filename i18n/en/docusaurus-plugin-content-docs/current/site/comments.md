---
title: Comments: Leaving Notes on Films, Series, Actors and Posts
sidebar_label: Comments
description: How the comments area works on public detail pages — who can comment, what you can do (post, reply, like, edit, delete, report), season comments for series, what federated comments are, and what the "Federated Comments" switch actually controls.
sidebar_position: 3
---

# Comments: Leaving Notes on Films, Series, Actors and Posts

AMMDS can show a **comments area** at the bottom of a public detail page, letting you (or a signed-in visitor) leave notes on a film, a series, an actor, a comic, a novel or a blog post. It isn't just a local message board — comments can also be shared **across multiple AMMDS sites**, a capability called **federated comments**. This page explains what you can do, how reporting works, and whether to turn the switch on.

> **Comments area**: the block below the content on a detail page, for posting and replying.

> **Federated comments**: the ability for different AMMDS sites to share comments on the same object. Comments left on another site for the same film show up here too, and yours flow to theirs.

## Which pages have comments

The public detail pages for these six types have a comments area at the bottom:

| Page | Comments are about |
| --- | --- |
| Film detail | This film |
| Series detail | The whole series, or a season you select (see "Season comments") |
| Actor detail | This actor |
| Comic detail | This comic |
| Novel detail | This novel |
| Blog detail | This post |

Detail pages themselves need **sign-in** to open, so commenting always happens while signed in. Season detail pages, individual episodes, comic volumes, novel chapters and store products have **no** separate comments area.

## You must sign in to post

People who aren't signed in don't see the input box; they're told "Sign in to comment". Once signed in you can:

- **Post** a comment (the box hints "Be kind, keep it civil").
- **Reply** to someone else's comment, shown nested under it.
- **Like** a comment.
- **Edit** and **delete** your own comments (deleting asks for confirmation: "This can't be undone").
- **Report** someone else's comment (see below).

Your own comments show "Me" as the author; ones from the official node are labelled "AMMDS Official".

## How reporting works

Tap **Report** on a comment, pick a reason (spam, harassment/abuse, illegal content, copyright, malicious link, misinformation, other), optionally add a note, and submit.

A few things to be clear about:

- A report is stored **only on your own machine**. It isn't federated with the comment and doesn't delete the comment automatically.
- There is **no** "comment moderation" page or queue in the admin area — federated comments are decentralised, so no single site is the network's moderator.
- The only person who can remove a comment is its **author, by deleting it**. So the comments area relies on "everyone can delete their own" plus "a local copy of reports stays here", rather than a centralised ban system.

## Season comments

On a series detail page, the comments area has a context switch at the top: **All (series)**, **Season N**, and **Specials**.

- "All (series)" shows comments for the series as a whole.
- Picking a season switches to that season's separate comment stream. The series and each season keep **independent** comments; they never mix.

## What federated comments are

"Federated" means these comments aren't trapped inside one machine — multiple AMMDS sites can share comments on the same object.

- When you post, the system **reports** it to the federated network; comments others left elsewhere for the same object are **synced** to you. So you may see comments from unfamiliar sites, with "Mirror" next to the author.
- A comment you just posted may first show "Only visible on this site, not yet synced to the network" until it finishes reporting; occasionally you'll see "Syncing federated comments…", just wait or tap **Retry**.
- This capability is **built into the AMMDS main program**, not a separate service to deploy. It reuses the same accounts, database and backups, and normally needs no extra configuration.
- Who counts as "official" is hardcoded in the program and its identity is packaged with the app; ordinary users **don't** need to place any file or key.

## What that "Federated Comments" switch controls

In **Admin → System config → Basic**, between "Interconnection" and "Open API", there's a **Federated Comments** switch, **off by default**.

Its official description is:

> When on, this site acts as a federated-comment mirror node: it provides copies of comments it already has to other AMMDS sites and accepts verified inbound comment events. When off, you can still fetch comments from the federated network and report this site's comments.

In plain terms:

| | Switch **off** (default) | Switch **on** |
| --- | --- | --- |
| Comment on this site | Yes | Yes |
| Fetch and view others' comments for the same object | Fetched | Fetched |
| Report this site's comments out | Reported | Reported |
| Also act as a **mirror node**, serving your comments to others | No | Yes |
| Accept inbound comments pushed **into** this box | No | Accepts verified ones |

So:

- Commenting itself does **not** depend on this switch — it works and syncs even while off.
- The switch really decides: **are you willing to let this machine store and receive an extra copy for the whole network.** For most single-machine self-hosting, leaving it off is fine, one less outward behaviour to worry about.
- It does **not** control comment permissions, nor the "fetch / report" actions — those still happen.

:::note[Not the same as "Interconnection"]
The "Interconnection" switch above it in Basic config is a different cross-instance data-sharing feature. "Interconnection" and "Federated Comments" are two independent switches with separate effects — don't conflate them.
:::

## If something goes wrong

- **No comments area / "Sign in to comment"**: sign in first. Detail pages and comments both need a signed-in session.
- **A comment you posted hasn't synced**: wait a moment or tap "Retry" on it. "Only visible on this site" is a normal in-between state before reporting finishes.
- **Can't delete a comment**: you can only delete **your own**. Others' comments (including mirrored ones) can't be deleted by you, and there's no central delete tool in the admin area.
- **Reported but nothing happened**: normal. Reports are only kept locally and never auto-delete or ban anything.
- **Don't want to serve comment copies to others**: turn the Federated Comments switch off (it's off by default).

## Next

- [The Pages Visitors See](./overview.md)
- [Browse films, series, actors, comics and novels](./browse.md)
- [System settings, item by item](../backend/system/config.md)
