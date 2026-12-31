<div align="center">
  <img src="assets/icon.png" width="96" alt="Petak icon" />
  <h1>Petak</h1>
  <p><b>Find a parking lot, choose the exact bay, and slide to park.</b></p>
  <p>
    <img src="https://img.shields.io/badge/Expo-58-000020?logo=expo&logoColor=fff" alt="Expo 58" />
    <img src="https://img.shields.io/badge/React_Native-0.88-61DAFB?logo=react&logoColor=000" alt="React Native 0.88" />
    <img src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=fff" alt="TypeScript 6" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=fff" alt="Vite 8" />
  </p>
</div>

### Ringkasan

Petak adalah aplikasi parkir: cari lokasi di peta, pilih petak di denah, tentukan waktu selesai, lalu
geser untuk parkir. Hitung mundur dan biaya berjalan terlihat selama kendaraan terparkir. Ini masih
versi demo dengan data contoh dan pembayaran simulasi.

<p align="center"><img src="assets/promo.gif" width="800" alt="Finding a lot, choosing a bay and sliding to park in Petak" /></p>

## Preview

| | | |
|---|---|---|
| <img src="assets/previews/preview-1.png" alt="Choosing a bay on the plan" /> | <img src="assets/previews/preview-2.png" alt="Map search and lot details" /> | <img src="assets/previews/preview-3.png" alt="Active session and receipt" /> |
| <img src="assets/previews/preview-4.png" alt="Search on desktop" /> | <img src="assets/previews/preview-5.png" alt="Active session on desktop" /> | <img src="assets/previews/preview-6.png" alt="Landing page" /> |

## About

One Expo codebase targets phones and the browser, with layouts that change for desktop instead of
showing a phone in a frame. A separate React landing page lets visitors drag a car into a bay and see
how the fare climbs hour by hour.

This is a demo. Locations, fares, ratings and free-bay counts are sample data, no parking operator is
connected, and no money is charged. The full flow has been tested in the browser. The Android and iOS
bundles build, but have not been tested on real devices yet.

## Features

- **Search on a map:** find a place or city, filter by vehicle, and swipe cards that move with the map.
- **Bay plan:** a top view of the floor with taken and free bays for cars, motorbikes, and buses or trucks.
- **Slide to park:** a real slider, with a keyboard alternative.
- **Live session:** countdown and running cost, with options to extend or end. It survives a reload.
- **Clear fares:** five free minutes, then hourly rounding with a cap every 24 hours.
- **Reminder** 15 minutes before the end time.
- **History and favourites,** kept on the device.
- **Indonesian and English.**

## Tech stack

Expo · React Native · Expo Router · Reanimated · Gesture Handler · MapLibre · React · Vite ·
TypeScript · Vitest

## Screenshots

| Find | Details | Choose a bay | Active session | Receipt |
|---|---|---|---|---|
| <img src="assets/screenshots/find.png" width="150" alt="Find" /> | <img src="assets/screenshots/detail.png" width="150" alt="Details" /> | <img src="assets/screenshots/plan.png" width="150" alt="Choose a bay" /> | <img src="assets/screenshots/active.png" width="150" alt="Active session" /> | <img src="assets/screenshots/receipt.png" width="150" alt="Receipt" /> |

<sub>Screenshots use sample data. Map by OpenFreeMap and OpenMapTiles, data from OpenStreetMap contributors.</sub>

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
client reviews.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Contact

Alvin Ahmad · GitHub [@qalvinahmad](https://github.com/qalvinahmad)

## License

© 2026 Alvin Ahmad. All rights reserved. Shared for portfolio viewing only.

[Watch the demo video](assets/demo.mp4)
