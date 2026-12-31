# Waveshare ESP32-P4-WIFI6 Touch LCD 3.5

3.5 inch 320 × 480 ST7796 SPI LCD · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-p4/waveshare/touch-lcd-3.5)

Select the P4-WIFI6 profile for the ST7796. The similarly sized S3 3.5B uses an AXS15231B.

## Wander

[View Wander on GitHub](https://github.com/geastack/demos/tree/main/apps/wander)

Use Node.js 22.18+ on the 22.x line or Node.js 24+, Git, Python 3, CMake, Ninja and a USB data cable. Run the commands from the Demos repository root so the app can find its shared assets. If you already have the repository, start with `npm ci` there.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea setup
```

Choose **Known supported board** and **Waveshare ESP32-P4-WIFI6 Touch LCD 3.5**. Accept `waveshare-p4-3.5` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-p4-waveshare-touch-lcd-3.5` before flashing. Flashing replaces the installed firmware.

```sh
npx gea boards show waveshare-p4-3.5
npx gea flash --board waveshare-p4-3.5 --app wander
```

Swipe through the illustrated destinations. Open a poster to read its details and save a favorite.

## More projects

- [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) (Examples) — Use the on-screen arrows to jump between platforms and collect coins.
- [Temperature Dial](https://github.com/geastack/examples/tree/main/apps/temperature-dial) (Examples) — Try a circular thermostat control on the touchscreen.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
