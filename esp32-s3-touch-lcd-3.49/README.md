# Waveshare ESP32-S3 Touch LCD 3.49

3.49 inch 172x640 IPS LCD (AXS15231B QSPI) · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-lcd-3.49)

The native portrait view is only 172 pixels wide.

## Stopwatch

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create stopwatch-jsx --example stopwatch-jsx --no-install --yes
cd stopwatch-jsx
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch LCD 3.49**. Accept `lcd-349` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-lcd-3.49` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show lcd-349
gea flash --board lcd-349 --app stopwatch-jsx
```

Tap **Start**, wait a few seconds and tap **Lap**. The first reading stays visible as the timer advances. Tap **Pause**, then **Reset** to clear the timer and lap list.

## More projects

- [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) (Examples) — Use the on-screen arrows to jump between platforms and collect coins.
- [Typography](https://github.com/geastack/examples/tree/main/apps/typography) (Examples) — Compare text sizes and font rendering on the panel.
- [Intro](https://github.com/geastack/demos/tree/main/apps/intro) (Demos) — See the GeaStack logo animate on startup.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
