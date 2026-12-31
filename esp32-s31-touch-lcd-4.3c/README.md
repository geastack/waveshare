# Waveshare ESP32-S31 Touch LCD 4.3C

4.3 inch RGB LCD (800 × 480) · 16MB flash · [Target definition](https://github.com/geastack/targets/blob/main/targets/esp32-s31/waveshare/touch-lcd-4.3c.json)

Check for the **S31** marking. Accept the S31 toolchain offered by setup for this 800 × 480 board.

## Nimbus

[View Nimbus on GitHub](https://github.com/geastack/demos/tree/main/apps/nimbus)

Use Node.js 22.18+ on the 22.x line or Node.js 24+, Git, Python 3, CMake, Ninja and a USB data cable. Run the commands from the Demos repository root so the app can find its shared assets. If you already have the repository, start with `npm ci` there.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S31 Touch LCD 4.3C**. Accept `waveshare-s31-4.3c` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s31-waveshare-touch-lcd-4.3c` before flashing. Flashing replaces the installed firmware.

```sh
npx gea boards show waveshare-s31-4.3c
npx gea flash --board waveshare-s31-4.3c --app nimbus
```

Drag across the hourly forecast and open the seven-day outlook. Look for changes in the illustrated sky.

## More projects

- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) (Examples) — Browse the forecast. For live data, set `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` in the app’s `.env` before building.
- [Tic-Tac-Toe](https://github.com/geastack/examples/tree/main/apps/tic-tac-toe) (Examples) — Take turns placing marks on a three-by-three board.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Terra](https://github.com/geastack/demos/tree/main/apps/terra) (Demos) — Fly over a landscape rendered from a height map.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
