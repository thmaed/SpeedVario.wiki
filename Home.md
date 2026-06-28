# Privacy Policy — Speed Vario

*Last updated: June 2026*

## Overview

Speed Vario ("the app") is a GPS speed and altitude logging application for iPhone and Apple Watch. Your privacy is important. This policy explains what data is used, how it is processed, and how it is protected.

Speed Vario has **no account, no analytics, no advertising and no third‑party trackers**. Your recordings live on your device.

## Data used

- **Location (GPS)** — Real‑time and background location is used exclusively to compute speed, altitude and heading, and to record your session route. Track data is stored locally on your device.
- **Motion sensors** — The barometer and accelerometer are used to improve altitude and vertical‑speed accuracy. This data is processed on‑device and is not stored separately.
- **Health data (heart rate & active energy)** — When you record with a paired Apple Watch, these are read from Apple Health (HealthKit) to show them live and save them with the session. See "Health data" below.

## Health data (HealthKit)

When you record an activity with a paired Apple Watch, Speed Vario reads your **heart rate** and **active energy** from Apple HealthKit so they can be shown live and stored alongside the session on your device.

If you enable "Save to Apple Health" (Settings → on by default), Speed Vario also **writes your completed activity to Apple Health as a workout**, including the GPS route, distance, duration, elevation gain, active energy and average heart rate. You can disable this at any time in Settings, and you can revoke HealthKit access at any time in the Apple Health app or in iOS Settings. Health data is read from / written to Apple Health only; it is never sent to any server controlled by the developer, never shared for advertising, and never stored in iCloud by the app. Deleting a recorded session deletes its health data from the app's own database.

## Network use

Speed Vario works offline for its core features (live readout and recording). Country detection for your tracks is performed **entirely on‑device** (no network). A few **optional** features send the relevant coordinates to third‑party services, and only when you use them:

- **Maps, 3D terrain and satellite fly‑through video** use Apple **MapKit**, which sends location to Apple to fetch map imagery and elevation, under Apple's privacy policy.
- **Place names** — ski resort / lift names and departure/arrival aerodrome names are looked up from **OpenStreetMap** (Overpass API). Only the queried coordinates are sent; the result is cached on your device so the lookup runs once.

No other data is transmitted. There is no developer server, and no location or sensor data is uploaded to the developer.

## Data we do NOT collect

- No personal information (name, email, account).
- No analytics services, advertising SDKs or third‑party trackers.
- No data is uploaded to or stored on any server operated by the developer.
- No data is sold or shared for marketing.

## Data storage

Session recordings (track points, speed, altitude, and — when recorded with an Apple Watch — heart rate and active energy) are stored exclusively in the local SwiftData database on your device. Exported files (GPX, CSV, KMZ, IGC, history archive .zip and fly‑through videos) are written to the system temporary directory or shared via the iOS share sheet to a destination you choose; the app does not retain copies elsewhere.

## Data retention and deletion

Sessions are automatically deleted after the retention period set in the app's Settings (7 days, 30 days, 3 months, 6 months, 1 year, or Unlimited; default 30 days). You can change this at any time in Settings → History, and you can delete any session manually from the History tab. GPS history is excluded from unencrypted iTunes / Finder backups. Deleting the app removes all stored data permanently.

## Children

The app does not target children under 13 and does not knowingly collect data from children.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a revised date.

## Contact

Questions? Contact: [variospeed67@gmail.com](mailto:variospeed67@gmail.com)

---

