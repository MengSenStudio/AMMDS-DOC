---
title: What is AMMDS?
description: A plain-language explanation of what AMMDS does, what it doesn't do, and where to start.
sidebar_position: 0
---

# What is AMMDS?

AMMDS is a **film library you keep on your own device**. It takes a hard drive full of messily named videos, works out which film each one is, adds the cover, description, cast and tags, and turns the whole thing into a library you can browse and search.

Everything is stored on your own machine. No cloud account is needed.

:::warning[Before you use it]
AMMDS is an offline product. You add and maintain the data yourself. Please follow the laws of your region, do not promote this product within mainland China, and use the abbreviation `AMMDS` when discussing it.
:::

:::note[About internet access]
The app itself opens offline, but looking up film information, searching for resources and sending notifications all need internet access. Turning on an external service means you agree to let the app contact that website as configured.
:::

## What it does for you

| The problem | What AMMDS does |
| --- | --- |
| Messy filenames, one film written several ways | Recognises the ID number and merges them into one record |
| Finding covers and writing descriptions by hand | Fills in covers, descriptions, cast and tags automatically |
| Want a tidy poster wall on the TV | Sends the finished data to players like Jellyfin and Emby |
| Searching, downloading and filing happen in different apps | One flow: search → subscribe → send to downloader → file it |
| Comics and novels to manage too | Built-in reader with reading progress |
| Something breaks after weeks of running | Task history, logs, system check and network check are all visible |

## What it doesn't do

Knowing the limits is more useful than a sales pitch:

- **It doesn't supply your video files.** You put the files on the disk; it recognises and organises them.
- **It isn't a player.** For playback on a TV you still need Jellyfin, Emby or similar.
- **It doesn't upload your files to someone else's server.** Data stays local. Only the external services you switch on are contacted.
- **The docs only describe features that exist.** If a button mentioned here is missing, check which version you are running first.

## Who it's for

**Good fit**: you already have a pile of film or comic files, want to keep them organised long-term, and don't mind ten minutes of first-time setup.

**Probably not**: you just want to click a file and watch it, or you don't want to configure anything at all. Choosing an install method, signing in and telling the app where your files live are unavoidable first steps.

## Start in three steps

1. **Install it**: pick the method that suits your device in [Choose an install method](./getting-started/overview.md).
2. **Open it for the first time**: follow [First launch: sign in and basic setup](./getting-started/first-login.md).
3. **Organise your first batch**: walk through [Organise your first films in ten minutes](./getting-started/first-library.md).

Any unfamiliar word is explained in [Words you might not know](./glossary.md). If something goes wrong, start with [Common questions](./faq.md).

## How the docs are arranged

| What you want | Where to look |
| --- | --- |
| Haven't installed it yet | Quick Start |
| Understand every menu in the admin area | Admin Features |
| Connect a data site, downloader or player | Integrations |
| Let family and friends browse your library | Public Site |
| Let another program read your data | Developer Platform |
| Something looks wrong | Common questions |

Admin Features and Integrations follow the app's menus, so the names you see on screen are almost always the chapter names in the docs.

## Words you'll see a lot

> **Scraping**: the app looks up a film's cover, description and cast on a data site and fills them in for you.

> **ID number**: the film's identification code, usually in the filename. The app uses it to recognise the film.

> **Library**: the tidy, searchable list of films you end up with.

> **Setting**: something you fill in or switch on. Every one comes with an explanation.

The full list is in [Words you might not know](./glossary.md). Every page that asks you to fill something in also includes a settings table.

## Community and feedback

- Website: https://ammds.lifebus.top/
- GitHub: https://github.com/QYG2297248353/AMMDS-Docker
- Telegram channel: https://t.me/ammds_official
- Telegram group: https://t.me/+9bvCp3LqLUo1N2Q1
- Discord: https://discord.gg/sxkpPZzPeJ
- QQ group: https://qm.qq.com/q/ZTXsLnEAM4

Report issues and suggestions on GitHub: https://github.com/QYG2297248353/AMMDS-Docker/issues/new
