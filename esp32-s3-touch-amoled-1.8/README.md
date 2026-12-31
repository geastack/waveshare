# Waveshare ESP32-S3 Touch AMOLED 1.8

1.8 inch AMOLED touch panel · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-amoled-1.8)

The board menu also lists 1.75-inch models. Match the 1.8-inch marking before saving.

## Stopwatch

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create stopwatch-jsx --example stopwatch-jsx --no-install --yes
cd stopwatch-jsx
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch AMOLED 1.8**. Accept `amoled-18` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-amoled-1.8` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show amoled-18
gea flash --board amoled-18 --app stopwatch-jsx
```

Tap **Start**, wait a few seconds and tap **Lap**. The first reading stays visible as the timer advances. Tap **Pause**, then **Reset** to clear the timer and lap list.

## More projects

- [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock) (Examples) — Watch the seconds hand sweep around a dial with a digital readout.
- [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) (Examples) — Use the on-screen arrows to jump between platforms and collect coins.
- [Neon](https://github.com/geastack/demos/tree/main/apps/neon) (Demos) — Try a 3D runner with a glowing track.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
