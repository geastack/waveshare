# ER2 hardware check

`er2-check` exercises the board in about 30 seconds. It plays a short tone, records about a second of audio locally, checks the recording, and requests deletion. It also writes temporary storage probes, scans nearby Wi-Fi networks, and briefly advertises over BLE.

Flashing replaces the installed firmware. Connect the ER2 by USB. Install Node.js 22.12 or later and Git.

```sh
npm i -g @geastack/cli
gea create er2-check --example waveshare/epaper-1.69-er2/er2-check --no-install --yes
cd er2-check
npm install
```

If the board is not registered, run `gea setup` here and follow the [wizard steps](../#set-up-the-board).

```sh
gea boards show er2
gea run --board er2 --app er2-check
```

This builds, flashes, and opens the USB monitor. Leave it open through the test. The first few checks finish while the panel is still refreshing.

| When | What to look for |
| --- | --- |
| About 2.5 seconds after startup | Clock, battery level, and charging state. Both `/storage` and `/sdcard` should report `readback=true` and `cleanup=true` when available. |
| About 3–4 seconds | Tilt the board gently. Check the three acceleration and gyroscope values. Listen for a 660 Hz tone lasting 250 ms. Look for `mic WAV bytes=`, a nonzero `peak`, and `cleanup=true`. |
| About 15 seconds | The scan reports a network count. The app turns Wi-Fi off and starts advertising as `ER2 check`. |
| About 18–21 seconds | The display settles on **ER2**, two black bands, and **400 x 400**. Look for `refresh complete`. |
| About 30 seconds | The app reports the BLE name and stops advertising. |
| After the first image settles | Briefly press and release BOOT, KEY, and PWR. Check the `down=` and `up=` entries. The first KEY press inverts the pattern once per boot. Allow another full refresh. |

The buttons use `onKeyDown` and `onKeyUp`. The app does not poll GPIOs. Stop the monitor with **Ctrl+C** before flashing another app.

## More projects

For slow-refresh panels, start with a single still image. Adapt the layout to the round 400 × 400 display and keep text away from the corners.

- [Photo Frame](https://github.com/geastack/examples/tree/main/apps/photo-frame) (Examples) — Upload a slideshow over Wi-Fi and play it from microSD.
- [PNG Image](https://github.com/geastack/examples/tree/main/apps/image-jsx) (Examples) — Replace `face.png` with a panel-sized image and flash it as a static picture.
- [Typography](https://github.com/geastack/examples/tree/main/apps/typography) (Examples) — Compare text sizes and font rendering on the panel.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).
