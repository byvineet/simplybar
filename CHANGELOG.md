# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed
- Moved required font setup to a dedicated, scrollable **Appearance & Dependencies** page with separate Google Sans and Material Symbols Rounded statuses, per-font source links, one install action, progress, and logs.
- Matugen is now obtained manually from its official GitHub Releases page; the onboarding wizard no longer attempts to install it automatically.

### Fixed
- Replaced ambiguous font status delegates with explicitly bound font rows so installed/missing states always identify the correct font.
- Prevented unresolved fonts from remaining in a misleading pending state after installer failures.

## [1.0.0] - 2026-12-07

### Added
- **First-Launch Welcome Wizard** (`widgets/bus/OnboardingWindow.qml`): 6-step setup covering bar overview, hot corners & interactions, active widgets, Open-Meteo weather city selection, appearance mode, and media accent preference.
- **Dedicated Settings Window** (`widgets/bus/SettingsWindow.qml`): 7-page settings UI (General, Appearance, Widgets, Media, Weather, Behavior, About) accessible from Control Center.
- **Centralized Persistent Settings** (`widgets/bus/ControlBus.qml`): Stores user preferences in `%LOCALAPPDATA%\YASB\user-settings.json` with config versioning and migration support.
- **Inline Weather City Editor** (`widgets/weather/Weather.qml`): Search and switch cities directly from the Weather drawer using Open-Meteo (no API key required).
- **Theme Mode Support**: Live switching between Wallpaper Accent, Dark, and Light modes across the bar, popouts, and Control Center.
- **Dynamic Media Accent Toggle**: Switch between album-art accent extraction and system/theme accent fallback.
- **Release Documentation**: Added `README.md`, `LICENSE`, `CONTRIBUTING.md`, `.gitignore`, and `config.example.yaml`.

### Changed
- Consolidated widget folders and IDs to consistent lowercase names (`battery`, `bus`, `clock`, `controlcenter`, `hotcorners`, `media`, `systray`, `wallpapers`, `weather`), merging the top-bar connectivity pill and edge Quick Settings panel into `widgets/controlcenter`.
- Cleaned up Control Center (`widgets/controlcenter/Panel.qml`) by removing the user profile, banner, unused footer/header sections, and redundant controls.
- Moved `pomodoro.ini` and `controlcenter-custom.json` persistence to `%LOCALAPPDATA%\YASB\`.
- Replaced hardcoded personal wallpaper path in `widgets/wallpapers/Wallpapers.qml` with `%USERPROFILE%\Pictures\Wallpapers` (configurable in Settings).

### Fixed
- Fixed `ReferenceError: headerSection is not defined` in `ControlCenter.qml`.
- Fixed `QML Connections: Detected function "onTakesFocusChanged"` warning in `layouts/Popout.qml`.
