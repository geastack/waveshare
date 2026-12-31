# Waveshare ESP32-S3 Touch LCD 3.5B / 3.5B-C

320 × 480 IPS LCD (AXS15231B QSPI) · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-lcd-3.5b)

The 3.5B and 3.5B-C share this profile. Choose the S3 entry for the AXS15231B panel.

## Tic-Tac-Toe

[View Tic-Tac-Toe on GitHub](https://github.com/geastack/examples/tree/main/apps/tic-tac-toe)

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create tic-tac-toe --example tic-tac-toe --no-install --yes
cd tic-tac-toe
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch LCD 3.5B / 3.5B-C**. Accept `lcd-35b` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-lcd-3.5b` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show lcd-35b
gea flash --board lcd-35b --app tic-tac-toe
```

Tap an empty square to place a mark. Alternate turns and complete a row, column or diagonal.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Weather](https://github.com/geastack/examples/tree/main/apps/weather) (Examples) — Browse the forecast. For live data, set `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` in the app’s `.env` before building.
- [Neon](https://github.com/geastack/demos/tree/main/apps/neon) (Demos) — Try a 3D runner with a glowing track.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
