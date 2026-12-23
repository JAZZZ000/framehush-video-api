# Is a 3840 × 2160 AI video evidence of native 4K generation?

**FrameHush · A field note on checking a Seedance 2.6 delivery · 23 December 2026**

A file can be 3840 × 2160 and still have started at 720p. In a small verification experiment, the upscaled file even had the higher bitrate. If your contract specifies the original generation resolution, checking the file dimensions alone leaves the central question unanswered.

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

## What this means for the budget

For ten seconds with no input video, the dated [Seedance 2.6 #54 rate](https://framehush.com/models/seedance-2-6) gives $2.83 at 4K. Processing a ten-second **existing** clip with [HD upscaling #29](https://framehush.com/models/hd-upscaling) to a 4K target costs $0.18. The second quote still needs the original footage. Pricing only that final step would understate the total cost of creating a video from scratch.

An upscale may be exactly what an editor wants when the performance and timing are already right. The three files above illustrate one verification method under specific conditions. They cannot establish a detection rate for other files, edits, models or services.

[Review the original experiment and screenshots](https://framehush.com/articles/seedance-2-6-en.html) · [Compare the price of a ten-second clip](ten-second-video-api-prices.md) · [All guides](README.md)
