# SavePoint Renderer

A build of Chromium without a window, packed so that [SavePoint Station Manager](https://savepoint.fm) can render visual elements on a Linux server that has no graphics card, no browser and no administrator access.

**You do not need to download anything from this page.** SavePoint fetches the renderer for you when your station needs it.

## Elements that use it

| Element | Needs the renderer on a server |
|---|---|
| MilkDrop2 | Yes |
| Track Meta, Square, Media Item, Audio Waveform Visualizer, Background Layer | No. SavePoint draws these itself |

It is not tied to MilkDrop. Later elements that draw with WebGL 2 can use the same download.

## Install

1. In SavePoint, open your station and choose **Track Layouts**.
2. Press **Add element**.
3. If you see "This server needs a renderer", press **Download the renderer**.

SavePoint downloads it, checks it and draws a test picture. Only the super admin, the person who set up SavePoint, sees the button. It works in SavePoint versions newer than 1.91.0. SavePoint for Windows and Mac does not need it.

## Requirements

| | |
|---|---|
| **System** | Linux with glibc 2.36 or later: Debian 12, Ubuntu 24.04, or newer |
| **Processor** | x64 or ARM64 |
| **Free disk space** | About 1.4 GB to install. It uses about 270 MB afterward |
| **Root access** | Not needed |

## Release files

| File | Contents |
|---|---|
| `...linux-x64.bundle` | The renderer for most servers |
| `...linux-arm64.bundle` | The renderer for ARM servers |
| `...manifest.json` | Every file in the bundle, with its size and checksum |
| `...sources.json` | The Debian source package of each file |
| `...sources.tar` | Those source packages, about 1 GB. SavePoint never downloads it |
| `SHA256SUMS` | The checksum of each release file |

## FAQ

**How is this different from Butterchurn?**\
Butterchurn is an engine: it turns sound into MilkDrop pictures, and it is already inside SavePoint. The renderer is the browser that an engine runs in. A server needs both. On Windows and Mac, the browser comes with SavePoint too.

**Do I need it to play my videos?**\
No. It is used once, while a video is made.

**Does the Studio use it?**\
No. In the Studio, your own browser draws the visuals live.

**Can I use it without SavePoint?**\
Yes, but get [chromium-headless-shell from Debian](https://packages.debian.org/bookworm/chromium-headless-shell) instead, where it also receives updates.

## Licenses

Every program and library here is open source and keeps its own license. The full texts are in the bundle's `licenses` folder. You may replace any library in the unpacked folder with your own build. SavePoint adds no terms of its own.

## Contact

Use the [contact page](https://savepoint.fm/contact-privacy), or read the [SavePoint guides](https://savepoint.fm/documentation).
