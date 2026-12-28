# Two O’Clock

![Red shutters open on a snowy cuckoo clock. A brass bird calls twice and settles on the sill.](preview.gif)

[Watch with sound](demo.mp4) · [中文说明](README.zh-CN.md) · [Shot prompts](prompts.md)

Can you spot a six-frame delay? The clock strikes two. Listen for the high call and the lower answer while watching the bird’s lower beak.

## Try the timing test

1. Download [index.html](index.html) using **Download raw file**, then open the saved file in a browser. It runs offline with Canvas and Web Audio.
2. Leave **Sound** on and play **In sync**. Replay with **Audio +250 ms** on the same device. The entire soundtrack shifts by 12,000 samples at 48 kHz. Each picture stays on its original frame.
3. Choose **First call** to freeze the open beak at frame 51. Use the slider to find the second opening around frame 84. **Save PNG** captures the current 1280 × 720 picture.

The six-second [MP4](demo.mp4) includes the synchronized effects. The GIF is silent and pauses briefly on the last frame. Device playback latency can vary.

## Make a two-frame reveal

Save [the closed clock](before.png) and [the bird on the sill](after.png). Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=two_oclock&utm_campaign=before-after-studio&utm_content=before-after-studio), load the two pictures, choose **Side by side** and fit each whole picture before exporting. Try your own pair with the camera fixed as a door opens. The web tool compares stills. The moving gears, bird and sound test live in the local HTML.

[Explore more motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

## Why NextGAN2.0?

The [LINs-lab model card](https://huggingface.co/LINs-lab/NextGAN-Models) shows native text-driven MiniMax-H3 video with sound and separate Wan2.1 video checkpoints. Two short calls give a viewer two specific moments to check in a generated clip. See the [authors’ validation notes](https://huggingface.co/LINs-lab/NextGAN-Models/blob/main/h3/validation.md) for limits on the converted adapters. End-to-end ComfyUI generation with supplied frames remains unverified.

Teruns drew and animated this scene in code and synthesized its effects locally. No model, weights, third-party media or paid service were used to produce it. This is an independent timing exercise, with no model quality or speed claim. The [MIT license](LICENSE) covers the original files in this repository. External models have separate terms and geographic restrictions.
