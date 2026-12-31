# GeaStack for Waveshare

Choose the model and revision printed on your board. Each guide covers setup, flashing and a first example. Install Node.js 24 and Git. Start in any projects directory. Examples use `gea create`. Demos use a shared repository for fonts, artwork and native code.

The [ER2 guide](epaper-1.69-er2/) uses [Photo Frame](https://github.com/geastack/examples/tree/main/apps/photo-frame) from GeaStack Examples and the board-specific [ER2 Check](epaper-1.69-er2/er2-check/). The three round AMOLED guides start with Analog Clock. Other touchscreens feature a mix of games, tools and interactive demos. The 1.54-inch e-paper board uses a static card.

| Board | Default alias | Example |
| --- | --- | --- |
| [ESP32-P4 Knob Touch AMOLED 1.75](esp32-p4-knob-touch-amoled-1.75/) | `waveshare-p4-knob` | Analog Clock |
| [ESP32-P4-WIFI6 Touch LCD 3.5](esp32-p4-touch-lcd-3.5/) | `waveshare-p4-3.5` | Wander |
| [ESP32-P4 Touch LCD 7](esp32-p4-touch-lcd-7/) | `waveshare-p4-7` | Lantern |
| [ESP32-S3 e-paper 1.54](esp32-s3-epaper-1.54/) | `epaper` | Static card |
| [ESP32-S3 ePaper 1.69 ER2](epaper-1.69-er2/) | `er2` | Photo Frame and hardware check |
| [ESP32-S3 Touch AMOLED 1.75](esp32-s3-touch-amoled-1.75/) | `amoled-175` | Analog Clock |
| [ESP32-S3 Touch AMOLED 1.75C](esp32-s3-touch-amoled-1.75c/) | `amoled-175c` | Analog Clock |
| [ESP32-S3 Touch AMOLED 1.8](esp32-s3-touch-amoled-1.8/) | `amoled-18` | Stopwatch |
| [ESP32-S3 Touch AMOLED 2.06](esp32-s3-touch-amoled-2.06/) | `amoled` | Voice Notes |
| [ESP32-S3 Touch AMOLED 2.06 (SH8601)](esp32-s3-touch-amoled-2.06-sh8601/) | `amoled-sh8601` | Ripple |
| [ESP32-S3 Touch AMOLED 2.41 (V1)](esp32-s3-touch-amoled-2.41/) | `amoled-241` | Weather |
| [ESP32-S3 Touch LCD 1.54](esp32-s3-touch-lcd-1.54/) | `waveshare-154` | Sky Hop |
| [ESP32-S3 Touch LCD 3.49](esp32-s3-touch-lcd-3.49/) | `lcd-349` | Stopwatch |
| [ESP32-S3 Touch LCD 3.5B / 3.5B-C](esp32-s3-touch-lcd-3.5b/) | `lcd-35b` | Tic-Tac-Toe |
| [ESP32-S3 Touch LCD 4B](esp32-s3-touch-lcd-4b/) | `waveshare-s3-4b` | Temperature Dial |
| [ESP32-S3 Touch LCD 7](esp32-s3-touch-lcd-7/) | `waveshare-s3-7` | Ember |
| [ESP32-S31 Touch LCD 4.3C](esp32-s31-touch-lcd-4.3c/) | `waveshare-s31-4.3c` | Nimbus |
| [RP2350 Touch AMOLED 2.41](rp2350-touch-amoled-2.41/) | `waveshare-rp2350-amoled-2.41` | Sky Hop |

## Choose another project

| App | Best suited for |
| --- | --- |
| [Stopwatch](https://github.com/geastack/examples/tree/main/apps/stopwatch-jsx) | General-purpose touchscreens |
| [Analog Clock](https://github.com/geastack/examples/tree/main/apps/analog-clock) | Round AMOLED displays |
| [Weather](https://github.com/geastack/examples/tree/main/apps/weather) | Large displays with Wi-Fi |
| [Voice Notes](https://github.com/geastack/examples/tree/main/apps/voice-notes) | Boards with microphones and microSD storage |
| [Sky Hop](https://github.com/geastack/examples/tree/main/apps/sky-hop) | A first touchscreen game |
| [Photo Frame](https://github.com/geastack/examples/tree/main/apps/photo-frame) | E-paper boards with Wi-Fi and microSD storage |

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme). Try [Ripple](https://github.com/geastack/demos/tree/main/apps/ripple) for touch input, [Lantern](https://github.com/geastack/demos/tree/main/apps/lantern) for 3D animation or [Ember](https://github.com/geastack/demos/tree/main/apps/ember) for a kitchen appliance interface.

### Run another example

Use the folder name from the Examples link as the `--example` value. For example, to try Sky Hop on a registered AMOLED 2.06, run these commands from your projects directory.

```sh
gea create sky-hop --example sky-hop --no-install --yes
cd sky-hop
npm install
gea boards show amoled
gea flash --board amoled --app sky-hop
```

Substitute your board’s alias for `amoled`. If the alias was saved only in the first project, run `gea setup` in the new one. Check the app’s `gea.targets` in `package.json` before switching platforms.

### Run a demo

Demos share assets and native code. Follow the individual demo’s prerequisites and run its commands from the repository root. For example, to try Ripple on the AMOLED 2.06, use Node.js 22.18+ on the 22.x line or Node.js 24+.

```sh
git clone https://github.com/geastack/demos.git
cd demos
npm ci
npx gea boards show amoled
npx gea flash --board amoled --app ripple
```

The Demos repository documents the AMOLED 2.06 and Mosaico as its reference boards. Other displays may need layout or hardware adjustments. [GeaStack Targets](https://github.com/geastack/targets) contains the drivers and hardware definitions.
