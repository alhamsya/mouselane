<h1><img src="docs/brand/MouseLane.svg" width="340" alt="MouseLane"></h1>

**Use one mouse and keyboard across two Macs.** Move the pointer to the edge of one screen and start typing on the other Mac. Each Mac runs its own apps. MouseLane sends input over your local network without streaming either screen.

## [Download MouseLane 0.4.23 for macOS](https://github.com/alhamsya/mouselane/releases/download/v0.4.23/MouseLane-v0.4.23-universal.dmg)

macOS 13 or later · One universal DMG for Apple silicon and Intel · English interface

[Installation guide](docs/installation.md) · [Release notes](https://github.com/alhamsya/mouselane/releases/tag/v0.4.23) · [SHA-256 checksum](https://github.com/alhamsya/mouselane/releases/download/v0.4.23/MouseLane-v0.4.23-universal.dmg.sha256)

> [!IMPORTANT]
> MouseLane 0.4.23 is signed locally and has not been notarized by Apple. macOS may block it on first launch. Read the [verification and security guidance](docs/installation.md#verify-the-download) before granting access. Testing on two physical Macs is still in progress.

## What’s new in 0.4.23

- **MouseLane → Settings…** (⌘,) opens a separate [update panel](docs/installation.md#open-settings) with the installed version and preferences for this Mac.
- MouseLane checks GitHub daily and downloads verified updates when pairing and sharing are off. Automatic installation is optional and starts off disabled. Choose **Later** to postpone automatic installation of that version for 24 hours.
- The pointer switches Macs when it reaches the selected edge in either direction. With two external displays, you can move directly between Monitor 2 and Mac B.

**Updating from 0.4.20?** [Install the DMG](docs/installation.md#install-and-open-the-app) once on each Mac. You can then manage future updates from Settings.

To check the version, choose **MouseLane → About MouseLane** next to the Apple menu. You can also [identify the running copy](docs/installation.md#check-the-version) or [inspect latency logs](docs/installation.md#inspect-latency-logs).

## Get started

1. Connect both Macs to the same local network. Open the DMG on each Mac and drag **MouseLane** to **Applications**.
2. On Mac B, choose **Receive Mouse and Keyboard**. On Mac A, the Mac with your mouse and keyboard, choose **Share Mouse and Keyboard**.
3. On Mac A, [choose a connection mode](docs/installation.md#choose-cable-or-wi-fi) and set **Mac B Position** to **Left**, **Right**, **Above**, or **Below**, then select Mac B by name. Compare the six-digit codes. Choose **Codes Match** on both Macs only if you recognize the other Mac and the codes match.
4. Move the pointer across the middle of the selected edge. The keyboard follows the pointer. Cross back to resume working on Mac A.

**Press Control–Option–G to disconnect immediately.** If the pointer stops at the edge, release any keys and mouse buttons first.

![Mac B can sit to the left, right, above, or below Mac A](docs/brand/Placement.svg)

## Multiple displays on Mac A

For **Mac A → Monitor 1 → Monitor 2 → Mac B**, choose **Right** and **Automatic · Monitor 2**. The pointer moves normally across all three local displays. Crossing the right edge of Monitor 2 transfers the pointer and keyboard to Mac B.

Drag the green **Mac B** tile to any free outer edge to change its position. [See how to arrange multiple displays](docs/installation.md#use-multiple-displays-on-mac-a).

## Settings and privacy

Click the Dock icon to open the connection window. The menu bar icon offers **Settings…**, [**Check Connection…**](docs/installation.md#check-the-connection) and **Launch at Login**. Both Macs must approve each new session, even after login.

MouseLane encrypts input during a session and keeps no typing history. Windows and clipboards stay separate. Only connect Macs you trust. If you use Tailscale, both Macs still need access to the same local network.

## Help

See the [setup and troubleshooting guide](docs/installation.md). To [report a problem](https://github.com/alhamsya/mouselane/issues/new), include your macOS version, Mac model, and steps to reproduce it. Leave out pairing codes, device names, IP addresses, and anything you typed.

This repository contains the guides, [original specification](docs/superpowers/specs/2026-12-25-mouselane-macos.md), [implementation plan](docs/superpowers/plans/2026-12-25-mouselane-macos.md), and [artwork](docs/brand/README.md). GitHub’s automatic **Source code** archives contain these public files. Choose the **.dmg** to install MouseLane.
