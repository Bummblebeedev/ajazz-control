<p align="center"><img src="docs/assets/social.png" alt="AJAZZ Control" width="100%"></p>

# AJAZZ Control

**Unofficial Windows software for the AJAZZ AK820 Max Plus.** Remap keys, paint per-key RGB, run live effects and record macros. One small exe with no installer.

**[Download AJAZZ.exe](https://github.com/Bummblebeedev/ajazz-control/releases/latest/download/AJAZZ.exe)** · [Website](https://bummblebeedev.github.io/ajazz-control/) · [All releases](https://github.com/Bummblebeedev/ajazz-control/releases)

> Status: **Beta**. Connecting and reading status have been tested on a real AK820 Max Plus.

## Features

- **Remap any key**: Base and Fn layers. Assign keys, media controls, app shortcuts, key combinations or macros. Drag to select several keys at once.
- **Per-key RGB, drag to paint**: Pick a colour and drag across the keyboard. Alt erases. A spectrum fill, presets and recently used colours are one click away.
- **16 effects, previewed**: Every built-in effect plays on an on-screen keyboard as you tune brightness, speed, direction and colour.
- **Live effects**: Reactive ripple, aurora and a typing heatmap, rendered by the app in real time from your key presses.
- **Macro recorder**: Record key sequences with their timing, adjust the delays, then put them on any key.
- **Profiles**: Keep separate setups for work and games. Switch from the title bar and import or export them as files.
- **Game mode**: Block the Windows key, Alt+Tab and Alt+F4 while you play. It keeps working from the system tray.
- **Performance**: Key response time, sleep timer, and whether the top row sends F-keys or media keys.
- **Battery at a glance**: Battery level and connection mode (wired or 2.4 GHz) sit in the title bar.

## Install

1. Install the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) (x64) if you don't have it. WebView2 is already part of Windows 11.
2. Download **AJAZZ.exe** from the [latest release](https://github.com/Bummblebeedev/ajazz-control/releases/latest). There's no installer.
3. Quit the stock AJAZZ driver, connect the keyboard with the USB cable or the 2.4 GHz receiver, and run the app.

Windows SmartScreen may warn because the exe isn't code-signed: click **More info**, then **Run anyway**.

SHA-256 of v1.1.0:

```
a3b31f852472af63e49c555b8fedb0fe0a7432323c129be87ff7dbd77f62d0a2  AJAZZ.exe
```

## Screenshots

**Lighting**

<img src="docs/assets/ajazz-lighting.png" alt="Lighting" width="100%">

**Per-key colour**

<img src="docs/assets/ajazz-paint.png" alt="Per-key colour" width="100%">

**Key remap**

<img src="docs/assets/ajazz-keys.png" alt="Key remap" width="100%">

## Problems

Open an [issue](https://github.com/Bummblebeedev/ajazz-control/issues) with your keyboard model and what happened.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or supported by AJAZZ. AJAZZ and product names belong to their respective owners. The software is provided as is, without warranty. Use it at your own risk.

This repository contains release builds only.
