# What does a 10-second AI video cost across video APIs?

**FrameHush · 23 December 2026 · USD**

Updated December 24, 2026 with a WAN 3.0 example at 1080p and the Seedance 2.5 flat-fee comparison. The other quotes retain their original date.

A quote of $0.07 per second looks a lot like $0.70 per video on a ten-second job. They only happen to agree at that length. And a $0.045 quote for processing ten seconds can describe an entirely different purchase.

We priced one short product shot, then checked how the numbers change when you choose a different model, resolution or billing unit. FrameHush sells video generation and publishes this comparison. The linked retail pages let you check both sides of each example.

## One prompt, ten seconds, no video input

Imagine a locked camera looking at a ceramic cup as steam rises. Request a single ten-second output from text alone. For each row, keep the resolution fixed. Use the lowest FrameHush public total we found for that exact row. The other column gives one published offer from another service. Click the service name for its rate card.

| Model and output | FrameHush Studio | FrameHush total | Other public rate | Other total |
| --- | --- | ---: | --- | ---: |
| [WAN 3.0](https://framehush.com/models/wan-3-0) · 720p | #38 · $0.028/s | $0.28 | [Atlas Cloud](https://www.atlascloud.ai/pricing/wan-3.0-pricing) · $0.08/s | $0.80 |
| [WAN 3.0](https://framehush.com/models/wan-3-0) · 1080p | #38 · $0.037/s | $0.37 | [Atlas Cloud](https://www.atlascloud.ai/pricing/wan-3.0-pricing) · $0.16/s | $1.60 |
| [HappyWan](https://framehush.com/models/happywan) · 720p | #49 · $0.03/s | $0.30 | [Runway](https://dev.runway.com/learn/happywan-api) · $0.10/s | $1.00 |
| [Kling 4.0](https://framehush.com/models/kling-4-0) · 1080p | #46 · $0.043/s | $0.43 | [Runway](https://dev.runway.com/learn/kling-4-0-api) · $0.235/s | $2.35 |
| [Kling 4.5 Preview](https://framehush.com/models/kling-4-5) · 480p | #50 · $0.046/s | $0.46 | [PoYo](https://poyo.ai/hub/kling-4-5-preview-api-pricing) · $0.044/s | $0.44 |
| [MiniMax H3](https://framehush.com/models/minimax-h3) · 768p | #30 · $0.015/s | $0.15 | [fal](https://fal.ai/models/minimax/h3/text-to-video) · $0.06/s | $0.60 |
| [MAGI2](https://framehush.com/models/magi2) · 1080p | #48 · $0.07/s | $0.70 | [loopling](https://loopling.ai/developers/models/magi-2) · $0.0616/s | $0.62 |
| [Seedance 2.0](https://framehush.com/models/seedance-2-0) · 720p | #34 · $0.70/clip | $0.70 | [Runway](https://dev.runwayml.com/learn/seedance-2-0-api) · $0.30/s | $3.00 |
| [Seedance 2.5](https://framehush.com/models/seedance-2-5) · 720p | #36 · $0.061/s | $0.61 | [Runway](https://dev.runway.com/learn/seedance-2-5-api) · $0.30/s | $3.00 |
| [Seedance 2.5 Flash](https://framehush.com/models/seedance-2-5-flash) · 720p | #37 · $0.052/s | $0.52 | [Runway](https://dev.runway.com/learn/seedance-2-5-flash-api) · $0.20/s | $2.00 |
| [Seedance 2.6](https://framehush.com/models/seedance-2-6) · 1080p | #60 · $0.08/s of output | $0.80 | [WaveSpeed](https://wavespeed.ai/docs/docs-api/bytedance/seedance-2.6/text-to-video) · $0.855/s | $8.55 |
| [Seedance 2.6 Flash](https://framehush.com/models/seedance-2-6-flash) · 1080p | #58 · $0.069/s | $0.69 | [WaveSpeed](https://wavespeed.ai/docs/docs-api/bytedance/seedance-2.6-flash/text-to-video) · $0.288/s | $2.88 |

**Two rows where the other quote is lower.** In the 480p Kling 4.5 Preview example, PoYo's draft mode costs two cents less. In the 1080p MAGI2 example, loopling costs eight cents less. Its $0.0616 rate gives $0.616 for ten seconds. The service rounds up once per clip to $0.62. For 100 separate clips that is $62, even though multiplying the unrounded rate by 1,000 seconds gives $61.60.

**What the prices include.** The Atlas Cloud and WaveSpeed numbers use displayed discounts. PoYo uses its standard pay-as-you-go credit price. Runway publishes the dollar equivalents of its credits. We assume no negotiated rates, additional prepayment bonuses, tax or paid extras. The WAN 3.0 1080p example uses the standard 1080p row with the displayed discount. Atlas Cloud lists ESR separately. An introductory offer may end. A minimum deposit can also exceed the cost of the shot.

## How much would 100 ten-second attempts cost?

Keep the same text-only inputs. Each row compares 100 separately billed ten-second clips at one resolution. We used the standard HappyWan tier and excluded the optional Kling HDR charge. These are 1,000 seconds of paid renders. A team that needs 100 approved clips may have to buy more attempts.

| Model and output | FrameHush | First outside quote | Second outside quote |
| --- | ---: | ---: | ---: |
| WAN 3.0 · 720p | #38 · $28 | [Atlas Cloud](https://www.atlascloud.ai/pricing/wan-3.0-pricing) · $80 | [fal](https://fal.ai/models/alibaba/wan-3.0/text-to-video) · $100 at $0.10/s |
| WAN 3.0 · 1080p | #38 · $37 | [Atlas Cloud](https://www.atlascloud.ai/pricing/wan-3.0-pricing) · $160 | [fal](https://fal.ai/models/alibaba/wan-3.0/text-to-video) · $200 at $0.20/s |
| HappyWan · 720p | #49 · $30 | [Runway](https://dev.runway.com/learn/happywan-api) · $100 | [PoYo](https://poyo.ai/hub/happywan-api-pricing) · $80 at $0.08/s |
| Kling 4.0 · 1080p | #46 · $43 | [Runway](https://dev.runway.com/learn/kling-4-0-api) · $235 | [fal](https://fal.ai/models/kling/v4/text-to-video) · $235 at $0.235/s |

The two outside Kling quotes agree. The HappyWan quotes differ by $20 for this batch. These are published retail examples. Check the current mode, sound settings, queue and credit requirements before buying.

For WAN 3.0 at 1080p, 100 usable clips and 20 completed but rejected takes mean 120 billable renders. That costs $44.40 on FrameHush #38, $192 on Atlas Cloud or $240 on fal. A 20% rejection rate would instead imply about 125 attempts per 100 usable clips. Use each service’s own observed acceptance rate when budgeting.

## When does a flat fee beat a per-second rate?

For [Seedance 2.5 at 720p](https://framehush.com/models/seedance-2-5), #36 charges $0.061 per output second and #5 charges $1.20 per video. With text alone, a 19-second clip costs $1.159 on #36. At 20 seconds, that climbs to $1.22, so #5 saves $0.02 per clip. At 30 seconds the difference grows to $0.63. For 100 completed 30-second takes, #5 costs $120 and #36 costs $183. Both options accept whole seconds from 5 through 30. Check the controls you need before choosing.

## Why two Seedance 2.6 totals can both be correct

On 23 December at 09:23 UTC we checked [FrameHush’s public rates](https://framehush.com/pricing.json). For ten seconds at 1080p with no video input, **#60 costs $0.80** at $0.08 per output second. Option #54 prices both input and output at $0.19 per second. It costs $1.90 for that shot. With a five-second video reference, #54 costs $2.85 and #60 stays at $0.80.

For **100 fifteen-second 1080p attempts** without video input, #60 comes to $120 and #54 to $285. Check the selected option in Studio before you start. [See the effect of adding a reference video](seedance-video-pricing.md).

## The $0.045 quote starts with a file

If the cup video already exists, [FrameHush HD upscaling](https://framehush.com/models/hd-upscaling) #29 quotes $0.0045 per second for a 1080p target, or **$0.045 for ten seconds**. The [fal standard upscaler](https://fal.ai/models/fal-ai/bytedance-upscaler/upscale/video) lists $0.0072 per second at 30 fps for that target, or **$0.072**. These prices cover processing an existing video. They leave out the cost of creating it, and the algorithms can produce different results.

For example, generating at 720p on WAN 3.0 #38 and then paying to upscale once adds up to $0.325. Generating directly at 1080p on #38 costs $0.37. That $0.045 difference is worth weighing against what you need the final file to show. An upscale cannot prove that an original was generated at the delivery resolution.

## The short test that matters before a large order

Pick three shots that can fail in distinct ways. Try the cup with rising steam, a hand lifting it by the handle and a slow camera move past a printed label. Decide what counts as a usable take before opening the results. Record the total paid and the number of clips the editor kept.

Dividing those numbers gives the cost per usable clip. If one option gets the hand right on the first try and another needs three takes, the price ranking can change. These are proposed tests. We compared published prices and estimates, with no claim about measured output quality, speed, audio, commercial rights or model revision.

The numbers beginning with # are FrameHush Studio labels. For current quotes, check [the comparison with live FrameHush prices](https://framehush.com/articles/video-api-price-comparison-en.html) and confirm the estimate for your own inputs before paying.

[How many clips fit in $10?](ten-dollar-video-budget.md) · [All guides](README.md)
