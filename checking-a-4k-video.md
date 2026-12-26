# Is a 3840 × 2160 AI video evidence of native 4K generation?

**FrameHush · Seedance 2.6 delivery test, 23 December 2026 · API quotes checked 26 December 2026**

A file can be 3840 × 2160 and still have started at 720p. In a small verification experiment, the upscaled file even had the higher bitrate. If your contract specifies the original generation resolution, checking the file dimensions alone leaves the central question unanswered.

For a ten-second shot, FrameHush quotes **$2.83** for [#54 · Seedance 2.6 at 4K](https://framehush.com/models/seedance-2-6#offer-54-4k-base) without video input. Generating at 720p on #60 and then upscaling to 4K costs **$0.68** in two steps. If the brief requires original 4K generation, the second route does not qualify.

## Two originals, three files

The [full verification walkthrough](https://framehush.com/articles/seedance-2-6-en.html) documents two original generations and one derived file. The first original was downloaded directly at 4K. The second original was generated at 720p. We kept the second file and made a separate upscale to 4K from it.

| File | Delivered dimensions | Video bitrate | Generation resolution reported by the verifier |
| --- | --- | ---: | --- |
| A, original download | 3840 × 2160 | 16.89 Mbps | 4K |
| B, lower-resolution original | 1280 × 720 | 11.17 Mbps | 720p |
| B, upscaled copy | 3840 × 2160 | 22.99 Mbps | 720p |

A and the upscaled B had the same dimensions. The upscaled copy of B carried about 36% more bits per second than A, yet its reported generation resolution stayed at 720p. The increase in bitrate described the delivered encoding. It did not establish where the picture started.

## A practical acceptance check

1. **Agree on the requirement before ordering.** A 4K delivery file and a generation originally made at 4K answer two different production needs. Write down which one the client requires.
2. **Keep the first download.** Work on a copy. Editing, recompressing or uploading through a messaging app can change the file and remove evidence you may need later.
3. **Check the container and stream.** Record the pixel dimensions and video bitrate. This step answers what you received.
4. **Check the generation information separately.** If the original is supported by the model verifier, compare its reported model version and resolution with the ordered specification. The linked guide shows where to find those fields. Only send footage to a verification service when you have permission to share it.
5. **Record uncertainty.** A missing credential or an inconclusive response leaves the origin unresolved. It does not, on its own, establish misconduct. Ask for the untouched original or supporting evidence.

A [Content Credentials check](https://framehush.com/articles/c2pa-en.html) can help you examine a signer and the recorded history when credentials are present. Check which claims are actually present before relying on them for resolution or model identification.

## How much does a 10-second Seedance 2.6 video cost at 4K?

These are FrameHush API estimates in USD for a new job. They do not identify the offers used to produce the test files above. For each row, keep the output at ten seconds and change only the video input.

| FrameHush offer | What gets billed | No input video | One 5-second reference |
| --- | --- | ---: | ---: |
| [#54 · Seedance 2.6 · 4K](https://framehush.com/models/seedance-2-6#offer-54-4k-base) | $0.283 per combined input and output second | $2.83 | $4.245 |
| [#59 · Seedance 2.6 · 4K](https://framehush.com/models/seedance-2-6#offer-59-4k-base) | $0.38 per output second without video input, [double the rate with video input](https://framehush.com/models/seedance-2-6#offer-59-4k-ref) | $3.80 | $7.60 |

For #54 the five-second reference adds five billable seconds. For #59 it changes the rate on all ten output seconds. If the first take is unusable and a second attempt is billed at the same rate, the two referenced takes total **$8.49** on #54 or **$15.20** on #59.

[Check #54 in Studio at 4K for 10 seconds](https://framehush.com/video-studio?model=54&resolution=4K&seconds=10&utm_source=github&utm_medium=guide&utm_campaign=proof_cost&utm_content=direct4k). The preset has no reference footage. Add your own file to check the second scenario. A quote describes the requested setting. Verify the original output separately.

## What if the editor only needs a 4K delivery file?

- **Existing approved shot.** [#29 · HD upscaling](https://framehush.com/models/hd-upscaling#offer-29-4k-base) costs $0.018 per source second at a 4K target, or **$0.18** for ten seconds. This covers processing alone.
- **New shot.** [#60 · Seedance 2.6 at 720p](https://framehush.com/models/seedance-2-6#offer-60-720p-base) costs $0.05 per output second. [Check the 10-second 720p estimate](https://framehush.com/video-studio?model=60&resolution=720p&seconds=10&utm_source=github&utm_medium=guide&utm_campaign=proof_cost&utm_content=base720). One attempt costs **$0.50**. Upscale only the approved take for **$0.68** total. If you pay for three attempts and upscale just one, budget **$1.68**.

An upscale may be exactly what an editor wants when the performance and timing are already right. The three files above illustrate one verification method under specific conditions. They cannot establish a detection rate for other files, edits, models or services.

[Review the original experiment and screenshots](https://framehush.com/articles/seedance-2-6-en.html) · [Compare the price of a ten-second clip](ten-second-video-api-prices.md) · [All guides](README.md)
