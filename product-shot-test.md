# How to compare WAN 3.0, Kling 4.0 and Seedance 2.6 on one product shot

**FrameHush · 26 December 2026 · A test plan for editors**

You need five seconds of footage for a product ad. A bottle has to stay recognizable as a light passes over it, and the last second has to hold still for a caption. Which video model would you put into production?

A first pass with all three options costs **$0.57** in quoted generation charges. Three attempts per model cost **$1.71**. You can stop after the first pass if the prompt needs work.

FrameHush sells the three options below. We checked the public Studio estimates for this exercise. We have not generated or scored the clips, so there is no claimed winner. These amounts describe usage, not the minimum account top-up.

## 1. Check the estimate before running anything

Use text only, 720p, five seconds, landscape 16:9 and no input files. The links open Studio with a model option, resolution and duration in the URL. Verify those three fields and set the same aspect ratio for every run. Opening an estimate does not submit a generation.

| FrameHush option and rate card | One take | Three takes | Check in Studio |
| --- | ---: | ---: | --- |
| [#38 · WAN 3.0 · 480p–1080p · Video ref](https://framehush.com/models/wan-3-0#offer-38-720p-base) | $0.14 | $0.42 | [Estimate #38](https://framehush.com/video-studio?model=38&resolution=720p&seconds=5&utm_source=github&utm_medium=guide&utm_campaign=product_shot_3x3&utm_content=option38) |
| [#46 · Kling 4.0 · 720p–1080p · Video ref](https://framehush.com/models/kling-4-0#offer-46-720p-base) | $0.18 | $0.54 | [Estimate #46](https://framehush.com/video-studio?model=46&resolution=720p&seconds=5&utm_source=github&utm_medium=guide&utm_campaign=product_shot_3x3&utm_content=option46) |
| [#60 · Seedance 2.6 · 720p–1080p · Video ref](https://framehush.com/models/seedance-2-6#offer-60-720p-base) | $0.25 | $0.75 | [Estimate #60](https://framehush.com/video-studio?model=60&resolution=720p&seconds=5&utm_source=github&utm_medium=guide&utm_campaign=product_shot_3x3&utm_content=option60) |

If a numbered option is unavailable or the current estimate differs, record the change before continuing. These are USD examples without discounts. Score the visuals with playback muted. This test makes no comparison of audio features.

## 2. Give each model the same prompt

> A single matte ivory bottle with a cobalt blue cap stands on a charcoal tabletop. The front has one small blue circle and no lettering. The camera is locked. A narrow stripe of window light moves from left to right across the bottle during the first four seconds. The bottle stays completely still. Hold the final frame for one second. Leave the right third of the frame empty for a caption. One continuous landscape shot, no cuts, no text.

This is a fictional product. To test the fidelity of an actual brand asset, start a separate image-reference test and check its price first.

Run one take per option. If the brief is wrong, change it for all three and start a new round. Keep the previous charges in the project budget. If the brief works, repeat twice without changing the prompt.

## 3. Score the exported shots without looking at the model names

Shuffle the files and assign letters A through I. Keep the key separate. For each file, record three yes/no answers.

- **Shape** — At the beginning, middle and end, is there one bottle, one cap and one circle, with no extra lettering or distortion?
- **Motion** — Does the light cross the bottle while the product and camera stay still?
- **Edit** — Is the right third clear, with a stable final second for a caption?

For this brief a keeper must pass all three checks. Save the original file before editing if you also need to [check generation provenance](checking-a-4k-video.md).

## 4. Price the clips you would actually use

Divide the total net charge for an option by its number of keepers. Include billed takes you discarded. Count a fully refunded job as zero net spend. With no keepers, record the spend and mark the test unsuccessful.

**Example using one model.** Three WAN 3.0 takes cost $0.42. Keep one and it costs $0.42. Keep two and the average drops to $0.21. If none passes, you spent $0.42 and still need the shot.

Three takes are a small screen for a single brief. Before quoting a client, repeat the test on a harder shot and track the time spent handling failures and edits.

[Budget a batch with your own retake rate](https://framehush.com/articles/video-production-budget-en.html) · [Check current prices](https://framehush.com/en/pricing) · [Video API guide](https://framehush.com/docs/video-api)

Next, [turn an approved shot into localized product ads](ecommerce-video-variants.md).
