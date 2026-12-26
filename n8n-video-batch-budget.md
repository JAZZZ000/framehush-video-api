# How to budget 100 HappyWan video clips in n8n with retakes and reference footage

A shop needs 100 ten-second clips. The editor has room for 20 retakes and a $40 generation budget. Forty original shots and ten retakes use the same five-second reference clip. Can the team afford the run?

**Only [FrameHush #49 · HappyWan](https://framehush.com/models/happywan#offer-49-720p-base) fits this $40 budget at 720p.** Here is how the three FrameHush API offers bill the same 120 attempts.

| HappyWan offer | 720p rate on 26 December 2026 | Batch cost |
| --- | --- | ---: |
| [#49](https://framehush.com/models/happywan#offer-49-720p-base) | $0.03 per output second | **$36.00** |
| [#65](https://framehush.com/models/happywan#offer-65-720p-base) | $0.03 per second of input video and output combined | $43.50 |
| [#63](https://framehush.com/models/happywan#offer-63-720p-base) | $0.65 per video | $78.00 |

The extra $7.50 on #65 comes from 250 seconds of reference footage. With no video input, #49 and #65 tie at this duration.

We ran a read-only workflow in n8n 2.50.20 and checked the individual estimates on 26 December 2026. No generations were purchased. The retake allowance is a planning assumption. It does not guarantee 100 acceptable clips.

## Build the estimate

Use a Manual Trigger, Edit Fields, HTTP Request and a calculation step. The planning run needs no API key. Stop after the estimate.

1. In **Edit Fields**, add the six number fields below. Keep them in a node named **Plan shots**.
2. In **HTTP Request**, select GET and enter [the public USD rate feed](https://framehush.com/pricing.json). Select no authentication. Leave the request body empty. Read the feed once for the whole batch.
3. Inspect the returned rates. Match the full offer label, 720p and the base row where the separate reference-rate flag is false. Check the billing unit, video-reference rule and allowed duration. Require exactly one matching row per option. If a rate disappears or the billing rule changes, stop and review the job.
4. Calculate the quantities below using the numbers from **Plan shots**. You can use an n8n calculation node or copy the three rows into a sheet. Multiply each quantity by its live unit price. Subtract the total from your budget.

| Field | Example | Meaning |
| --- | ---: | --- |
| shots | 100 | Distinct planned clips |
| retakes | 20 | Extra billed attempts, including rejected takes |
| takesWithReference | 50 | All attempts that use video input, including retakes |
| referenceSeconds | 5 | Length of one input video on each referenced attempt |
| secondsPerTake | 10 | Output duration for every attempt |
| budgetUSD | 40 | Review threshold, not an automatic spending limit |

You now have 120 attempts, 1,200 output seconds and 250 reference seconds. Reusing a file across 50 jobs still counts as 50 inputs for input-based billing.

| Published offer | Quantity × rate | Total | Remaining |
| --- | ---: | ---: | ---: |
| [#49 · HappyWan · 480p–1080p · Video ref](https://framehush.com/models/happywan#offer-49-720p-base) | 1,200 × $0.03 | $36.00 | $4.00 |
| [#65 · HappyWan · 480p–1080p · Video ref](https://framehush.com/models/happywan#offer-65-720p-base) | 1,450 × $0.03 | $43.50 | −$3.50 |
| [#63 · HappyWan · 480p–720p · Video ref](https://framehush.com/models/happywan#offer-63-720p-base) | 120 × $0.65 | $78.00 | −$38.00 |

## Test the calculation before using it

- Change the number of referenced attempts to zero. The first two totals should both be $36 at these prices.
- Restore 50 references and change the output to 20 seconds. The totals become $72 for #49, $79.50 for #65 and $78 for #63. The flat rate now beats #65.
- Try 121 referenced attempts on a 120-attempt plan. Reject the input. A reference count cannot exceed the number of attempts in this one-reference-per-take worksheet.

The common range here is 10–20 seconds at 720p. Longer, shorter and mixed-length batches need separate checks. For mixed reference lengths, sum the measured durations across jobs. A flat-rate option can also have different frame controls. Confirm the creative requirements before choosing by price.

## Move from a budget to a controlled render queue

Keep paid submission in a separate workflow. Read the [full API guide](https://framehush.com/docs/video-api) for request fields, file handling and task states.

| Stage | Action | Stop condition |
| --- | --- | --- |
| Access | Use the n8n credential store. List models with GET `/v1/models`. | The exact ID is missing. A Studio number alone is insufficient. |
| Quote | Check capabilities and POST `/v1/video-studio/estimate` for a real job, including measured video inputs where required. | The estimate is unavailable, the settings changed or the approved budget would be exceeded. |
| Approve | Review a single pilot, record its cost and confirm the remaining allowance. | No approval or no usable pilot. |
| Queue | Keep one persistent record for each shot and revision. Claim it once before a paid POST to `/v1/videos`. Store the returned task ID immediately. | If submission times out, reconcile with task history before any retry. |
| Poll | Use a Wait node before reading GET `/v1/videos/{task_id}`. Keep the same ID while work or verification is pending. | On failure, log the reason. On completion, retrieve the artifact. Cap polling and send long waits to review. |
| Review | Record the net charge and whether the editor kept the output. | A successful file can still be a rejected take. |

For a worker restart, try a saved task ID first. One double submission per product can cost more than all the planned retakes.

[Check the 10-second #49 preset](https://framehush.com/video-studio?model=49&resolution=720p&seconds=10&utm_source=github&utm_medium=guide&utm_campaign=dev_workflows&utm_content=n8n_batch) · [Compare reference costs](reference-video-api-cost.md) · [Plan an actual product shoot](ecommerce-video-variants.md)

The preset sets the output. Attach footage yourself if needed. Studio and account estimates take precedence over this dated example.
