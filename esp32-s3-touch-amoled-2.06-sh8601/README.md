# Waveshare ESP32-S3 Touch AMOLED 2.06 (SH8601)

2.06 inch SH8601 QSPI AMOLED (410 × 502) · 32MB flash · [Target definition](https://github.com/geastack/targets/blob/main/targets/esp32-s3/waveshare/touch-amoled-2.06-sh8601.json)

Use this profile for the SH8601 panel. The [standard 2.06 profile](../esp32-s3-touch-amoled-2.06/) uses a different initialization sequence.

## Ripple

[View Ripple on GitHub](https://github.com/geastack/demos/tree/main/apps/ripple)

Use Node.js 22.18+ on the 22.x line or Node.js 24+, Git, Python 3, CMake, Ninja and a USB data cable. Run the commands from the Demos repository root so the app can find its shared assets. If you already have the repository, start with `npm ci` there.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch AMOLED 2.06 (SH8601)**. Accept `amoled-sh8601` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-amoled-2.06-sh8601` before flashing. Flashing replaces the installed firmware.

```sh
npx gea boards show amoled-sh8601
npx gea flash --board amoled-sh8601 --app ripple
```

Drag a finger across the screen to stir colored trails. Lift your finger for five seconds and watch the automatic animation resume.

## More projects

- [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock) (Examples) — Watch the seconds hand sweep around a dial with a digital readout.
- [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) (Examples) — Use the on-screen arrows to jump between platforms and collect coins.
- [Lantern](https://github.com/geastack/demos/tree/main/apps/lantern) (Demos) — Follow a paper boat down a 3D river.
- [Nimbus](https://github.com/geastack/demos/tree/main/apps/nimbus) (Demos) — Explore a weather station above an illustrated town.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
