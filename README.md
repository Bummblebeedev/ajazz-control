<p align="center"><img src="docs/assets/social.png" alt="AJAZZ Control" width="100%"></p>

# AJAZZ Control

Unofficial Windows software to remap keys, set the lighting and record macros. For the AJAZZ AK820 Max Plus.

**[Download AJAZZ.exe](https://github.com/Bummblebeedev/ajazz-control/releases/latest/download/AJAZZ.exe)** or read the [website](https://bummblebeedev.github.io/ajazz-control/).

## What it does

- **Remap any key.** Click or drag across keys, then give them a key, a media control, a shortcut, a combination or a macro.
- **See the effect first.** Every effect plays on the on-screen board while you set brightness, speed, direction and colour.
- **Live lighting.** Reactive ripple, aurora and a typing heatmap, drawn by the app while it runs.
- **Response and sleep.** Choose a response gear, the sleep timer and whether the top row sends F-keys or media keys.

## Before the first launch

- **.NET 8 Desktop Runtime.** Install the x64 runtime from [Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) if it is missing. WebView2 already ships with Windows 11.
- **Quit the AJAZZ driver.** Close the stock driver from its tray icon, so only one program talks to the keyboard.
- **SmartScreen.** The exe is not code-signed. Choose More info, then Run anyway. Check the file against this SHA-256:

```
a3b31f852472af63e49c555b8fedb0fe0a7432323c129be87ff7dbd77f62d0a2  AJAZZ.exe
```

## Questions

**Is this made by AJAZZ?**
No. It is an independent project, not affiliated with or endorsed by AJAZZ. The protocol was worked out from the stock driver so the keyboard can be used with other software.

**Which keyboards work?**
The AJAZZ AK820 Max Plus, over the USB cable or the 2.4 GHz receiver. Other AJAZZ models speak different protocols.

**Is it safe for the keyboard?**
Connecting and reading the battery and mode have been tested on a real AK820 Max Plus. Use it at your own risk; Settings, Restore factory settings resets the keyboard.

**Where are my settings?**
Profiles stay in `%APPDATA%\AJAZZ` on your PC. There are no accounts, no telemetry and nothing online.

## Screens

<img src="docs/assets/ajazz-keys.png" alt="Remap any key" width="100%">

<img src="docs/assets/ajazz-lighting.png" alt="See the effect first" width="100%">

<img src="docs/assets/ajazz-live.png" alt="Live lighting" width="100%">

<img src="docs/assets/ajazz-perf.png" alt="Response and sleep" width="100%">

---

Unofficial software. Not affiliated with, endorsed by or supported by AJAZZ. AJAZZ and product names belong to their respective owners. Provided as is, without warranty. This repository holds release builds only.
