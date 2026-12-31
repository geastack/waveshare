# Waveshare ESP32-S3-ePaper-1.69-ER2

The ER2 has a round 400 × 400 six-color e-paper display. A full refresh takes about 18 seconds. The image remains visible after power-off. Use KEY for input on this non-touch screen.

| App | What you need | First result |
| --- | --- | --- |
| [Photo Frame](https://github.com/geastack/examples/tree/main/apps/photo-frame) | A writable FAT microSD card and a phone or laptop | Two QR codes for Wi-Fi and the photo editor |
| [ER2 Check](er2-check/) | USB data cable, optional microSD card and battery | Two black bars, a short tone and diagnostics over USB |

## Set up the board

Use Node.js 22.12 or later and npm. Connect USB and back up any firmware you want to keep. Flashing an app replaces the previous one. Install Git and open a terminal where you want to create the Photo Frame project.

```sh
npm i -g @geastack/cli
gea create photo-frame --example photo-frame --yes
cd photo-frame
gea setup
```

Use the arrow keys to select an option and press Enter to confirm.

1. Choose **Known supported board**, then **ESP32-S3 ePaper 1.69 ER2**.
2. Accept **er2** as the board alias. If you choose another name, use it in the commands below.
3. Connect the board by USB and answer **Yes** when asked if it is connected. If several devices appear, select the ER2 by its USB serial number.
4. Leave **OTA host/IP** blank for USB flashing.
5. Check the target ID and USB serial number, then choose **Yes** to save.
6. Use ESP-IDF 6.1.1. If setup offers to install it, choose **Yes** and wait for installation to finish.

The CLI selects the app in the current directory. If you already registered the board, skip setup and verify that `gea boards show er2` lists `esp32-s3-epaper-1.69-er2`.

## Start the slideshow

```sh
gea flash --board er2 --app photo-frame
```

Scan the Wi-Fi code and stay connected even if your phone reports no internet. Then scan the Photos code. Open [the editor](http://192.168.4.1/) in a regular browser. On macOS, the Wi-Fi Join window blocks the photo picker. Choose up to five photos, set each interval to 1–15 minutes and select **Save & play**. Press KEY to show the codes again. After 90 seconds the saved album resumes automatically.

See the [Photo Frame guide](https://github.com/geastack/examples/tree/main/apps/photo-frame#add-photos) for image processing, storage and playback details.

## Switch to the hardware check

From the Photo Frame directory, run the following commands. The check briefly records audio locally and deletes the recording, scans Wi-Fi and advertises over BLE. See the [test sequence](er2-check/) before flashing.

```sh
cd ..
gea create er2-check --example waveshare/epaper-1.69-er2/er2-check --no-install --yes
cd er2-check
npm install
gea boards show er2
```

If the alias was saved only in Photo Frame, run `gea setup` again here.

```sh
gea run --board er2 --app er2-check
```

Stop the monitor with **Ctrl+C**. To restore the slideshow, return to `../photo-frame` and repeat its flash command.

## More projects

For slow-refresh panels, start with a single still image. Adapt the layout to the round 400 × 400 display and keep text away from the corners.

- [PNG Image](https://github.com/geastack/examples/tree/main/apps/image-jsx) (Examples) — Replace `face.png` with a panel-sized image and flash it as a static picture.
- [Static Card](https://github.com/geastack/examples/tree/main/apps/static-card) (Examples) — Edit the text and colors in `components/Card.tsx` to make a label.
- [SVG Charts](https://github.com/geastack/examples/tree/main/apps/svg-charts) (Examples) — Inspect how vector charts look at this resolution.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).

[Board driver and hardware configuration](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/epaper-1.69-er2) · [All Waveshare boards](../)
