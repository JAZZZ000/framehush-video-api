# A two-shot vertical drama in ComfyUI and Seedance 2.6

**FrameHush charges $0.05 per output second at 720p for [#60 · Seedance 2.6](https://framehush.com/models/seedance-2-6#offer-60-720p-base).** The six-second opening and four-second reaction cost **$0.50** together. One paid retake of the reaction brings the total to **$0.70**. These 26 December 2026 estimates use still frames, with no video input.

A night clerk finds a red envelope under a locked door. At the cut, the envelope must be in the same hand, on the same side of the frame. The fastest continuity check happens before generating video.

Prepare three portrait stills in ComfyUI. Use the **same middle file** as the intended end of shot one and start of shot two. A shared target gives the editor a reference for the cut. Generated frames can still drift.

We checked the image preparation with synthetic test inputs and ComfyUI 0.12.3 core nodes. We verified the estimates separately. This is a production plan, not a review of generated footage.

## 1. Plan the three stills

| File | Composition | Continuity check |
| --- | --- | --- |
| A · start | A locked blue door, a red envelope on the floor, the clerk kneeling at screen left | The door handle is on the right. The clerk wears a grey sleeve. |
| B · handoff | The clerk holds the sealed envelope at chest height | Keep the thumb, seal and both corners visible. Save this file once. |
| C · end | The clerk looks up towards the door, still holding the envelope | The seal stays intact. Leave headroom for the change of gaze. |

Use owned or licensed stills. Keep the camera height and lens consistent. Frame action away from the bottom caption area.

## 2. Build the frame check with core nodes

For each of A, B and C, connect **Load Image → Upscale Image (ImageScale) → Save Image**. There are three parallel paths. Choose single still images.

- Set width to 720 and height to 1280. Use Lanczos and center crop for this example.
- Give the three Save Image nodes different filename prefixes. Check the exported files visually. The center crop can cut off the hand if the source is wide.
- Connect the scaled A and B outputs to an **Image Batch** node in that order. Connect its output and scaled C to a second Image Batch, then to **Preview Image**. Step through the three images before approving the set.
- Keep the three exported files separate. The batch is for review only. Inspect PNG metadata before sharing files because image workflows can embed their settings.

This graph has 12 nodes and 11 connections. The image check runs locally and needs no video API credential. No third-party node pack or model download is required.

## 3. Direct the two shots

Choose **#60 · Seedance 2.6 · 720p–1080p · Video ref**. Select 9:16 and 720p. Confirm frame-pair support for your account before rendering. The links below open duration presets. Set the portrait ratio and provide the two stills yourself.

**[Shot 1 · A to B · 6 seconds](https://framehush.com/video-studio?model=60&resolution=720p&seconds=6&utm_source=github&utm_medium=guide&utm_campaign=dev_workflows&utm_content=drama_ab)**

> Static vertical shot. The clerk reaches down with the right hand, lifts the red envelope and pauses with it at chest height. Keep the door closed and the envelope sealed. Finish on a still beat. No cut.

**[Shot 2 · B to C · 4 seconds](https://framehush.com/video-studio?model=60&resolution=720p&seconds=4&utm_source=github&utm_medium=guide&utm_campaign=dev_workflows&utm_content=drama_bc)**

> Begin in the paused pose. The clerk hears a knock and raises their eyes towards the door. The right hand stays at the same height. Keep the blue door, seal and sleeve unchanged. Hold the reaction. No camera move.

For an API workflow, check the exact ID returned by your account. The [FrameHush guide, section 6](https://framehush.com/docs/video-api) specifies `image_url` and `last_image_url` for this option. Passing only the first URL gives an ordinary reference. Keep credentials outside the ComfyUI graph and use an approved asset location.

## 4. Review the cut and the retake budget

The opening costs $0.30 and the reaction costs $0.20. If only the reaction needs work, keep the approved opening and render just the four seconds you need. Twelve scenes with the same timing and one paid reaction retake each would cost $8.40, before still production or editing.

Put the actual last frame of shot one beside the actual first frame of shot two. Check the thumb, seal and handle. If the end of shot one looks good but differs from B, try using that approved extracted frame as the new start of shot two. Recheck framing and price before resubmitting. Trim any duplicated hold in the edit.

[Batch planning in n8n](n8n-video-batch-budget.md) · [How to count discarded takes](https://framehush.com/articles/video-production-budget-en.html)
