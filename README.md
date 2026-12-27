<p align="center"><img src="docs/icon.png" width="112" alt="Adham icon: a smiling boy in a white kufi"></p>

# Adham — prayer times on your Windows desktop

<p align="center"><img src="docs/widget.png" width="380" alt="The Adham widget showing the next prayer"></p>

**Adham** is a calm, small widget that sits on your Windows desktop and shows the
prayer times for your city: the next prayer with a countdown, today's five prayers,
sunrise, and the Hijri date. It is light, quiet and easy on the eyes: it rests calmly
on your desktop and only speaks up when it is time to pray.

<p align="center"><img src="docs/showcase.png" width="760" alt="Adham in different moments: next prayer, prayer time, sunrise and sunset scenes, light theme, Arabic"></p>

## Features

- **Next prayer and countdown**, plus all of today's times at a glance
- **"It's Asr time"**: the widget changes for a few minutes when each Adhan comes in
- **Adhan sound and Windows notifications**, with an optional reminder before each prayer
- **Hijri date** in English and Arabic; Ramadan touches (Iftar and Suhoor)
- **Sunrise and sunset scenes**: a soft sky and a rising or setting sun
- **Any city in the world**, with the common calculation methods and per-prayer adjustments
- **Monthly timetable** you can print, and the **Qibla direction**
- **English and Arabic**, dark and light themes, three sizes
- **Updates itself** safely (see below)

## Download and install

1. Download **`Adham-Setup-x.y.z.exe`** from the
   [latest release](https://github.com/ahmedshetta/adham-releases/releases/latest).
2. Run it. Windows may say **"Windows protected your PC"**, because the installer
   is not signed with a paid certificate: click **More info → Run anyway**.
3. Choose your country and city, and the widget appears on your desktop.

No administrator rights are needed. It installs for your Windows user only.

## Automatic updates

Adham checks this page every few hours and installs a new version by itself at a
quiet moment: never close to a prayer time, and never while the Adhan is playing.
Your settings are kept. You can turn this off, or check now, in
**Settings → Look → Updates**.

Every update is protected. Adham installs it only if:

- its `latest.json` is signed with the author's private Ed25519 key, which exists only
  on the author's PC and is checked against the public key built into Adham;
- the installer's SHA-256 fingerprint matches the signed one exactly; and
- it was downloaded over HTTPS from this repository.

The source code is kept in a separate private repository. This repository holds only
the signed release files.

## Credits

Made by **Ahmed**.
Designed and built together with **[Claude](https://claude.com/claude-code)**, the AI
assistant by Anthropic, using Claude Code.
