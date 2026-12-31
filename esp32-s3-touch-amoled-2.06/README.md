# Waveshare ESP32-S3 Touch AMOLED 2.06

2.06 inch AMOLED touch panel · 32MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-amoled-2.06)

Check the panel controller before setup. For an SH8601 panel, use the [SH8601 guide](../esp32-s3-touch-amoled-2.06-sh8601/) instead.

## Voice Notes

[View Voice Notes on GitHub](https://github.com/geastack/examples/tree/main/apps/voice-notes)

Insert a writable FAT-formatted microSD card before powering up. Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create voice-notes --example voice-notes --no-install --yes
cd voice-notes
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch AMOLED 2.06**. Accept `amoled` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-amoled-2.06` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show amoled
gea flash --board amoled --app voice-notes
```

With **Record** selected, briefly press **PWR** to start a recording. Speak for a few seconds, then press **PWR** again to stop. Confirm the selected tag with **PWR** to save. The default mapping uses **PWR** for Enter and **BOOT** for Back. This example uses keys, so tapping the labels has no effect.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) (Examples) — Browse the forecast. For live data, set `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` in the app’s `.env` before building.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) (Demos) — Drag a finger through swirls of colored fluid.
- [Sonora](https://github.com/geastack/demos/tree/main/apps/sonora) (Demos) — Browse a music library in a smart speaker interface.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
