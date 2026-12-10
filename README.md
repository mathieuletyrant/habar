# 🏠 HABar

A native macOS menu bar app for [Home Assistant](https://www.home-assistant.io). Fast, live, and built with SwiftUI and Liquid Glass.

<p align="center"><img src="docs/screenshot.png" width="400" alt="HABar popover: alarm, sensors, energy by room, cameras"></p>

- ⚡ **Live**: one persistent WebSocket (`subscribe_entities`), no polling. The popover opens already up to date.
- 🌡️ **Sensors and toggles**: Control Center–style tiles. Tap a light, switch or fan to toggle it.
- 📹 **Cameras**: snapshot grid, click to enlarge. Refreshed every 2 s while open and never in the background (each snapshot wakes battery cameras); the last frame is cached on disk so reopening is instant.
- ♨️ **Climate**: thermostats, ACs and heaters as compact tiles named after their room; click for mode and target.
- 🛡️ **Alarm**: a header badge; arm without a code, disarm with your PIN (asked only when HA requires one).
- 🔌 **Rooms**: every HA room with its temperature, humidity and live power (from your HA Energy dashboard, same source and hierarchy as HA's power flow card).
- 🔔 **Notifications and updates**: HA persistent notifications and available updates, with release notes and one-click install.
- 💬 **Mac notifications**: notifications your automations already send to your phone also show up on the Mac, without changing them.
- 📊 **Menu bar**: pick what shows next to the icon, e.g. alarm lock state and total power.
- 🔗 **Links**: `habar://` links toggle a light or call any service from a launcher quicklink (Tinycast, Raycast, Alfred) or the shell.
- 🎨 Drag and drop dashboard sections, light/dark/auto theme, French or English.

## 📋 Requirements

- macOS 26 or later
- Xcode 26 or later, to build (the Command Line Tools alone lack the SwiftUI macros)

## 🚀 Install

With Homebrew (Apple Silicon):

```sh
brew tap mathieuletyrant/tap
brew trust --tap mathieuletyrant/tap   # Homebrew 7+ only loads third-party taps you trust
brew install --cask habar
```

Or in a `Brewfile`:

```ruby
tap "mathieuletyrant/tap"
cask "mathieuletyrant/tap/habar"
```

Updates: `brew update && brew upgrade --cask habar` (or a plain `brew upgrade`).

The app isn't notarized (no Apple Developer account), so the cask removes the quarantine flag during install.

From source:

```sh
git clone git@github.com:mathieuletyrant/habar.git
cd habar
./build.sh install   # builds, copies to /Applications and launches
```

`./build.sh` alone builds `build/HABar.app` without installing it.

To publish a new version, commit your changes then run `./build.sh release` (patch bump) or `./build.sh release 1.2.0`.
It tags and pushes; GitHub Actions runs the tests, publishes the release and updates the Homebrew cask, so users get it with `brew update && brew upgrade`.
The workflow needs a `TAP_TOKEN` secret: a fine-grained token with *Contents: read and write* on `homebrew-tap`.

## ⚙️ Setup

1. In Home Assistant, open your profile → **Security** → **Long-lived access tokens** → create one.
2. Click the house icon in the menu bar. Settings open on first launch.
3. Enter your server (e.g. `homeassistant.local:8123` or your Nabu Casa URL) and the token, then **Connect**.
4. **Add entities**, then use the ▦ / ▭ toggles on each one to show it on the dashboard and/or in the menu bar.

The token is stored in the macOS Keychain. Because the app is signed locally, macOS asks for Keychain access after each rebuild: choose **Always Allow**.

**Tip**: launching HABar from Spotlight or Raycast opens the popover.

## 🗂️ Configuration file

Settings live in `~/.config/habar/config.json` (pretty-printed, so you can keep it in your dotfiles; a symlink is preserved).
Every key is optional; a tile only needs an `entityId` (its kind is guessed from the domain):

```json
{
  "language": "en",
  "tiles": [
    { "entityId": "alarm_control_panel.home", "inMenuBar": true },
    { "entityId": "sensor.house_power", "inMenuBar": true, "inDashboard": false },
    { "entityId": "camera.front_door" }
  ]
}
```

The server URL and token are not in there: they're per Mac (UserDefaults and Keychain), entered once in Settings. The file is read at launch.

## 💬 Mac notifications

When an automation calls a `notify.*` service (e.g. `notify.mobile_app_my_iphone`), HABar can mirror it as a macOS notification: same title and message, and clicking it opens the notification's `data.url`, like a tap on the phone. Your automations stay unchanged.

Pick the services to mirror in **Settings → Notifications on this Mac** (phones are listed by their device name), or in `config.json`:

```json
{ "mirrorNotify": ["mobile_app_my_iphone"] }
```

It relies on HA's `call_service` events, so the token must belong to an admin user, and HABar has to be running. If nothing shows up, check that macOS allows HABar's notifications (Settings shows a warning when it doesn't).

## 🔗 habar:// links

HABar answers `habar://` links, so a launcher quicklink (Tinycast, Raycast, Alfred…) or a shell `open` can control HA through the app's existing connection: no token anywhere else, and the popover stays closed.

| Link | Does |
|---|---|
| `habar://toggle/light.desk_lamp` | Toggles a light, switch, fan, `input_boolean`… |
| `habar://call/scene/turn_on?entity_id=scene.evening` | Calls any service |
| `habar://call/light/turn_on?entity_id=light.desk_lamp&brightness=80` | Extra fields become service data (numbers stay numbers) |

In a launcher, paste the link itself as the quicklink URL (not `open "…"`). From a terminal: `open "habar://toggle/light.desk_lamp"`.

## 🔌 Energy by room

HABar reads the individual devices of your HA **Energy dashboard** (with their power sensor) and groups them by area and floor. A device "included in" another only counts what its children don't.
If you show a whole-house power sensor as a tile, the gap between it and the rooms appears as **Other**.

Without Energy dashboard devices, HABar falls back to every power sensor.

## 🧱 Project layout

```
Sources/Core/   HAClient (WebSocket, state, energy), models, Keychain, localization
Sources/Tiles/  one file per tile type: sensor, camera, alarm, energy
Sources/UI/     app and popover, dashboard, settings, entity picker, inbox, shared styles
tools/          make-icon.swift renders Resources/AppIcon.icns
```

To add a language, add its dictionary in `Sources/Core/Localization.swift`. `build.sh` warns about untranslated strings.
