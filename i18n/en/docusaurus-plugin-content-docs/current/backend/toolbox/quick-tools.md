---
title: Tool Navigator: Quick Tools for Translate, Convert, Generate and Recognize
sidebar_label: Tool Navigator
description: The AMMDS tools hub (/tools) opened from "Toolbox → Tool Navigator" — text translation, image translation (AMMDS and Baidu modes), SVG conversion, date & time, hash, encode/decode, image Base64, image format/compress/upscale, QR code, barcode, random password, document recognition — what each does and whether it runs in the browser or calls a service.
sidebar_position: 4
---

# Tool Navigator: Quick Tools for Translate, Convert, Generate and Recognize

AMMDS has a separate **tools page**, opened from **Toolbox → Tool Navigator** (address `/tools`). It isn't the same as the same-named batch-processing toolbox: that one runs transcoding, subtitles and cross-seeding as background tasks; **this one is a set of handy little tools** — translate, convert, generate, recognize, look up — and most run entirely in your browser.

> The home is a card grid grouped by Convert / Generate / Recognize / Lookup; each tool opens in a **new tab**, without interrupting what you're doing.

:::warning[Two "Toolboxes", don't mix them]
The "Toolbox" menu holds both batch tools (downloader, video transcode, subtitles, PT cross-seed, poster crop, file browser…) and this "Tool Navigator". Only **Tool Navigator** opens the lightweight tools below. Batch processing is covered in the [Toolbox overview](./overview.md).
:::

## At a glance

| Tool | What it does | Where it runs | Needs setup |
| --- | --- | --- | --- |
| Text translation | Auto-detects source, picks among engines (machine / AI / auto) | Server-side | Needs [Translation service](../../integration/auxiliary.md) |
| Image translation | OCR the text in an image, then translate, can output a translated image | Server-side | See "Image translation modes" |
| SVG convert | Convert SVG ↔ PNG/JPEG/WebP, set size and background | **In browser** | No |
| Date & time | Convert across time zones, date/time, and seconds/milliseconds timestamps, with reverse lookup | **In browser** | No |
| Hash | Compute MD5/SHA1/SHA256/SHA512 from text or a file | **In browser** | No |
| Codec | URL, Base64, number-base and character escaping | **In browser** | No |
| Image Base64 | Convert between an image and Base64 text | **In browser** | No |
| Image format | Convert between PNG/JPEG/WebP, tune quality and JPEG background | **In browser** | No |
| Image compress | Shrink an image by quality and size limits | **In browser** | No |
| Image upscale | Stepwise high-quality interpolation, good for small images | **In browser** | No |
| QR code | Make a QR from text/link, download SVG or PNG | **In browser** | No |
| Barcode | Generate CODE128 or EAN13, preview and download locally | **In browser** | No |
| Random password | Generate a password with secure randomness | **In browser** | Browser must support secure RNG |
| Document recognition | Extract fields from ID card / business license / driving licence | Server-side | Needs recognition/translation services |
| Regions / postal codes | Look up administrative regions and postal codes | Server-side | Uses built-in data |

## A few worth detailing

### Text translation

Type text, choose a target language; source is "auto-detect" by default. You can **swap languages** and pick the **translator** (machine / AI / auto). If the list fails to load, "auto" still works. It uses the system translation service, so configure [Translation service](../../integration/auxiliary.md) first.

### Image translation (two modes)

Upload an image, it OCRs then translates, giving editable recognized text and a translated image. **Mode** has two options:

- **AMMDS OCR + translate**: AMMDS recognizes the text, then a translation engine.
- **Baidu image translation**: calls the [Baidu Translate](../../integration/auxiliary.md) plugin directly, with a **pasting** option — none / whole-image / region (pastes the translation back in place).

Using the Baidu mode requires enabling and configuring the Baidu Translate plugin first.

### SVG conversion

Two directions: **SVG to image** (PNG/JPEG/WebP, with scale, quality, width/height, background) and **image to SVG**. Note: image-to-SVG just **embeds** the raster into an SVG file — it does **not vectorize or add clarity**. All in-browser.

### Date & time / Hash / Codec

- **Date & time**: convert among time zone, date/time, ISO 8601, UTC, seconds/milliseconds timestamps, with timestamp reverse lookup; defaults to now and UTC+8.
- **Hash**: text or file → MD5/SHA1/SHA256/SHA512.
- **Codec**: URL, Base64, base conversion, character escaping.

All three run locally; nothing leaves the browser.

### Random password

Choose length and character sets (upper/lower/digit/symbol) and generate with the browser's secure randomness — **not uploaded, not saved**. If the browser lacks secure randomness (usually non-HTTPS access), it refuses to generate.

### Document recognition

Pick a document type (ID card / business license / driving licence / general) and an image, choose **vision / OCR** recognition, get a field table you can copy as JSON. This **goes to the server**: the image is sent for recognition, but **the remote file is deleted immediately afterwards**. It involves personal IDs — use with care.

## Privacy

- The **pure-local** set (SVG, date & time, hash, codec, image Base64, image format/compress/upscale, QR, barcode, random password) computes in the browser; content isn't uploaded.
- The **server-side** set is: text translation, image translation, document recognition, region/postal-code lookup — these call external services or the local recognition/translation backend.

## If something goes wrong

- **No translation result**: configure the translation service / Baidu first; "empty result" usually means the service returned nothing — retry.
- **Can't pick Baidu image mode / errors**: confirm the Baidu Translate plugin is enabled with complete credentials (image ≤ 4 MB).
- **SVG conversion fails**: check the SVG parses; image-to-SVG still looks like a bitmap — that's expected (no vectorization).
- **"Secure random not supported" for passwords**: use HTTPS access or a newer browser.
- **Barcode says format mismatch**: EAN13 needs 12 or 13 digits.

## Next

- [Toolbox overview (batch processing)](./overview.md)
- [Push to your phone / Integration](../../integration/overview.md)
- [Translation service and other tools](../../integration/auxiliary.md)
