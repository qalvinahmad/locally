<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Locally icon: a white cat on blue"></p>
<h1 align="center">Locally</h1>
<p align="center">Send files, photos and your clipboard between phones, laptops and browsers. No account.</p>

<p align="center">
<a href="https://locally-private.vercel.app"><b>Open Locally</b></a> ·
<a href="assets/demo.mp4">Watch the demo</a> ·
<a href="docs/usage.md">How to use it</a> ·
<a href="docs/how-it-works.md">How it works</a> ·
<a href="docs/security.md">Security</a>
</p>

![Landing page](assets/previews/preview-1.png)

> Version 0.1.0, in progress. The web version is online. The phone and laptop apps run from source and have been tried on macOS and the iOS Simulator so far.

## Features

- Join a room by scanning a QR code or typing a 12-character code
- Drop files anywhere to send them to every device, or on one name to send to that device
- Copy on one device, paste on another while they are connected
- Files go straight from device to device; the server only introduces them
- Works without internet on the same Wi-Fi when a laptop runs the hub
- A command line tool for scripts and terminals

## Screens

| | |
|---|---|
| ![Scan the QR code from a phone](assets/previews/preview-2.png) | ![Type on one device, see it on all](assets/previews/preview-3.png) |
| ![The server cannot see the content](assets/previews/preview-4.png) | ![A room with its QR code and a connected iPhone](assets/previews/preview-5.png) |

![The landing page and a room on a phone](assets/previews/preview-6.png)

The interface is in Indonesian. The room code in the pictures is a sample.

## Quick start

1. Open [locally-private.vercel.app](https://locally-private.vercel.app) on your laptop and choose **Buka ruang**.
2. Scan the QR code with your phone.
3. Drop a file on the page. It arrives on the phone.

More in [How to use it](docs/usage.md).

## Documentation

| Page | What is in it |
|---|---|
| [How to use it](docs/usage.md) | Rooms, sending, clipboard, terminal commands and current limits |
| [How it works](docs/how-it-works.md) | The hub, the direct connection and how a transfer runs |
| [Security](docs/security.md) | What the server can see, and what a room code gives access to |

- [Changelog](CHANGELOG.md): what changed and when

## Stack

| Part | Built with |
|---|---|
| Web | TanStack Start, React, TypeScript, Tailwind CSS, GSAP |
| iOS and Android | Flutter |
| Laptop | Rust, Tauri |
| Hub and command line | Rust |
| Transfer | WebRTC data channels |

## Source

The code is in a private repository. This one holds the documentation, pictures and demo.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
