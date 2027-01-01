# Sony BRAVIA TV Launcher — 5.5 Beta

A personal project to give older Sony Android TVs a cleaner, more configurable home screen without replacing the television itself. I started building this because my 2017 BRAVIA still has an excellent picture, but its original home screen and older software feel dated.

Build with chatgpt and codex ( 10 hours plus )

> **Development preview — Version 5.5 Beta (Coffee build).** This project is still being tested. There are bugs and improvements outstanding. This repository is a showcase and development log, not a download page. No APK or source code is being released here at present.

## Screenshots

**Home screen — actual TV capture (location redacted for privacy)**

<img width="1920" height="1080" alt="Sony BRAVIA launcher home screen with custom app tiles, clock and weather" src="https://github.com/user-attachments/assets/1d520f3a-7d2c-496e-b84f-e096012ec283" />

**Settings menu — background, layout, typography, icons, focus style, date/time, weather, USB backup and sync, TV settings and diagnostics.**

<img width="1920" height="1080" alt="Sony BRAVIA launcher settings panel, including appearance options and creator QR links" src="https://github.com/user-attachments/assets/afabf0d0-2ad9-4750-b325-61af1ef8de60" />

**Network monitor — connection status for LAN, Wi-Fi and Internet, active TV interface, and live download/upload traffic. Press OK to open Network & Internet settings.**

<img width="1920" height="1080" alt="Network status popup with Ethernet connection and live traffic" src="https://github.com/user-attachments/assets/b38e9b18-3829-46cb-ba12-3a03c93faeb3" />

**Weather forecast — current conditions, temperatures, wind speed and three-day forecast (location redacted).**

<img width="1920" height="1080" alt="Weather forecast panel with current conditions and three-day forecast, location hidden" src="https://github.com/user-attachments/assets/85955a40-844e-464f-b973-cb54b0e97995" />

**Inputs — the TV’s input menu gives quick access to digital TV, streaming channels, HDMI ports, AV/component and screen mirroring. Actual switching depends on Sony firmware.**

<img width="1920" height="1080" alt="TV input selection panel" src="https://github.com/user-attachments/assets/a692abec-2065-400e-ba86-f1371f6a4c95" />

**Background — choose a built-in scene or upload a personal image; access live wallpapers from the same menu.**

<img width="1920" height="1080" alt="Background selection with built-in wallpaper options" src="https://github.com/user-attachments/assets/7ac929f9-9b91-4a2e-a75c-50d485f4a3c6" />

**Layout — set the number of rows, icons per row, app order and visibility of app/home controls, with a home-screen preview.**

<img width="1920" height="1080" alt="Customisable app rows and live home-screen layout preview" src="https://github.com/user-attachments/assets/10ebbb3b-2c4e-4a7a-a118-2cc1601a98bd" />

**Live wallpapers — select animated wallpapers, import videos from the TV, manage imported videos, browse wallpaper feeds, enter a video or image URL, or return to a static background.**

<img width="1920" height="1080" alt="Live wallpaper options and 1080p playback recommendation" src="https://github.com/user-attachments/assets/a848c258-8e25-42fe-a99d-f32054ccb123" />

## My test television

| Item | Specification |
| --- | --- |
| Model | Sony BRAVIA KD-65XE9005 (2017) |
| Display | 65-inch 4K UHD (3840 × 2160) |
| Operating system | Android TV 9 (Pie) |
| Firmware | PKG6.7220.0365EUA |
| Platform | BRAVIA_ATV2_EU (UK / Europe) |

Other Sony models and other Android TV versions have not been confirmed compatible.

The goal is to make better use of existing hardware, not to pretend it is a new television.

## Features and options

| Feature | What it does |
| --- | --- |
| Home screen | A customised, remote-friendly app launcher designed for viewing from the sofa. |
| App tiles | Access installed apps, organise their order, adjust tile style, rounded corners, app labels and icons. |
| Appearance | Built-in and uploaded static backgrounds, live wallpaper options, app icon packs and configurable grid layout. |
| Layout | Set app rows, icons per row and app order, choose app display and home controls, and preview the result. |
| Inputs | Quick access to TV, HDMI, AV/component and screen mirroring shortcuts where supported by the firmware. |
| Live wallpapers | Animated wallpapers, local video imports, wallpaper feeds and video/image URLs. For the tested older BRAVIA, use 1080p or lighter video rather than 4K. |
| Clock and date | Customisable on-screen time and date display. |
| Weather | Configurable location and weather display with current conditions, wind speed and three-day forecast. Refresh intervals of 5, 15, 30 or 60 minutes when internet access is available. |
| Network indicator | Shows available connection/interface information and live upload/download activity; provides a shortcut to network settings. Speed readings are observed traffic, not a full broadband speed test. |
| Navigation | Designed around directional-pad movement and Select/Back on the Sony remote. |
| Sony Apps menu | Opens Sony’s standard right-hand all-apps menu, retaining the familiar native app experience. The physical APPS button also opens this menu on the tested BRAVIA. |
| Bluetooth | A direct home-screen shortcut opens Sony’s standard Bluetooth settings menu, avoiding the need to navigate through several layers of TV settings. Pairing and device management remain handled by Sony’s own interface. |
| User profiles | Create and manage personalised profiles with a name, profile icon and PIN protection. |
| Day and night mode | Switch between day and night presentation modes to suit the viewing environment. |
| Settings | Personalise the launcher layout and presentation. |
| Creator links | YouTube and Buy Me a Coffee shortcuts/QR support as part of the latest development build. |

## What it can and cannot do

**The launcher can:**

- Provide a different home screen for installed Android TV apps.
- Improve how frequently used apps are organised and accessed.
- Display useful information such as weather, time, date and network activity.
- Offer a more personal appearance while using the TV's existing Android environment.
- Open the native Sony Apps and Bluetooth menus directly from the home screen, without unnecessary menu navigation.
- Provide named profiles with icons and PINs, plus day and night display modes.

**The launcher cannot:**

- Upgrade Android TV 9, Sony firmware, drivers or the TV's hardware.
- Make an unsupported streaming app compatible or bypass DRM, service restrictions, subscriptions or app requirements.
- Guarantee control of all Sony-specific remote buttons, HDMI inputs, picture/audio settings or protected system menus. Some functions remain controlled by Sony's firmware.
- Add RAM, improve the processor or remove the limits of older hardware. Complex graphics and animations need to be kept sensible.
- Run 4K live wallpapers reliably on my 2017 KD-65XE9005. The TV has limited RAM and processing resources, so 1080p (Full HD) or lighter live wallpapers are recommended. A 4K panel does not mean the TV can sustain a 4K animated launcher background.
- Guarantee compatibility with every BRAVIA, Google TV or Android TV device.

## Resolved in the current beta

- **Sony APPS button — fixed:** Pressing APPS now opens Sony's native right-hand all-apps panel instead of the left-hand app drawer on my test TV.

## Known issues and work in progress
- **HOME and remote navigation:** Behaviour can vary with the original launcher, firmware and remote; more testing is needed to ensure reliable focus, Back and HOME behaviour.
- **Performance:** App loading, icon animations and transitions need continued optimisation for older processors and limited memory.
- **Weather and network:** Refresh behaviour, disconnected states, interface detection and accuracy need further real-world testing.
- **Compatibility:** Currently focused on my KD-65XE9005. Other models and firmware versions need independent testing before compatibility claims can be made.

- **Settings panel auto-close:** The left-hand settings menu can close unexpectedly after a short time. Investigating so it stays open until Back or Back to home is selected.

## Development plans

- Continue refining other system shortcuts.
- Improve focus handling and stability with the original remote.
- Continue improving the appearance, responsiveness and customisation options.
- Test Wi-Fi/Ethernet behaviour and weather updates.
- Gather feedback from owners of older Sony Android TVs.

## Feedback welcome

Do you still use an older Sony BRAVIA Android TV? I'd love to hear which model and firmware you have, what you dislike about the original launcher, and what features you'd find useful. Please use this repository's Issues tab for suggestions and compatibility information. This is a development showcase, so please don't assume a public test build is available yet.

**Created by James — [thatguyjames_uk on YouTube](https://www.youtube.com/@thatguyjames_uk).**

This is an independent personal project and is not affiliated with, endorsed by or supported by Sony or Google.
