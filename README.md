<p align="center">
  <img src="https://helltar.com/projects/fosshine/logo.svg" width="128" alt="Fosshine">
</p>

<h1 align="center">Fosshine</h1>

<p align="center">
  An open-source alternative to the Fossibot+ app for the <b>Fossibot F1800</b> power station.<br>
  Works over the station's own Wi-Fi: no cloud, no account, no internet.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.helltar.fosshine"><img alt="Get it on Google Play" src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" height="50"></a>
  <a href="https://github.com/Helltar/fosshine/releases/latest"><img alt="Get the APK from GitHub" src="https://helltar.com/projects/fosshine/badge-github-apk.svg" height="50"></a>
</p>

<p align="center">
  <img alt="Android 10 or later" src="https://img.shields.io/badge/Android%2010%20or%20later-100f0d?logo=android&logoColor=3DDC84" width="186">
</p>

<p align="center">
  <img src="https://helltar.com/projects/fosshine/screenshots/main.png" width="30%" alt="Battery, input and output power, outputs and light">&nbsp;
  <img src="https://helltar.com/projects/fosshine/screenshots/charging.png" width="30%" alt="Charging settings and auto-off timers">&nbsp;
  <img src="https://helltar.com/projects/fosshine/screenshots/notification.png" width="30%" alt="The status notification with charge, power and time left">
</p>

## Features

- Charge, time left, battery temperature, input and output power
- AC, DC and USB outputs, and the light
- Charge power and limits, DC charging current, UPS or ECO mode
- Timers, screen brightness, button sound, output memory
- A status notification and a low-battery alert while the app is closed
- English and Ukrainian

## Connecting

1. Turn the station on.
2. Tap **Connect**, and pick `FOSS_…` if Android shows a list of networks.
3. Wait: after power-on the station takes a minute or two, then the app connects by itself.

The station lets in one phone at a time, so leave the offline mode of Fossibot+ first.

The permissions are optional. Location is how Android lets an app read a Wi-Fi name, and the station's
serial number is in it; nearby devices tells the app that the station is still starting up.

## Stations

| Model | |
|---|---|
| F1800 | tested |
| F3000 | same protocol, untested: a report is welcome |
| F2400 | a different platform, not supported |

## Safety

Fosshine writes only what the settings screen of Fossibot+ writes, within its ranges. It is not made or
endorsed by the vendor and comes with no warranty.

## Building

```bash
./gradlew testDebugUnitTest assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

`AGENTS.md` covers the code and the protocol. `tools/` holds the Python scripts the protocol was worked out
with; `send.py` there writes any register unchecked and can damage a station.

---

Fossibot is a trademark of its owner. Fosshine is an independent project, not affiliated with it.
