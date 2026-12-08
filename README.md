# USB-GPS-Web-Dashboard

# GPS Dashboard

A single-page web app that reads a **USB GPS module** (through a USB-to-serial adapter) and shows your live position, satellites and track on a map. It runs entirely in the browser on a **PC or an Android phone**. No server, no account, nothing to install.

**Live demo:** `https://<your-username>.github.io/<repo>/`

<!-- Add a screenshot: ![GPS Dashboard](docs/screenshot.png) -->

## Features

- **Live position:** latitude and longitude (decimal and degrees/minutes), altitude, speed, heading, UTC time and date, local time
- **GPS quality:** fix type (GPS / DGPS / RTK), HDOP, PDOP, VDOP, satellites used and in view
- **Satellite sky plot** colour-coded by constellation (GPS, GLONASS, Galileo, BeiDou) with signal-strength bars
- **Map** with Street, Satellite and Hybrid views, and a follow-position option
- **Trail and distance:** a blue line on the map and a distance-travelled counter, with jitter filtering so the distance does not creep up while standing still
- **Export** the trail as **GPX** or **CSV**
- **Raw NMEA viewer**, with checksum validation and error counters
- **Auto-reconnect** to the last adapter and remembered baud rate
- **Browser GPS mode** for devices without a GPS module (uses the device's own location)
- **Responsive layout:** desktop, phone portrait, and a one-screen phone landscape view
- **Installable** as an app (PWA)

## How it works

The page connects to your adapter with the browser's **Web Serial** API (PC) or **WebUSB** (Android), reads the NMEA 0183 text sentences from the GPS module, and parses them in JavaScript.

| Sentence | Used for |
|---|---|
| `GGA` | position, altitude, fix quality, satellites used, HDOP |
| `RMC` | position, speed, heading, date and time |
| `GLL` | position |
| `GSA` | PDOP, HDOP, VDOP |
| `GSV` | satellites in view (sky plot and signal bars) |

## Quick start

### Use it online
Open the GitHub Pages link above in **Chrome or Edge** (PC) or **Chrome** (Android).

### Run it locally
```bash
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
python -m http.server 8000
```
Then open `http://localhost:8000` in Chrome or Edge.

> Opening `index.html` directly from disk also works on a PC for the serial connection. Installing as an app, and USB on Android, need `https` or `localhost`.

### Connect your GPS module
1. Wire the GPS module to the USB-to-serial adapter: **GPS TX to adapter RX**, **GPS RX to adapter TX**, and join the grounds.
2. Set the adapter to **3.3 V** logic (most GPS modules are 3.3 V).
3. Plug the adapter into the computer (or into the phone with an **OTG cable**).
4. Choose the baud rate (9600 is the usual default) and press **Connect USB**.
5. Choose your adapter in the browser popup and allow access.

No module? Press **Start browser GPS** to use the device's own location.

## Supported hardware

**GPS modules:** anything that outputs standard **NMEA 0183** over UART, for example u-blox NEO-6M / 7M / M8N / M9N, Quectel L76 / L80 / L86, ATGM336H, BN-220 / BN-880, and Adafruit Ultimate GPS. Binary-only output (UBX-only, SiRF binary) will not work. Enable NMEA on the module.

**USB-to-serial adapters:**

| Chip | PC (Web Serial) | Android (WebUSB) |
|---|---|---|
| CH340 / CH341 | Yes | Yes (tested) |
| CP210x | Yes | Implemented, untested |
| FTDI (FT232) | Yes | Implemented, untested |
| CDC-ACM (e.g. u-blox USB) | Yes | Implemented, untested |
| PL2303 | Yes | Not supported |

The author has tested a CH340 adapter with a GPS module on PC and Android. Reports for other hardware are welcome.

## Browser support

| Platform | Browser | USB GPS | Browser GPS |
|---|---|---|---|
| Windows / macOS / Linux / ChromeOS | Chrome, Edge, Opera | Yes | Yes |
| Android | Chrome | Yes (via WebUSB) | Yes |
| Any | Firefox, Safari | No | Yes |
| iPhone / iPad | Any | No | Yes |

## Troubleshooting

| Problem | What to try |
|---|---|
| Garbage characters in the raw output | Wrong baud rate. Try 9600, 38400 or 115200. |
| "No compatible devices found" | Check the adapter is plugged in, then try another cable. On Android use a data-capable OTG cable and make sure OTG is enabled in phone settings. |
| "Could not open port" | Another program (serial monitor, u-center) is using the port. Close it. |
| "No fix" or no satellites | Take the module outdoors with a clear sky view. A first fix can take a few minutes. |
| USB does not work on Android | Open the hosted `https` link in Chrome itself, not inside another app's built-in browser. |
| Satellites all show as GPS only | The module is outputting only GPS data. Enable other constellations in the module's configuration. |
| Map is blank | The map needs an internet connection for tiles. Everything else works offline. |

## Project structure

```
index.html              the whole app (HTML, CSS and JavaScript)
manifest.webmanifest    PWA manifest
sw.js                   service worker (offline app shell)
icon-192.png            app icon
icon-512.png            app icon
```

## Deploy your own copy

**GitHub Pages**
1. Push these files to the root of a repository.
2. Go to **Settings, Pages**, choose your branch and the `/ (root)` folder, then save.
3. Your site appears at `https://<your-username>.github.io/<repo>/`.

**Netlify:** drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop).

## Privacy

Everything runs locally in your browser. GPS data is never sent anywhere. The only network requests are for the map library and map tiles. The app stores your last baud rate and an auto-reconnect flag in `localStorage`.

## Credits and licences

- [Leaflet](https://leafletjs.com/) for the map
- Street tiles: [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Please follow the [tile usage policy](https://operations.osmfoundation.org/policies/tiles/) and do not use the public tiles for heavy traffic.
- Satellite imagery: Esri, Maxar, Earthstar Geographics. Check Esri's terms before any commercial use.

## Contributing

Issues and pull requests are welcome. Useful contributions include testing other GPS modules and adapters, other NMEA talkers, and translations.

## License

MIT, see [LICENSE](LICENSE). Replace this with your preferred licence and add a `LICENSE` file to the repository.