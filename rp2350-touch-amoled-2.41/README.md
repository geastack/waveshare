# Waveshare RP2350 Touch AMOLED 2.41

2.41 inch 450x600 AMOLED touch panel (RM690B0) · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/rp2350/waveshare/touch-amoled-2.41)

Install the Pico SDK and set `PICO_SDK_PATH`. Install `picotool` or hold BOOTSEL while connecting USB for UF2 flashing. The default orientation is portrait.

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

Choose **Known supported board** and **Waveshare RP2350 Touch AMOLED 2.41**. Accept `waveshare-rp2350-amoled-2.41` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `rp2350-waveshare-touch-amoled-2.41` before flashing. Flashing replaces the installed firmware.

```sh
gea boards show waveshare-rp2350-amoled-2.41
gea flash --board waveshare-rp2350-amoled-2.41 --app sky-hop
```

Use the left and right arrows to move. Slide your finger from an arrow onto the jump button to leap in that direction and collect coins.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Create the timer with `gea create stopwatch-jsx --example stopwatch-jsx --targets rp2350 --yes`.
- [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) (Demos) — Drag a finger through swirls of colored fluid.
- [Terra](https://github.com/geastack/demos/tree/main/apps/terra) (Demos) — Fly over a landscape rendered from a height map.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
