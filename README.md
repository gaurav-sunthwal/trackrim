# Trackrim

Turn the edges of your MacBook trackpad into controls. Slide along an edge to change the volume, the screen brightness or the keyboard light, swipe to skip tracks, and double-tap a corner to run a shortcut.

**[Website and free beta](https://trackrim.gauravsunthwal.dev)**

[![Trackrim website: a MacBook trackpad with volume, brightness, keyboard light and track controls on its edges](docs/website.png)](https://trackrim.gauravsunthwal.dev)

Trackrim is a small native menu-bar app written in Swift. It has no dependencies, makes no network requests and collects nothing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/settings-dark.png">
  <img src="docs/settings-light.png" width="728" alt="Trackrim settings: a drawing of the trackpad with an action on each edge and corner">
</picture>

## Gestures

All gestures use one finger. These are the defaults, and every one can be changed.

| Where | Gesture | Does |
|---|---|---|
| Right edge | Slide up or down | Volume |
| Left edge | Slide up or down | Screen brightness |
| Top edge | Slide left or right | Keyboard light |
| Bottom edge | Swipe right or left | Next or previous track |
| Top left corner | Double-tap | Mute |
| Other corners | Double-tap | Off until you choose something |

A corner can mute, play or pause, lock the screen, open the screenshot bar, show Mission Control, open an app, or run a shell command or AppleScript.

Trackrim ignores the edges while you type or click, and cancels as soon as a second finger touches the trackpad, so scrolling and other gestures work as usual.

## Install

Trackrim is in free beta until 31 March 2027 and needs macOS 13 or later. Get it from [trackrim.gauravsunthwal.dev](https://trackrim.gauravsunthwal.dev): leave your email, then paste the install command into Terminal. The [privacy page](https://trackrim.gauravsunthwal.dev/privacy) says what the website and installer collect.

Look for the hand icon in the menu bar. If the notch hides it, open Trackrim again to show its settings.

### Permissions

| Permission | Why | Without it |
|---|---|---|
| Accessibility | Trackrim presses the media keys for you | Skipping tracks and play or pause don't work. Everything else does. |
| Automation | macOS asks if an AppleScript you assigned controls another app | That script doesn't run |

## Customize

Choose **Settings…** from the menu-bar icon.

- **Gestures:** click an edge or corner on the drawing and choose what it does. Set the edge width, reverse a direction, or swap left and right.
- **Feel:** slide speed, how far to move before a slide starts, and how long to ignore the edges after typing.
- **General:** open at login, the on-screen level, permissions and reset.

Settings are plain `defaults` keys, so you can script them. Changes made in Terminal apply the next time Trackrim starts.

```bash
defaults write dev.gauravsunthwal.trackrim edge.top skipTracks
defaults write dev.gauravsunthwal.trackrim corner.bottomRight shellCommand
defaults write dev.gauravsunthwal.trackrim cornerCommand.bottomRight "open -a Calculator"
```

| Key | Values |
|---|---|
| `edge.left` `edge.right` `edge.top` `edge.bottom` | `volume` `brightness` `keyboardBacklight` `skipTracks` `none` |
| `edgeReversed.left` and so on | `-bool true` or `false` |
| `corner.topLeft` `corner.topRight` `corner.bottomLeft` `corner.bottomRight` | `mute` `playPause` `lockScreen` `screenshot` `missionControl` `openApp` `shellCommand` `appleScript` `none` |
| `cornerCommand.topLeft` and so on | The command, script or path to the app |
| `edgeSize` | `0.04` to `0.15` of the trackpad width |
| `sensitivity` | `0.4` to `2.4` |
| `minTravel` | `0.03` to `0.12` of the trackpad |
| `typingPause` | `0` to `1.5` seconds |
| `showHUD` `hudAtTop` | `-bool true` or `false` |

## How it's built

- **App:** Swift, with AppKit for the menu bar and SwiftUI for the settings. It reads raw finger positions from the trackpad, a gesture recognizer turns them into slides, swipes and double-taps, and CoreAudio and system frameworks change the levels.
- **Avoiding accidents:** a slide must start at the edge and move along it. Typing, clicking or a second finger cancels it.
- **Website:** Next.js, React and TypeScript, with a playable trackpad that responds to scrolling and dragging. Signups and installs are kept in Postgres and shown on a private admin page.
- **Installer:** a shell script that checks the download against its SHA-256 before installing.
- **Tests:** 37 unit tests cover the gestures, settings and system controls.

The source code isn't public. This repository is for information, bug reports and ideas.

## Limitations

- **Private frameworks.** macOS has no public way to read finger positions or set the brightness and keyboard light, so Trackrim uses `MultitouchSupport`, `DisplayServices`, `CoreBrightness` and `login`. A macOS update can break them, and apps that use them can't be sold on the Mac App Store. If one stops working, Trackrim shows a message.
- **Tested on one Mac:** a MacBook Air (M1) with macOS 27.2. Reports from other models are welcome.
- **Built-in trackpad only.** A Magic Trackpad is ignored.
- **The cursor still moves** while you slide, and with tap to click on, a corner double-tap also clicks.
- **External displays** can be dimmed only if macOS itself can dim them.

## Uninstall

Turn off **Open at Login** in the menu, quit Trackrim, and delete the app. To remove its settings too, run `defaults delete dev.gauravsunthwal.trackrim`.

## License

Copyright (c) 2026 Trackrim. All rights reserved. The beta is free to use until it ends: see [LICENSE](LICENSE).
