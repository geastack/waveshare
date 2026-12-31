# Waveshare ESP32-S3 Touch LCD 1.54

1.54 inch ST7789 LCD 240x240 · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-lcd-1.54)

Look for the ST7789 color display. The [1.54-inch e-paper board](../esp32-s3-epaper-1.54/) uses a different driver.

## Sky Hop

[View Sky Hop on GitHub](https://github.com/geastack/examples/tree/main/apps/sky-hop)

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create sky-hop --example sky-hop --no-install --yes
cd sky-hop
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch LCD 1.54**. Accept `waveshare-154` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-lcd-1.54` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show waveshare-154
gea flash --board waveshare-154 --app sky-hop
```

Use the left and right arrows to move. Slide your finger from an arrow onto the jump button to leap in that direction and collect coins.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock) (Examples) — Watch the seconds hand sweep around a dial with a digital readout.
- [Bloom](https://github.com/geastack/demos/tree/main/apps/bloom) (Demos) — Watch reaction and diffusion form organic patterns.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
