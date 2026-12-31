# Waveshare ESP32-S3 Touch LCD 7

7 inch RGB LCD (800 × 480) · 16MB flash · [Target definition](https://github.com/geastack/targets/blob/main/targets/esp32-s3/waveshare/touch-lcd-7.json)

Check for ESP32-S3 on the module. The [P4 model](../esp32-p4-touch-lcd-7/) has the same screen diagonal and a different firmware target.

## Ember

[View Ember on GitHub](https://github.com/geastack/demos/tree/main/apps/ember)

Use Node.js 22.18+ on the 22.x line or Node.js 24+, Git, Python 3, CMake, Ninja and a USB data cable. Run the commands from the Demos repository root so the app can find its shared assets. If you already have the repository, start with `npm ci` there.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch LCD 7**. Accept `waveshare-s3-7` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-waveshare-touch-lcd-7` before flashing. Flashing replaces the installed firmware.

```sh
npx gea boards show waveshare-s3-7
npx gea flash --board waveshare-s3-7 --app ember
```

Choose a recipe and follow the cooking steps. Try a timer to see the progress display. The demo simulates an oven.

## More projects

- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) (Examples) — Browse the forecast. For live data, set `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` in the app’s `.env` before building.
- [SVG Charts](https://github.com/geastack/examples/tree/main/apps/svg-charts) (Examples) — Inspect how vector charts look at this resolution.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Wander](https://github.com/geastack/demos/tree/main/apps/wander) (Demos) — Explore illustrated travel destinations and detail screens.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
