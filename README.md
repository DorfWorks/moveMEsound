<img width="360" height="360" alt="moveMEsound logo" src="https://github.com/user-attachments/assets/40bd33d1-0050-4e6f-9777-9a51c3ed61b6" /> <img height="360" alt="moveMEsound main window" src="docs/screenshot.png" />

# moveMEsound

### Move your window. Your sound follows.

Developed by **DorfWorks**

**100% free. No data collection.**

## About

moveMEsound is a Windows 11 audio management utility designed to automatically switch application audio between speakers based on which monitor the application window is located on.

No more manually changing audio devices when moving between your desktop, television, or secondary monitors.

## Core Features

- Automatic monitor-based audio routing
- Intelligent window movement detection
- Monitor-specific audio device assignments
- Multi-monitor audio management
- Volume and mute for each monitor's speakers
- **SYNC** button that re-checks every display, speaker and app, and fixes sound in the wrong place
- Choose fixed speakers for any app
- Play an app on several displays' speakers at once
- Update check at launch
- Light and dark themes that can match Windows

## How It Works

1. Choose the speakers for each display.
2. Move an app's window to another display, and its sound moves to that display's speakers. Move it back, and the sound comes back too.
3. To change one app, click its speakers in the list:
   - **Follow display:** the sound moves with the window. This is the default.
   - **Shared:** the app plays on every display ticked under **Shared speakers**.
   - **A specific speaker:** the app always uses that one.

moveMEsound runs in the system tray and can start with Windows. When you pause or exit it, open apps get their original speakers back.

## Ideal For

- Multi-monitor desktop setups
- PC gaming and streaming
- Home theater PCs
- Desktop and television configurations

## Project Details

- **Developer:** DorfWorks LLC
- **Price:** 100% free
- **Latest version:** [see Releases](https://github.com/DorfWorks/moveMEsound/releases/latest)
- **Platform:** Windows, with macOS and Linux versions planned
- **Type:** desktop app that runs in the system tray

## Requirements

| Windows version | Supported? |
|---|---|
| Windows 11 (64-bit, Intel or AMD) | Yes |
| Windows 11 on ARM | Should work, not tested yet |
| Windows 10 version 21H2 or later (64-bit, Intel or AMD) | Should work, not tested yet. Shared speakers may not be available |
| Windows 10 32-bit or ARM | No |

If you try it on a version that hasn't been tested, please share how it went in the Issues section.

## Privacy

moveMEsound does not collect any data. Your settings stay on your PC.

It only goes online to check GitHub for a newer version at launch, and you can turn that off in the app.

## Downloads

1. Download `moveMEsound-Setup.exe` from the [Releases](https://github.com/DorfWorks/moveMEsound/releases) section.
2. Run it and follow the steps. It installs just for you, so no administrator rights are needed.
3. Choose the speakers for each display. **Test** plays a chime so you can tell them apart.

To update, run the newer installer. Your settings are kept. To remove it, use Settings > Apps > Installed apps.

### Security Warnings

moveMEsound is not code signed, because signing certificates are expensive. Windows or your antivirus may show a warning, or flag the file as a false positive, when you download or first run it.

If you're worried, you can check the file yourself before running it:

- [Jotti's malware scan](https://virusscan.jotti.org/)
- [VirusTotal](https://www.virustotal.com/gui/home/upload)

Only download moveMEsound from this repository's [Releases](https://github.com/DorfWorks/moveMEsound/releases) section.

## Good to Know

- **Sound moves per app, not per window.** Windows keeps one speaker choice per program. If one browser has windows on two displays, both use the speakers of the window you moved last.
- **Shared speakers have a small delay.** The extra speakers play slightly behind the first, which can sound like an echo if they're in the same room.
- **Apps closed before moveMEsound exits** may reopen on the speakers they last used. Run moveMEsound again, or reset it in Settings > System > Sound > Volume mixer.
- **Windows updates:** moveMEsound relies on an internal Windows feature, so a major update could affect it.

## Support

Use the Issues section to report bugs, request features, or provide feedback.

---

Copyright © 2027 DorfWorks LLC. All rights reserved.

**Built from curiosity. Driven by code.**
