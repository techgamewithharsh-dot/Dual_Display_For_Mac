# Dual Monitor for Mac — iPhone & iPad Screen Mirroring

<img src="icon.png" width="140" alt="Dual Monitor for Mac app icon">

Use an iPhone or iPad as a display companion for your Mac. Dual Monitor for Mac is a screen-mirroring and second-display project with USB and Wi-Fi connection workflows, touch interaction, and trackpad-style gestures.

**[Project website](https://techgamewithharsh-dot.github.io/Dual_Display_For_Mac/) · [Mac downloads](https://github.com/techgamewithharsh-dot/Dual_Display_For_Mac/releases) · [Report an issue](https://github.com/techgamewithharsh-dot/Dual_Display_For_Mac/issues)**

## Download and availability

The **v1.0.0** release includes `Dual.Monitor.For.Mac.Installer.dmg`. Download it from the [release page](https://github.com/techgamewithharsh-dot/Dual_Display_For_Mac/releases/tag/v1.0.0).

The connection workflow needs **both the Mac host and an iOS client**. The repository currently labels the iOS App Store link as coming soon. Check the project website for client availability before expecting to complete setup.

This repository contains the landing page and icon, with the Mac installer distributed through Releases. Native application source code is not included in this checkout.

## What the project offers

The published product overview describes:

| Capability | Intended use |
| --- | --- |
| USB connection | A wired display connection between your Mac and iPhone or iPad |
| Wi-Fi connection | A wireless connection workflow |
| Direct touch and trackpad gestures | Interact with the Mac from the mobile display |
| Audio forwarding | Listen to Mac audio on the connected device |
| Resolution and color controls | Adjust display scaling and appearance |
| Virtual controller overlay | Use on-screen game controls |

Actual resolution, refresh rate, latency, device support, and feature availability depend on the installed builds and hardware. This repository does not include performance benchmarks establishing 4K, 120 FPS, or zero-latency operation.

## Connect your devices

Once a compatible iOS client is available:

1. Download and open the Mac installer from Releases, then follow its installation instructions.
2. Install the corresponding iOS client using the official link supplied by the project.
3. Connect the iPhone or iPad by USB, or place both devices on the same Wi-Fi network.
4. Open the Mac host and the iOS client.
5. Enter the Mac host's four-digit pairing PIN into the client.

## Gesture reference

The product documentation describes these mappings; support may vary by build:

| Gesture | Action |
| --- | --- |
| One-finger tap / drag | Click / drag |
| Two-finger scroll / pinch | Scroll / zoom |
| Two-finger tap | Right-click |
| Two-finger double tap | Smart Zoom |
| Two-finger horizontal swipe | Back / forward |
| Three-finger swipe up / down | Mission Control / App Exposé |
| Three-finger swipe left / right | Switch desktops |
| Three-finger double tap | Dictionary lookup |
| Four-finger pinch in / out | Launchpad / desktop |
| Five-finger tap | Siri |

## Troubleshooting and feedback

If pairing fails, confirm that both apps are installed, the USB cable supports data, or both devices share the same Wi-Fi network. Reopen both apps and retry pairing.

When [reporting a problem](https://github.com/techgamewithharsh-dot/Dual_Display_For_Mac/issues), include Mac and iOS device models, operating-system versions, app versions, USB or Wi-Fi connection type, and steps to reproduce. Do not post the pairing PIN.

## Landing page development

Open [index.html](index.html) locally, or serve this directory with:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Visit **http://localhost:8080** to preview the marketing page. This does not launch the native mirroring app.

Created by [Harsh Paun](https://github.com/techgamewithharsh-dot).
