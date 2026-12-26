# How to make 12 vertical product ads from six AI video shots

**FrameHush charges $0.036 per output second at 720p for [#46 · Kling 4.0](https://framehush.com/models/kling-4-0#offer-46-720p-base).** Each five-second product shot costs **$0.18** with a still image and no video input. Six shots cost **$1.08** before editing, or **$1.80** with four paid retakes.

An online shop needs three opening ideas, two product finishes and two languages. Rendering every combination would mean 12 separate generations before retakes. If the language only changes the end card, six clean video masters are enough.

This worked production plan uses a fictional travel mug. We checked the FrameHush API rates on 26 December 2026. We did not render the ads or test their sales performance.

## Map the deliverables before writing prompts

Use two approved product images, one ivory mug and one graphite mug. Choose the same neutral background, camera angle and light direction. If a logo must be exact, keep an approved product still for the final packshot and check the moving footage frame by frame.

| Hook | First two seconds | Next three seconds | Reject if |
| --- | --- | --- | --- |
| Morning | A bar of window light reaches the mug | The light settles and leaves room for copy | The handle changes shape |
| Commute | A train-window reflection crosses the background | The mug remains sharp as the reflection clears | The cup drifts or its finish changes |
| Desk | Focus starts on a notebook behind the mug | Focus moves to the lid and holds | The lid opens or acquires new parts |

Each row needs an ivory master and a graphite master. Each master gets an English and a Spanish end card in the editor. If the presenter speaks or the local market requires different visuals, quote those as separate shots.

## Lock the product, vary the hook

Use your approved still as the opening frame on a supported option. Start with [#46 · Kling 4.0 · 720p–1080p · Video ref](https://framehush.com/models/kling-4-0#offer-46-720p-base) for this example. [Open the five-second Studio preset](https://framehush.com/video-studio?model=46&resolution=720p&seconds=5&utm_source=github&utm_medium=guide&utm_campaign=dev_workflows&utm_content=shop_masters), choose 9:16, add the image and confirm the estimate. No reference video is needed.

> Vertical product film. Use the supplied first frame. Keep the mug shape, material, handle and lid fixed. The camera stays on a tripod. A narrow stripe of morning sunlight moves slowly from left to right across the table, then stops. Leave the upper third clear. One take, no captions, no cuts.

For the other hooks replace only the sentence about sunlight. Use the same reference for each finish. Keep the price, claims, captions and call to action out of the generation. Composite approved copy after review.

## Cost the retakes as well as the winners

At $0.036 per output second, five seconds at 720p costs $0.18. The first row below is a planning comparison, not a measured production outcome.

| Production plan | Paid takes | Generation cost |
| --- | ---: | ---: |
| Each language rendered separately, no retakes | 12 | $2.16 |
| Six clean masters, no retakes | 6 | $1.08 |
| Six clean masters plus four paid retakes | 10 | $1.80 |
| Six clean masters plus six paid retakes | 12 | $2.16 |

With four retakes and 12 approved exports, generation costs $0.15 per export. That excludes editing, licensed assets, localization, sound and account funding. If the twelve separate renders need retakes too, count them on their side of the comparison.

## Hand off the batch without duplicating jobs

Give every source shot a stable identifier, such as Desk–Ivory. Record the revision, input asset, settings, task ID, net charge, decision and reason for rejection. Track each exported language separately against the approved source shot. If the English caption is wrong, edit the caption. If the mug changes colour, replace the master and update both exports.

For the first test, compare hooks using the same finish and language. Keep the audience and distribution window comparable. Count approved clips, editing time and downstream results separately. A cheaper render does not establish a better ad.

[Blind-test a product shot across three models](product-shot-test.md) · [Plan a larger batch in n8n](n8n-video-batch-budget.md) · [Full API guide](https://framehush.com/docs/video-api)
