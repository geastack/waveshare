# Waveshare ESP32-S3 Touch AMOLED 1.75C

1.75 inch 466x466 AMOLED (CO5300 QSPI) · 32MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-amoled-1.75c)

Select the entry ending in **1.75C**. The C revision uses the CST9217 touch controller.

## Analog Clock

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create analog-clock --example analog-clock --no-install --yes
cd analog-clock
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch AMOLED 1.75C**. Accept `amoled-175c` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-amoled-1.75c` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show amoled-175c
gea flash --board amoled-175c --app analog-clock
```

The clock starts at **10:10:00** on every boot. Watch the orange seconds hand and compare it with the digital readout. The demo uses elapsed time and does not set the board’s real-time clock.

## More projects

- [Temperature Dial](https://github.com/geastack/examples/tree/main/apps/temperature-dial) (Examples) — Try a circular thermostat control on the touchscreen.
- [Analog Watch](https://github.com/geastack/examples/tree/main/apps/watch-analog) (Examples) — Compare a second watch face with the clock above.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) (Demos) — Drag a finger through swirls of colored fluid.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
