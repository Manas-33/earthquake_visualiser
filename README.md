# Earthquake Visualiser

A Flutter application that visualises earthquake data on a [Liquid Galaxy](https://www.liquidgalaxy.eu/) rig. The app connects to a Liquid Galaxy system over SSH, fetches seismic data from the USGS Earthquake Hazards Program API, and sends animated KML visualisations to the rig in real time.

---

## Features

- **Real-time earthquake visualisation** — displays current global seismic activity on the Liquid Galaxy rig.
- **Custom date-range query** — pick any start/end date and minimum magnitude to pull historical earthquake data from the USGS API and visualise it instantly.
- **Historical events** — dedicated screens for two landmark California earthquakes:
  - 1868 Hayward Earthquake
  - 1906 San Francisco Earthquake
- **LG management functions** — relaunch, reboot, shut down the rig, clear active KML layers, send a search command, or push a KML file directly from the app.
- **Connection settings** — configure the Liquid Galaxy master IP address, SSH credentials, port, and number of rigs; the connection status is shown with a live indicator.
- **Animated splash screen** and landscape-only layout optimised for tablet / connected-display use.

---

## Screenshots

> Add screenshots of the main screens here.

---

## Architecture

```
lib/
├── api/
│   └── usgsController.dart      # USGS Earthquake API client (GeoJSON & KML)
├── connections/
│   └── lg.dart                  # Liquid Galaxy SSH connection & commands
├── models/
│   ├── flyto.dart               # KML LookAt / FlyTo model
│   └── kml_helper.dart          # Parses KML to extract camera view
├── screens/
│   ├── home_page.dart           # Main menu (4 visualisation options + drawer)
│   ├── button_screen.dart       # LG management functions
│   ├── settings.dart            # LG connection configuration
│   ├── about_screen.dart        # Bay Area faults info
│   ├── earthquake_1868.dart     # 1868 Hayward earthquake screen
│   ├── earthquake_1906.dart     # 1906 San Francisco earthquake screen
│   ├── information1868.dart     # Detailed info & carousel for 1868 event
│   └── information1906.dart     # Detailed info & carousel for 1906 event
├── widget/
│   ├── custom_range_selector.dart  # Date-range & magnitude picker
│   ├── connection_flag.dart        # Connection status indicator widget
│   └── kmlStrings.dart             # Pre-built KML strings for Bay Area data
└── main.dart                    # App entry point & splash screen
```

---

## Prerequisites

| Requirement | Version |
|---|---|
| Flutter | ≥ 3.2.3 |
| Dart SDK | ≥ 3.2.3 < 4.0.0 |
| Liquid Galaxy OS | any supported version |

The app is designed to run on **Android** (primary target), and the codebase also supports iOS, Web, Linux, macOS, and Windows via Flutter's multi-platform support.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Manas-33/earthquake_visualiser.git
cd earthquake_visualiser
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Run the app

```bash
flutter run
```

For a specific platform:

```bash
flutter run -d android   # Android device / emulator
flutter run -d chrome    # Web browser
```

---

## Connecting to a Liquid Galaxy Rig

1. Ensure your device and the Liquid Galaxy master node are on the **same network**.
2. Open the app and tap the **hamburger menu → Connect To Rig**.
3. Fill in the connection details and tap **CONNECT TO LG**:

| Field | Default | Description |
|---|---|---|
| IP Address | `192.168.56.10` | Master node IP |
| Username | `lg` | SSH username |
| Password | `lg` | SSH password |
| SSH Port | `22` | SSH port |
| No. of LG Rigs | `3` | Number of screens in the rig |

4. A green indicator confirms a successful connection.

---

## Usage

### Home Screen

The main screen presents four visualisation modes:

| Tile | Description |
|---|---|
| **Realtime Quakes** | Sends a pre-built KML of current global seismic activity to the rig immediately. |
| **Custom Range** | Opens a date-range calendar and magnitude input; fetches matching earthquakes from USGS and streams an animated KML to the rig. |
| **1868 Hayward Earthquake** | Opens a dedicated info screen with historical context and a "Visualise it!" option that sends the event KML to the rig. |
| **1906 San Francisco Earthquake** | Same as above for the 1906 event. |

The slide-out drawer (top-right menu icon) provides navigation to **Connect To Rig**, **LG Functions**, and **About**.

### LG Functions Screen

| Button | Action |
|---|---|
| Relaunch Rig | Restarts the LG display service |
| Shut Down Rig | Powers off all rig nodes |
| Clean KML | Clears all active KML layers from the rig |
| Reboot Rig | Reboots all rig nodes |
| Search Command | Flies the rig to a search location |
| Send KML | Pushes a KML file to the rig |

---

## Key Dependencies

| Package | Purpose |
|---|---|
| [`dartssh2`](https://pub.dev/packages/dartssh2) | SSH connection to Liquid Galaxy |
| [`http`](https://pub.dev/packages/http) | USGS API requests |
| [`xml`](https://pub.dev/packages/xml) | KML parsing |
| [`shared_preferences`](https://pub.dev/packages/shared_preferences) | Persist LG connection settings |
| [`path_provider`](https://pub.dev/packages/path_provider) | Local file storage for KML files |
| [`google_fonts`](https://pub.dev/packages/google_fonts) | Typography |
| [`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil) | Responsive layout |
| [`calendar_date_picker2`](https://pub.dev/packages/calendar_date_picker2) | Date range selection UI |
| [`animated_splash_screen`](https://pub.dev/packages/animated_splash_screen) | Splash screen |
| [`carousel_slider`](https://pub.dev/packages/carousel_slider) | Image carousels on info screens |
| [`wave`](https://pub.dev/packages/wave) | Animated wave background |
| [`flutter_advanced_drawer`](https://pub.dev/packages/flutter_advanced_drawer) | Side drawer navigation |

---

## Data Source

Earthquake data is retrieved from the [USGS Earthquake Hazards Program FDSN Web Services API](https://earthquake.usgs.gov/fdsnws/event/1/):

- **GeoJSON** endpoint — used for structured data queries.
- **KML (animated)** endpoint — used to generate the visualisation sent to the Liquid Galaxy rig, colour-coded by age.

---

## License

This project is open source. See [LICENSE](LICENSE) for details.
