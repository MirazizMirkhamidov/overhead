# Overhead

See which satellites are above you right now, and when the next one passes.

![Overhead screenshot](overhead_screenshot.png)

**Live demo:** https://mirazizmirkhamidov.github.io/overhead/

## What it does

- Draws real satellites on a 3D globe. Pick a group: space stations, the 100 brightest, GPS, Galileo, weather, science, amateur radio, Iridium, or a sample of Starlink.
- Click a satellite to see its direction in your sky, height, speed and the spot on Earth below it.
- Lists the next passes over your location.
- Shows the orbit path, plus day and night on the Earth.
- Pauses, speeds up time, or scrubs the timeline.
- Starts at Vancouver. The Location button changes it.

## The terms, in plain English

**TLE.** A short block of numbers that describes a satellite's orbit on one date. It goes stale as the satellite drifts, so the panel shows each one's age.

**SGP4.** The standard maths that turns a TLE into a position. It runs in your browser through satellite.js, and it's accurate for a few days.

**Azimuth and elevation.** Where to look: the compass direction, and the angle above the horizon.

## Where the data comes from

| Source | Used for |
|---|---|
| [CelesTrak](https://celestrak.org) | Satellite orbits (TLEs) |
| [NASA GIBS](https://earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs) | Earth pictures |
| [Open-Meteo](https://open-meteo.com/en/docs/geocoding-api) | City search |

The status line shows whether orbits are live, cached or saved. If none can be loaded, Overhead shows no satellites. It never fills in made-up ones.

## Built with

[CesiumJS](https://cesium.com/platform/cesiumjs/) for the globe and [satellite.js](https://github.com/shashwatak/satellite-js) for the orbit maths.

## Run it

Open the live demo, or download `index.html` and double-click it. You need an internet connection. Nothing to install.

## Limits

- Positions are approximate and get worse as a TLE ages.
- Each group shows at most 180 satellites, so Starlink is a sample.
- The location doesn't use GPS and resets to Vancouver on reload.
- The aircraft layer doesn't load, because the OpenSky service blocks requests from web pages.

## What I learned

- **Orbit data goes stale.** A satellite's position comes from a TLE, which is only accurate near the date it was made. That's why the panel shows each TLE's age, and why the app refreshes them.
- **Browsers block some data on purpose.** The aircraft service doesn't allow web pages to read its data (this is called CORS), so that layer can't work without my own server. CelesTrak does allow it, so the satellites load directly.
- **Empty is better than fake.** An early version had a built-in list of backup satellites with made-up orbit numbers. They looked real but sat in the wrong places, so I removed them. Now it shows nothing and says why.
- **A page opened from a file behaves differently from one on the web.** Chrome-based browsers block the globe's background helper when the page is opened by double-click, and Safari allows it. I fixed it by building the helper code into the page.
- **Rate limits shape the design.** CelesTrak allows one download per group every couple of hours. So the app keeps the last download in the browser for 6 hours instead of asking again on every visit.
