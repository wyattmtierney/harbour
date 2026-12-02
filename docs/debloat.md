# Optional: hide preinstalled apps

Harbour never removes anything from your TV. This guide is for people who want to go further and hide preinstalled apps and ad services. **It's optional, needs a computer, and you do it at your own risk.**

Everything here is reversible without a factory reset, and a factory reset puts everything back regardless.

## 1. Turn on debugging

1. Settings › Device Preferences › About.
2. Highlight **Build** (on some TVs it's called **Android TV OS build**) and press OK about 7 times until you see "You are now a developer."
3. Back in Device Preferences, open **Developer options** and turn on **USB debugging**. If your TV also offers **Network debugging** or **ADB debugging**, turn that on too.
4. Note the TV's IP address from Settings › Network. A DHCP reservation on your router keeps it from changing.

## 2. Connect

Install Google's **SDK Platform-Tools** on your computer, open a terminal in that folder, then:

```sh
adb connect <tv-ip>:5555
adb devices          # should list <tv-ip>:5555  device
```

Accept the prompt on the TV and tick "Always allow."

## 3. List and back up packages

```sh
adb shell pm list packages -s | sort > packages-backup.txt
```

Keep this file. Look up any package name you don't recognise before touching it.

## 4. Hide a package

```sh
adb shell pm uninstall -k --user 0 <package.name>
```

Restore it:

```sh
adb shell cmd package install-existing <package.name>
```

## Never hide

- The stock launcher, **until** Harbour is working as your home and you've tested the Home button.
- Google Play Services and the Play Store.
- Settings, the setup wizard, or anything with `tvprovider`, `tvinput` or `setupwizard` in the name.
- Your TV's input/tuner services. HDMI switching may break.

Package names vary by brand, region and build, so this guide deliberately has no "kill list." If you put one together for a specific TV model, please contribute it with the model and build number.

## System updates

Some updates re-enable hidden packages. Re-run step 4 after an update if things come back.
