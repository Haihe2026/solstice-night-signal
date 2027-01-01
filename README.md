# Night Signal

![A raccoon raises a lantern in the snow. The signal turns green and a red locomotive rolls into the station.](preview.gif)

[Watch film](demo.mp4) · [Download the offline player](https://github.com/Haihe2026/solstice-night-signal/archive/refs/heads/main.zip) · [中文](README.zh-CN.md)

**Would you recognize the stationmaster by silhouette alone?** Keep an eye on the little window in the handle of the lantern. It should stay open even at 32 pixels.

1. Unzip the download. Open `index.html` in Chrome. Press **Play** if motion is reduced. The silent scene lasts eight seconds.
2. Select **At arrival** to stop at 7.50 s. Switch **Sprite** between **Outline**, **Cranberry** and **Glacier**. Scrub back to 2 s to try the raised lantern.
3. **Save PNG** exports the full 960 × 600 station. **Save 32 × 32 PNG** exports just the current sprite with a transparent background. Try the colored sprite as a source for the [prompt exercises](prompts.md).

The 160 × 100 stage is drawn in integer pixels. The small sprite has its own canvas. There are no external files to load for the animation. Outline marks the outer and inner transparent boundaries of the sprite for inspection. It does not calculate the model's edge map.

## Make a comparison card

Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=night_signal&utm_campaign=before-after-studio) and add [before](before.png) and [after](after.png). Select **Side by side**, expand **Adjust individual images**, fit both full frames and export a 1920 × 1080 PNG. The studio lays out the two stills. The player creates the animation and source files.

## Source and scope

[Solstice 62M ControlNet](https://huggingface.co/ThalisAI/solstice-62m-controlnet) inspired this exercise. The authors describe five control branches. This hand-drawn sprite exercise supplies input artwork. It runs no model. All three views use original Canvas artwork.

[Explore more motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples) · [MIT for our code and original media](LICENSE)
