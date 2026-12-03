# Harbour

**A quiet, ad-free home screen for Android TV and Google TV.**
Your apps, your teams, your inputs, and nothing sponsored.

> **Status:** being built on top of [Free My TV](https://github.com/wyattmtierney/free-my-tv), on its [`harbour` branch](https://github.com/wyattmtierney/free-my-tv/tree/harbour). This repo holds the design spec. See [`docs/SPEC.md`](docs/SPEC.md) and the [build progress](docs/SPEC.md#11-build-progress).

![Harbour home screen: tonight's game card, followed teams, pinned apps and HDMI inputs](docs/img/home.png)
<sub>Design mockup. Schedule details are illustrative.</sub>

---

## Why

Stock TV home screens are built to sell things. Rows of sponsored shows push the apps you actually use below the fold, live sports are three clicks deep, and the settings you need are buried.

Harbour replaces that screen with one that only shows what you've chosen:

- **Tonight:** if a team you follow plays tonight, it's the big card at the top, one press from the app that's showing it.
- **Up to six pinned apps and your HDMI inputs**, renamed to what's plugged into them.
- **Nothing else.** No ads, no "recommended for you," no tracking.

## Features

| | |
|---|---|
| **Two-minute setup** | Pick apps, follow teams (optional), choose a look. Everything can be changed later. |
| **Your look** | 6 accent colours, Dark / OLED black / Dusk themes, compact or comfortable layout, 12- or 24-hour clock. |
| **Your layout** | Reorder or hide any home row from Settings › Home layout. |
| **Sports, done right** | Follow teams or whole leagues across every sport and league in the schedule feed: hockey, basketball, football, soccer, baseball, racing, golf, tennis, MMA and more. Search by name or voice. Spoiler mode hides scores until you press OK. |
| **Take it with you** | Save your setup to a USB stick and plug it into a friend's TV running Harbour to use it in **guest mode**. Their TV's own home comes back when you leave, or after 4 hours idle. |
| **Works offline** | No internet? Inputs and USB media still work, and Harbour tells you plainly what's waiting on a connection. |
| **Private by default** | No account. No analytics. Crash reports are opt-in. Your setup lives on your TV. |

## Compatibility

- Android TV and Google TV devices. Minimum Android version: _TBD in the spec_.
- Tested on: _none yet_. Device reports are very welcome. Please open an issue with your TV model and Android build.

## Install

Harbour isn't released yet. Once it is:

1. Download the latest `harbour-x.y.z.apk` from [Releases](../../releases).
2. Sideload it with your preferred method (e.g. *Downloader* or `adb install`).
3. Open Harbour and follow setup.

### Making Harbour your Home button

Installing a launcher isn't always enough. On many Google TV devices the remote's Home button stays wired to the stock home screen. Harbour offers two ways around this:

1. **Home-button override (no computer).** During setup, Harbour asks you to turn on its Accessibility service. It only watches for the Home button and opens Harbour instead. Turn it off any time to get the stock home back.
2. **ADB (most reliable).** From a computer on the same network:
   ```sh
   adb connect <tv-ip>:5555
   adb shell cmd package set-home-activity <harbour.package>/<HomeActivity>
   ```
   Undo with the same command pointing at your TV's original launcher.

> ⚠️ Google TV updates have broken Home-button overrides for other launchers before. If the Home button stops opening Harbour after an update, please open an issue with your device and build number.

### Optional: hide preinstalled apps

Harbour never uninstalls anything. If you want to go further, the [debloat guide](docs/debloat.md) shows how to hide preinstalled packages with `adb shell pm uninstall -k --user 0 <package>`, which is reversible with `cmd package install-existing`. It needs a computer and is entirely optional.

## Privacy

- Your setup is stored on the TV only. Saving it to USB is something you do on purpose.
- No cloud account, no phone app, no pairing.
- Sports schedules come from public sports data feeds. Only league and team IDs are requested, never anything about you.
- Crash reports are **off** unless you turn them on.

## Design

- **Build spec:** [`docs/SPEC.md`](docs/SPEC.md). Screens, states, tokens, focus rules, and the setup file format.
- **Figma file and clickable prototype:** coming soon.

## Contributing

Issues and PRs welcome. Good first contributions:

- Build a screen from the spec (each one is self-contained).
- Test on your TV and report what happens with the Home button.
- Add a league to the schedule provider (see *Schedule providers* in the spec).

Please keep to the [focus and selection rules](docs/SPEC.md#4-focus-and-selection) when building anything a remote can reach.

## Licence

[MIT](LICENSE) © 2026 Wyatt Tierney

---

*Harbour is an independent project and isn't affiliated with Google, Hisense, or any streaming service or sports league. App and team names belong to their owners.*
