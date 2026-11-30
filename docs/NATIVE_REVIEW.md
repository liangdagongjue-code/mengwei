# Review of the Cleveland native-scale experiment

The review protocol was committed as `2cbad0279167abd2d4ad2e69d885bf155b234b74` (2026-11-21 01:37:04 UTC). It reused the 60 paintings, 360 conditions, and original scoring holes from the main native-scale experiment. The prespecified settings for the primary comparison and the denominator for scorable PowerPaint outputs are given in the original report. [Frozen protocol](INNOVATION.md#pr-13-复审后的核查与复现实验) · [Main native-scale results](NATIVE_MAIN.md)

## SDXL sample audit

We sorted the 360 case IDs and used NumPy PCG64 with seed 20261121 to draw 12 conditions without replacement. The sample covered 11 artworks and included 1 oil-on-canvas condition, 3 oil-on-wood conditions, 6 watercolor-on-paper conditions, and 2 ink-on-paper conditions. The three comparison columns show the frozen original, LaMa with the shared expanded input, and SDXL with the main settings and the same input. The bounding box of the original hole is recorded in the verification JSON. For each image, we recalculated MAE inside the hole, checked the input, mask, and output hashes, and confirmed that pixels outside the hole were identical. The table describes visible differences to verify the saved outputs.

| Sample order and case | Details of the SDXL output |
| --- | --- |
| 01 `watercolor_paper_12_loss_05` | Near a dark brush line, the fill produces geometric structures with straight edges, triangles, and several horizontal bands. The original shows pale paper texture and a dark line. The light area in the LaMa output more closely matches the surroundings |
| 02 `oil_canvas_06_crack_05` | A conspicuous bright, jagged band of alternating white and blue appears on the dark brown ground, with spaced patches of color inside it |
| 03 `oil_wood_12_crack_01` | Thin gray-brown and pale beige bands follow the mask, cutting across a continuous green-gray area |
| 04 `ink_paper_03_loss_01` | Pale gray, low-texture patches appear on the warm brown paper ground, with subtle horizontal layering |
| 05 `watercolor_paper_02_flake_05` | Dark gray and brown-black patches appear in the pale blue and beige washes, some with sharp horizontal boundaries between colors |
| 06 `watercolor_paper_08_flake_05` | Discrete pale yellow, off-white, and gray-brown patches appear on the visibly grainy blue-black background, replacing the original grain |
| 07 `oil_wood_02_flake_01` | Small patches of milky white, gray, and pale pink with distinct boundaries appear in a smooth, dark green-brown area |
| 08 `oil_wood_07_crack_01` | A long, narrow off-white band with bends appears on the completely black original crop. Both the original and the LaMa output appear black in this contact sheet |
| 09 `ink_paper_00_loss_05` | A gray-purple, low-texture patch with soft shadows appears in a regularly patterned pale ground |
| 10 `watercolor_paper_12_crack_01` | Some pale crack bands are inconspicuous in the off-white area. A thin purple-gray line appears at a crossing with a brown brushstroke |
| 11 `watercolor_paper_00_loss_05` | A gray-brown block interrupts the boundary between yellow-green and dark olive areas, with a blurred grid-like shadow inside the block |
| 12 `watercolor_paper_11_flake_05` | Blue-black and gray-green patches appear in the pink and beige image, with straight dividing lines within some patches |

These cases include lighter and darker completions, texture loss, interrupted color regions, and local geometric structures. Some structures are visible only inside the original hole, which gives insufficient evidence to identify them as particular objects. The contact sheet was sampled by condition. It supports no inference about frequency, naturalness, or human ratings.

We reloaded the main SDXL pipeline on the same RTX 3090, using Diffusers 0.35.2 and pinned checkpoint `115134f363124c53c7d878647567d04daf26e41e`, and confirmed the nine-channel UNet, Euler scheduler, and checkpoint AutoencoderKL. The server's FP16 VAE file SHA-256 `4ad62825e5c8b31eefb77355ba6693785619bf7d669d9b1a6fd9f19dec6d65b3` matched the upstream LFS object. The original configuration was `force_upcast=false`. We reran sampled cases 01 and 02 with the same seeds, confirmed that the expanded holes masked the original pixels, and verified that the final outputs were pixel-identical to the archived copies. The interpretation of these errors is limited to the tested 512-pixel configuration. [Pinned model card](https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/blob/115134f363124c53c7d878647567d04daf26e41e/README.md) · [Upstream VAE weight metadata](https://huggingface.co/api/models/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/tree/115134f363124c53c7d878647567d04daf26e41e/vae)

Among the 60 frozen original crops checked individually, *The Trinity* was the only crop with constant RGB throughout. All three channels were zero. We recropped it from the verified full-size museum TIFF at `(5145, 503)` and obtained an exact pixel match. The painting was retained under the frozen plan. In an exploratory analysis excluding this painting, the SDXL versus LaMa MAE differences were +0.2597 [0.2137, 0.3065] for the main settings and +0.0776 [0.0704, 0.0852] for the annular setting, over 59 paintings each. The direction was the same as in the full sample.

## The SDXL annular mean-color fill narrows the gap

For the same 360 conditions, we reused the inference masks, weights, prompts, and seed 2026. The new configuration used strength 0.99, CFG 8, and 20 requested steps (Diffusers 0.35.2 executed 19 effective steps). For each image, we filled the expanded hole with a single mean RGB value taken from the 8-pixel annulus outside it. All models in the table were averaged over the same 60 paintings and six conditions. Differences are the annular setting minus the main setting. The settings and the prefill changed simultaneously.

| Metric | SDXL main settings | SDXL annular mean-color fill | Difference [95% CI] |
| --- | ---: | ---: | ---: |
| Original-hole MAE | 0.3015 | 0.1114 | −0.1901 [−0.2354, −0.1460] |
| Local LPIPS | 0.4920 | 0.3816 | −0.1104 [−0.1348, −0.0856] |
| Mean per-pixel CIEDE2000 | 31.3677 | 12.9671 | −18.4006 [−22.6573, −14.2282] |
| CIEDE2000 of mean Lab | 30.0251 | 8.5715 | −21.4536 [−25.6475, −17.2692] |
| Local DISTS | 0.3438 | 0.3209 | −0.0229 [−0.0336, −0.0119] |

The annular setting's original-hole MAE exceeded LaMa by 0.0789 [0.0714, 0.0870] and MAT by 0.0767 [0.0691, 0.0850]. Its local LPIPS differences against the two models were +0.3153 [0.2923, 0.3397] and +0.3052 [0.2812, 0.3302], respectively. The MAE differences against LaMa for oil on canvas, oil on wood, watercolor on paper, and ink on paper were +0.0763, +0.0790, +0.0834, and +0.0771, respectively, with 15 paintings in each group. The lower confidence bound in each of the four groups exceeded the prespecified practical MAE margin of 0.01.

## PowerPaint safety blocks

Safety blocks were recorded on both the first run and the same-seed retry for 79 of the 360 planned conditions (21.9%). The second run used the same seeds, inputs, and settings to check for intermittent failures and did not form a second random sample. The table uses all frozen planned conditions and artworks as denominators.

| Medium and support | Scorable conditions | Availability | Artworks with blocks | Artworks with all six conditions |
| --- | ---: | ---: | ---: | ---: |
| Oil on canvas | 55 / 90 | 61.1% | 7 / 15 | 8 / 15 |
| Oil on wood | 64 / 90 | 71.1% | 7 / 15 | 8 / 15 |
| Watercolor on paper | 78 / 90 | 86.7% | 3 / 15 | 12 / 15 |
| Ink on paper | 84 / 90 | 93.3% | 2 / 15 | 13 / 15 |
| Total | 281 / 360 | 78.1% | 19 / 60 | 41 / 60 |

We checked the museum's object pages, descriptions, and image alternative text for all 19 artworks. By their main subject, 12 paintings centered on people (58 blocks), 3 on animals (6), and 4 on landscapes, plants, or Chinese mountain-and-water landscapes (15). The human-figure category included portraits and narrative paintings. Woodland streams, harbors, and bamboo and rocks also appeared among the works with blocks. The catalog description of *The Trinity* mentions religious figures. The frozen crop from this painting was completely black, and all six conditions were blocked. These counts describe catalog information for the blocked artworks. The subject of a crop or of the model-generated content can differ from that of the whole painting. The counts do not explain individual decisions by the checker. [*Elizabeth Beltzhoover Mason*](https://www.clevelandart.org/art/1921.428) · [*Wood Interior*](https://www.clevelandart.org/art/1926.488) · [*Gray Day on the Bay*](https://www.clevelandart.org/art/1957.423) · [*Bamboo, Rock, and Tall Tree*](https://www.clevelandart.org/art/1978.65) · [*The Trinity*](https://www.clevelandart.org/art/1996.26)

We replayed the original 79 blocked conditions individually with the same settings and seeds and the checker disabled for that run only. All 79 conditions produced outputs in one run. The two sensitivity denominators were the subset of 19 paintings with 79 originally blocked conditions, and the complete cohort formed by combining the 281 previously accepted outputs with the 79 replay outputs, yielding 60 paintings. For the originally blocked subset, we first averaged the available replayed conditions within each painting and then weighted the affected paintings equally. For other complete paintings, we averaged all six conditions.

| PowerPaint and LaMa comparison on matched cases | Artworks | Conditions | PowerPaint MAE | PowerPaint − LaMa MAE [95% CI] | Local LPIPS difference [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| Main experiment with the checker enabled, comparing artworks with all six conditions | 41 | 246 | 0.0581 | +0.0266 [0.0203, 0.0337] | +0.1053 [0.0800, 0.1333] |
| Replay of originally blocked conditions only | 19 | 79 | 0.0714 | +0.0369 [0.0190, 0.0583] | +0.1263 [0.0714, 0.1898] |
| Originally accepted and replayed conditions combined | 60 | 360 | 0.0604 | +0.0279 [0.0211, 0.0357] | +0.1032 [0.0820, 0.1257] |

MAE in the combined cohort was 0.0325 for LaMa, 0.0347 for MAT, 0.0604 for PowerPaint, and 0.3015 for SDXL with the main settings. These results show that the MAE ranking under the tested settings held when the missing outputs were added. The main table retains the 41 complete artworks evaluated with the checker enabled and each model's own paired denominator. The combined cohort includes both checker states, with data for the originally accepted conditions available only for the enabled state.

## Outputs and verification

The new inference window ran from 2026-11-21 01:40:13.166 to 01:53:15.824 UTC. Both sets of per-image checks, MAE recalculations, checks of pixels outside the holes, and identity checks for the 79 replays passed. Contact sheets, scores, summaries, and logs are in `runs/native-review-20261121/` and `logs/native-review-20261121/` under the project directory on the server data disk.

| Verification file (relative to the run directory) | SHA-256 |
| --- | --- |
| `diagnostics/contact-audit.json` | `50dc68a8db91d8edd281458237aee8366d16bcc7729de8791ac857c27653c07a` |
| `diagnostics/native-review-summary.json` | `b0d00c0866aff93d8503097ea5528d7c44747ef89ff2f3d84f3449c796499d69` |
| `diagnostics/uniform-crop-check.json` | `492a154dd2c785bf312ab8925f7a7c1e3922d931e0c009804e42199d72ec5fe3` |
