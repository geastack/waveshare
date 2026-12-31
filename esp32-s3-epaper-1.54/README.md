# ESP32-S3 e-paper 1.54

1.54 inch e-paper · 8MB flash · [Target definition](https://github.com/geastack/targets/tree/main/targets/esp32-s3/waveshare/epaper-1.54)

The 200 × 200 e-paper panel retains the last image after power-off. Use a static first screen and wait for the full refresh before checking it.

## Static card

Use Node.js 22.12 or later and a USB data cable. Open a terminal where you want to create the project.

```sh
npm i -g @geastack/cli
gea create paper-card --starter blank --targets esp32 --no-install --yes
cd paper-card
npm install
gea setup
```

Choose **Known supported board** and **ESP32-S3 e-paper 1.54**. Accept `epaper` as the alias, identify the board by its USB serial number and save. If asked, install the suggested toolchain. Check that the saved target is `esp32-s3-epaper-1.54` before flashing. Flashing replaces the installed firmware.

For this compact display, append these rules to `src/styles.css` before building.

```css
.app, .panel { padding: 4px; background-color: white; color: black; }
.title { font-size: 20px; color: black; }
.eyebrow, .copy { display: none; }
```

```sh
gea boards show epaper
gea flash --board epaper --app paper-card
```

Look for **Paper Card**. Edit the title in `src/index.tsx` and flash again to test a second image.

## More projects

For slow-refresh panels, start with a single still image. Adapt the layout to 200 × 200 and use black on white. The sample card is 320 pixels wide, so reduce its width and padding.

- [PNG Image](https://github.com/geastack/examples/tree/main/apps/image-jsx) (Examples) — Replace `face.png` with a panel-sized image and flash it as a static picture.
- [Static Card](https://github.com/geastack/examples/tree/main/apps/static-card) (Examples) — Edit the text and colors in `components/Card.tsx` to make a label.
- [Typography](https://github.com/geastack/examples/tree/main/apps/typography) (Examples) — Compare text sizes and font rendering on the panel.

Browse more projects in [GeaStack Examples](https://github.com/geastack/examples/tree/main/apps) and [GeaStack Demos](https://github.com/geastack/demos#readme).

[All Waveshare boards](../)
