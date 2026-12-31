# Waveshare ESP32-S3 Touch LCD 4B

4 inch ST7701 RGB LCD (480 × 480) · 16MB flash · [Target definition](https://github.com/geastack/targets/blob/main/targets/esp32-s3/waveshare/touch-lcd-4b.json)

The 4B has a square 480 × 480 panel. Use the 4B entry for the ST7701 and GT911 combination.

## Temperature Dial

[View Temperature Dial on GitHub](https://github.com/geastack/examples/tree/main/apps/temperature-dial)

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create temperature-dial --example temperature-dial --no-install --yes
cd temperature-dial
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch LCD 4B**. Accept `waveshare-s3-4b` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-waveshare-touch-lcd-4b` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show waveshare-s3-4b
gea flash --board waveshare-s3-4b --app temperature-dial
```

Drag the scale left and right, then try **+** and **−**. Tap the preset to return to 22 degrees. This is a thermostat interface and does not control a heater.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Tic-Tac-Toe](https://github.com/geastack/examples/tree/main/apps/tic-tac-toe) (Examples) — Take turns placing marks on a three-by-three board.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) (Demos) — Drag a finger through swirls of colored fluid.
- [Reel](https://github.com/geastack/demos/tree/main/apps/reel) (Demos) — Watch a sequence of real-time graphics effects.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
