# Waveshare ESP32-P4 Touch LCD 7

7 inch RGB touch LCD · 32MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-p4/waveshare/touch-lcd-7)

Confirm the processor marking before setup. The [S3 model](../esp32-s3-touch-lcd-7/) has a separate firmware target.

## Lantern

[View Lantern on GitHub](https://github.com/geastack/demos/tree/main/apps/lantern)

Use Node.js 22.18+ on the 22.x line or Node.js 24+, Git, Python 3, CMake, Ninja and a USB data cable. Run the commands from the Demos repository root so the app can find its shared assets. If you already have the repository, start with `npm ci` there.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea setup
```

Choose **Known supported board** and **Waveshare ESP32-P4 Touch LCD 7**. Accept `waveshare-p4-7` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-p4-waveshare-touch-lcd-7` before flashing. Flashing replaces the installed firmware.

```sh
npx gea boards show waveshare-p4-7
npx gea flash --board waveshare-p4-7 --app lantern
```

Guide the paper boat down the river and collect lanterns. Each catch adds a light to the chain in the sky.

## More projects

- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) (Examples) — Browse the forecast. For live data, set `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` in the app’s `.env` before building.
- [SVG Charts](https://github.com/geastack/examples/tree/main/apps/svg-charts) (Examples) — Inspect how vector charts look at this resolution.
- [Ember](https://github.com/geastack/demos/tree/main/apps/ember) (Demos) — Step through a smart oven’s recipes and cooking timers.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
