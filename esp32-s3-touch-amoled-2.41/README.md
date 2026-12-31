# Waveshare ESP32-S3 Touch AMOLED 2.41 (V1)

2.41 inch AMOLED touch panel (RM69080) · 16MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/touch-amoled-2.41)

Check the PCB revision before flashing. V1 uses the RM69080 and FT6336. V2 has different reset and interrupt wiring.

## Weather

[View Weather on GitHub](https://github.com/geastack/examples/tree/main/apps/weather)

Use Node.js 22.12 or later, Git and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create weather --example weather --no-install --yes
cd weather
npm install
gea setup
```

Choose **Known supported board** and **Waveshare ESP32-S3 Touch AMOLED 2.41 (V1)**. Accept `amoled-241` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-touch-amoled-2.41` before flashing. Flashing replaces the installed firmware.

For live forecasts, add `GEA_WIFI_SSID` and `GEA_WIFI_PASSWORD` to a local `.env` in the app directory before flashing. The build embeds these credentials in the firmware. Keep the file and firmware private.

```sh
gea boards show amoled-241
gea flash --board amoled-241 --app weather
```

Browse the sample cities and switch between hourly and daily forecasts.

## More projects

- [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) (Examples) — Start a timer and save five lap readings.
- [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock) (Examples) — Watch the seconds hand sweep around a dial with a digital readout.
- [Wander](https://github.com/geastack/demos/tree/main/apps/wander) (Demos) — Explore illustrated travel destinations and detail screens.
- [Terra](https://github.com/geastack/demos/tree/main/apps/terra) (Demos) — Fly over a landscape rendered from a height map.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). See [how to run another example or demo](../#run-another-example) and use this board’s alias when flashing.

[All Waveshare boards](../)
