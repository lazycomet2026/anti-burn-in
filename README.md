[English](README.md) | [简体中文](README_zh.md)

# Anti-Burn-In

OLED / AMOLED screen burn-in prevention tool. Overlays a shifting grid mask to cycle each pixel between light and dark, slowing screen aging.

## Features

- Full-screen checkerboard overlay, auto-alternating (default 60s)
- Adjustable cell size (2~20px) and interval (5~125s)
- Auto-start on specified apps, auto-close on exit
- Control Center quick toggle
- No touch blocking, no network, no data collection

## Changelog

### v5.3.4
- Changed "Donate" to "Star": tap to jump directly to the GitHub repo and star the project

### v6.0.0 (Beta)
- Built-in download: update directly in-app, no need to jump out
- Smoother guided flow for enabling accessibility service
- Added opacity adjustment for Standard and Accessibility modes
- ⚠️ Beta release

### v5.3.3
- Fixed accessibility permission not being detected correctly — service status judged accurately

### v5.3.2
- Added nav-bar style switching: multiple navigation styles to choose from

### v5.3.1
- UI polish: floating navigation bar for a lighter look
- Smoother animations, more responsive switching

### v5.3.0
- Added a donation/thanks feature to support the developer and keep the project maintained

### v5.2.0
- New hide-from-background option (in settings): hide the app from the multitasking/recents view
- Prevents being killed when "clear all" is tapped in the multitasking view

### v5.1.0
- New settings page: switch color schemes/themes to match your preference

### v5.0.2
- Auto-check for updates on launch: the app checks for the latest version automatically when opened

### v5.0.1
- Fixed auto-start failing to enable or auto-closing after a few seconds — now stays on stably once auto-started

### v5.0.0
- Added "Check for updates": view the latest version, description and download link in-app, with one-tap download
- Detect new releases within the app without leaving it

### v4.2.5
- Further UI polish for a more consistent look
- Fixed status-bar region overlay hiding the system status bar — status bar content now shows through

### v4.2.4
- Fixed auto-start not resuming when returning from background — overlay now restores automatically
- Added one-tap switching between protection modes

### v4.2.3
- UI polish: more harmonious visuals, refined layout and colors

### v4.2.2
- Fixed: regions enabled directly in region mode are now draggable

### v4.2.0
- Region protection presets: customize & save frequently-used layouts, one-tap switch

### v4.1.0
- Cleaner UI: all tips moved into the top-left ⓘ help entry; tap ⓘ for full guide, permissions & FAQ

### v4.0.0
- Accessibility service protection, full coverage, more stable in background
- Region-based protection, select specific screen areas for targeted defense

### v3.1.1
- Restored classic checkerboard as default pattern

### v3.0.1
- Persistent notification for keep-alive + Close/Pause quick actions

### v3.0.0
- Fixed pattern not alternating bug, improved UI

### v2.0.0
- Added diamond and triangle pattern modes

### v1.0
- Base checkerboard functionality

## Use Cases

Long-duration video streaming, reading, gaming, navigation, and always-on clock apps.

## Notes

This app is for burn-in *prevention* only. It cannot repair existing ghosting. Not needed for LCD screens.