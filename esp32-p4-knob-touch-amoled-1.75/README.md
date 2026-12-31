# Waveshare ESP32-P4 Knob Touch AMOLED 1.75

1.75 inch CO5300 MIPI-DSI AMOLED (466 × 466) · 32MB flash · [Target definition](https://github.com/geastack/targets/blob/main/targets/esp32-p4/waveshare/knob-touch-amoled-1.75.json)

The dial fills the round screen. The clock runs without touch or rotary input.

## Analog Clock

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create analog-clock --example analog-clock --no-install --yes
cd analog-clock
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-P4 Knob Touch AMOLED 1.75**. Accept `waveshare-p4-knob` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-p4-waveshare-knob-touch-amoled-1.75` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show waveshare-p4-knob
gea flash --board waveshare-p4-knob --app analog-clock
```

The clock starts at **10:10:00** on every boot. Watch the orange seconds hand and compare it with the digital readout. The demo uses elapsed time and does not set the board’s real-time clock.

## More projects

- [Temperature Dial](https://github.com/geastack/examples/tree/main/apps/temperature-dial) (Examples) — Try a circular thermostat control on the touchscreen.
- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Time a run and save up to five lap readings.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) (Demos) — Drag a finger through swirls of colored fluid.
- [Orbit](https://github.com/geastack/demos/tree/main/apps/orbit) (Demos) — Explore a real-time 3D scene.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
