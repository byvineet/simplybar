# SimplyBar

SimplyBar is a customizable floating desktop bar for Windows, built for **YASB Reborn**. It brings useful widgets and everyday desktop controls into one compact interface. The bar stays along the edge of the screen, while its popouts and Control Center provide more detail when needed.

<<<<<<< HEAD
![SimplyBar Desktop Overview](docs/screenshots/bar-overview.png)
=======
**Version 2.0.0**
>>>>>>> 27ba8c0 (Release SimplyBar v2.0.0)

![SimplyBar desktop overview](docs/screenshots/bar-overview.png)

## What SimplyBar does

### A bar you can arrange

Keep the widgets you use and hide the ones you do not. Place supported widgets in the left, center, or right section of the bar from Settings. The clock, weather, media player, battery, connectivity controls, system tray, and wallpaper gallery each have their own options.

### Quick settings in one place

<<<<<<< HEAD
### Top Bar & Hover Popouts
![Top Bar and Popouts](docs/screenshots/top-bar-popout.png)
=======
The Control Center brings together Wi-Fi, Bluetooth, volume, brightness, device controls, and useful Windows toggles. It also includes notifications and Focus & Time tools for Pomodoro sessions, countdowns, and a stopwatch.

### Calendar and world clocks

The clock popout includes a monthly calendar, world clocks, public holidays, and personal events. Add or remove your own events, choose the calendar's first day of the week, and show week numbers. Upcoming events and holidays open in separate lists that remain comfortable to use even when they contain many entries.

### Music and media

Control the currently playing media, view its artwork, and use the compact audio visualizer on the bar. The expanded player includes a detailed visualizer and lyrics when they are available. Artwork-based accent colors can be enabled or disabled.

### Weather and wallpapers

Weather provides current conditions, an hourly overview, and a five-day forecast. Choose a city in the Weather widget. Previously saved forecast information can remain visible when the connection is unavailable.

The wallpaper gallery lets you browse and select wallpapers in grid or carousel views. Wallpaper Accent can adapt the interface colors to the current wallpaper; Dark and Light themes are also available.

### Battery and Hot Corners

The battery widget shows charge status and can display configurable low and critical battery warnings. Hot Corners let you assign brightness, volume, or no action to each top corner, and adjust their size and scroll steps.

## Screenshots

### Bar and popouts
![Bar and popouts](docs/screenshots/top-bar-popout.png)
>>>>>>> 27ba8c0 (Release SimplyBar v2.0.0)

### Control Center
![Control Center](docs/screenshots/control-center.png)

<<<<<<< HEAD
### Media Player & Synced Lyrics
Now-playing island with circular artwork, playback controls, audio visualizer, synced lyrics, and toggleable dynamic artwork accent.
![Media Player](docs/screenshots/media-player.png)

### Weather & Inline City Search
Current weather pill, hover summary, hourly temperature curve, 5-day forecast, and built-in city search (no API key required).
![Weather Drawer](docs/screenshots/weather-drawer.png)

### Wallpapers Gallery (`Alt+E`)
Interactive wallpaper selector with carousel and grid modes plus automatic palette caching.
![Wallpapers Gallery](docs/screenshots/wallpapers-gallery.png)

### Onboarding & Settings
First-launch setup wizard and 7-page Settings interface.
![Settings UI](docs/screenshots/settings-ui.png)

---
=======
### Media player
![Media player](docs/screenshots/media-player.png)

### Weather
![Weather](docs/screenshots/weather-drawer.png)

### Wallpapers
![Wallpaper gallery](docs/screenshots/wallpapers-gallery.png)

### Setup and settings
![Setup wizard](docs/screenshots/onboarding.png)
![Settings](docs/screenshots/settings-ui.png)
>>>>>>> 27ba8c0 (Release SimplyBar v2.0.0)

## Requirements

- Windows 10 or Windows 11.
- YASB Reborn v3.0.0 or newer.
- Google Sans and Material Symbols Rounded fonts for the intended appearance. Install them during setup or later with `fonts\manage-fonts.bat`.
- Matugen is optional and is only needed for Wallpaper Accent. Dark and Light themes work without it.

SimplyBar's included features do not require you to enter API keys. Some online features need an internet connection. Previously saved calendar and weather information may remain available when offline.

## Installation

<<<<<<< HEAD
**Recommended: Install through YASB Addons**

1. Open **YASB Addons → Config**.
2. Find **SimplyBar** in the official addons list.
3. Install it and follow the setup instructions.

**Manual Installation**

You can also install SimplyBar directly from this repository:

1. Install [YASB Reborn](https://github.com/amnweb/yasb) (v3.0.0 or newer).
2. Back up your existing configuration at `%USERPROFILE%\.config\yasb` if present.
3. Clone or download this repository into `%USERPROFILE%\.config\yasb`.
4. Start or restart YASB:

   ```powershell
   yasbc stop
   yasbc start
   ```

5. On first launch, the **Welcome Wizard** opens automatically. Use the **Appearance & Dependencies** page to install `Google Sans` and `Material Symbols Rounded`.

Matugen is optional and only required for Wallpaper Accent mode. Download it manually from [Matugen Releases](https://github.com/InioX/matugen/releases).

You can also install fonts anytime using `fonts\manage-fonts.bat`.
=======
### Through YASB Addons
>>>>>>> 27ba8c0 (Release SimplyBar v2.0.0)

1. Open **YASB Addons → Config**.
2. Find **SimplyBar** and install it.
3. Follow the first-launch setup wizard.

### Manual installation

1. Install [YASB Reborn](https://github.com/amnweb/yasb) v3.0.0 or newer.
2. Back up your existing YASB configuration, if you have one.
3. Download this repository and place its contents in your YASB configuration folder.
4. Restart YASB.
5. Follow the setup wizard and install the recommended fonts.

## Personalize SimplyBar

Open the **Control Center** and select **Settings**. Use **Appearance** to choose Wallpaper Accent, Dark, or Light and adjust the bar's look. Open **Widgets** to show or hide supported widgets, change their positions, and adjust their individual options.

The Clock settings include world clocks and calendar preferences. Personal events are saved on your device. Battery warning levels and messages, Hot Corner actions, and other widget options can also be adjusted from Settings.

For Wallpaper Accent, place a compatible Windows Matugen executable named `matugen.exe` in the `matugen` folder. Matugen is optional and is not included in the SimplyBar download.

## Troubleshooting

- **Icons look incorrect:** Install the recommended fonts, then restart YASB.
- **Wallpaper Accent is unavailable:** Check that Matugen is installed in the `matugen` folder. Dark and Light themes do not need it.
- **Weather has no location:** Open the Weather widget and choose **Change City**.
- **A widget does not respond:** Restart YASB and check its log for an error message.

## Privacy

Widget preferences and personal events are stored on your device. Online features use only the information needed for the feature you choose, such as your selected city or current track details when requesting lyrics. Before sharing screenshots of your desktop, check that they do not reveal network names, connected device names, notifications, or other personal details.

## Release notes

- [SimplyBar](CHANGELOG.md)

## License

SimplyBar is licensed under the [MIT License](LICENSE). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for required third-party notices.
