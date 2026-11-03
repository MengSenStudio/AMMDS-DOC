---
title: Choose an install method
description: AMMDS ships to users in only two forms — a Docker image and a binary you run directly — both packaged with GraalVM Native Image and needing no Java. This page helps you pick one and explains the shared rules for ports and data directories.
sidebar_position: 1
---

# Choose an install method

AMMDS ships to users in only **two** forms, and both run the same program:

1. **Docker image** — a container package with the runtime already set up.
2. **Binary program** — an executable file you can run directly.

Both are packaged with GraalVM Native Image: the program is compiled into a standalone executable before release, so at runtime **no Java install is needed and there are no JAR / WAR files**. What you download is either one program file, or a Docker image that contains that file — just run it.

> **GraalVM Native Image**: a packaging technology. It compiles the program into a standalone executable ahead of time, so users don't need to install a runtime — double-click it or run it from the command line to start. You don't need to understand how it works; just remember two things: **no Java install** and **no JAR files**.

> **Binary program**: also called an executable. On Windows it's usually a file ending in `.exe`; on Linux it's a file with no extension. In an AMMDS release package this program is called `ammds` (`ammds.exe` on Windows) — the exact name follows the package you downloaded.

So you can stop looking for tutorials on "which Java version to install" or "where to put the JAR" — that's something you do when compiling the source yourself, not when installing AMMDS.

If you're still undecided, answer one question first: **does your device have Docker?** If yes, use Docker; if not, download the binary program and run it directly.

## Three prerequisites before you start

| Item | Notes |
| --- | --- |
| System | A 64-bit system is required. System check flags 32-bit systems as a warning and notes that dependencies such as FFmpeg may not work |
| Runtime | Neither form needs you to install Java or any other runtime — the program brings its own |
| Match the binary to your system | Executables are compiled per system, one for Windows and one for Linux; check which one you need before downloading |
| Network | Filling in information, finding resources and sending notifications all need internet access. A purely internal network can only use data you already have |

> **Docker**: a way of shipping software together with the environment it needs. Install Docker, pull a package, and it runs — no installing dependencies one by one.

> **Image**: the packaged software file, like an installer disc. Written as `qyg2297248353/ammds:latest`, where the part after the colon is the version tag.

> **Container**: the running instance created from an image.

## Comparing the two methods

| Method | How it runs | Who it suits | How you upgrade |
| --- | --- | --- | --- |
| Docker image | Web server and backend in one container, exposing a single port | Linux servers and NAS devices that already have Docker | Pull the new image and recreate the container; data stays in the mounted directories |
| Binary program | Runs one executable directly; it serves both pages and API | Windows / Linux hosts without Docker, or anyone who wants to manage one process | Replace the executable with the new version and restart |

### How to choose

| Your situation | Recommendation |
| --- | --- |
| Docker is already installed, or you want ports, folders and autostart managed in one place | Docker — see [Install with Docker](./docker.md) |
| It's a FnOS or QNAP device and you're used to managing software in the app centre | NAS app package — see [Install on a NAS](./nas.md) |
| Windows / Linux host without Docker, and you want to run one program directly | Binary program — see [Run it directly on Windows or Linux](./native.md) |
| You want to host a single program with a system service and start it at boot | Binary program — see [Run it directly on Windows or Linux](./native.md) |

:::note[The NAS app package isn't a third program]
The "app package" on FnOS and QNAP is just an entry point these devices use to install and manage the program for you; what's inside is still the same program described above. It doesn't conflict with the two forms — it just saves you typing commands by hand.
:::

## Ports: the address you'll use after installing

| Method | Port in the browser | Notes |
| --- | --- | --- |
| Docker | `80` inside the container; the host port is yours to map | Map `8080:80` and browse to `http://host:8080` |
| Binary program | `8080` | Changeable with the "access port" setting |
| NAS app package | The one you set during install | Use `http://NAS_IP:port` afterwards |

The Docker image also starts a backend on `8080`, but it's only forwarded by the web server inside the container, so you don't map it to the host.

:::note[Want phones or clients to find the service automatically?]
The desktop client can discover AMMDS on the same LAN over two UDP ports (`47823` for probing, `47824` for announcements). Docker only forwards TCP, so automatic discovery needs both UDP ports mapped separately; if you don't need it, you can type the service address manually in the client.
:::

## Data directories: know where they live first

Whichever form you use, the program resolves relative paths from **the directory it was started in**. Create a fixed directory first and start there.

| Directory | What's inside |
| --- | --- |
| `data/` | Images, cache, subtitles, logs, the recovery key, and downloaded dependencies such as FFmpeg |
| `db/` | The database file holding films, tasks, settings — all your business data |
| `download/` | A directory reserved by the image, usually shared with the downloader so downloads can be scanned straight away |
| `data/logs/` | Run logs; system check and the run log page read them here |

:::tip[What to back up first]
`db/` and `data/` are the two you must back up: the first is all your business data, the second holds images and the recovery key. Back up your media files however you like.
:::

## Settings you decide here

These are the few things you decide during installation. Read what happens if you get them wrong before filling them in.

| Setting | What it controls | If you leave it out | Restart needed |
| --- | --- | --- | --- |
| Server port (`AMMDS_SERVER_PORT`) | The port you browse to | The built-in default (`8080`) is used | Yes |
| Media directory path | Tells the app where to look for your files | Nothing to scan; a wrong path means nothing is found and it looks like files vanished | No, change any time |
| Data directories (`data/`, `db/`) | Where images, logs, the recovery key and the database live | Not mounting them (Docker) loses everything when the container is deleted | Yes |
| Time zone (`TZ`) | Which zone log times and scheduled tasks use | The default zone applies and task times may not match your day | Yes |
| Run-as user (`PUID` / `PGID`) | Which user reads and writes files (Docker) | Runs as the default user; if that doesn't own the host directory you get "write failed" or "permission denied" | Yes |

:::warning[Keep media out of the program directory]
With Docker, mount the host media directory into the container at the **same path** (e.g. `/mnt/media:/mnt/media`) and never under `/ammds`, so it can't be mixed up with program data and deleted during cleanup.
:::

## After installing

1. Open the address in a browser and sign in with the default admin account — see [First launch: sign in and basic setup](./first-login.md).
2. To change startup settings like the port or upload limits, see [Change the port or upload limit](./settings.md).
3. To see results immediately, walk through [Organise your first films in ten minutes](./first-library.md).

## If something goes wrong

- **Not sure which to pick**: use Docker if you have it, otherwise download the binary program and run it directly; you can switch later as long as your data directories are backed up.
- **Double-clicking the binary does nothing, or says it can't be executed**: you probably downloaded the release package for a different system (Windows and Linux aren't interchangeable). On Linux you also need to give it execute permission first — see [Run it directly on Windows or Linux](./native.md).
- **Page won't open**: first check that the access port is the one you mapped, then check the firewall. First start also waits for dependencies to download — watch whether the log keeps producing output.
- **Data "disappeared"**: you almost certainly started from a different directory, so the app created fresh `data/` and `db/` elsewhere. Start again from your original directory.
- **Startup exits immediately**: look for `inotify` or CPU instruction set messages in the log; both are covered in [Common questions](../faq.md).

## Next

- [Install with Docker](./docker.md)
- [Run it directly on Windows or Linux](./native.md)
- [Install on a NAS](./nas.md)
