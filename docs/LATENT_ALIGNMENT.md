# Latent-Space Mask Diagnostics and Corrected Reruns

This report documents the grid-alignment experiments using the SDXL settings in effect at the time (strength 1.0, CFG 7.5, 25 steps). When citing SDXL results, report the same-resolution comparison under the model-card settings alongside them. [Sensitivity to official inference settings](OFFICIAL_INFERENCE.md)

## Coverage Diagnostics for Earlier Outputs

We checked the pinned implementations of SDXL Inpainting and PowerPaint. Both pipelines downsample the image-space mask to latent space using nearest-neighbor interpolation. For 512 inference, geometric replay is equivalent to sampling every 8 pixels from the upper-left corner of the original mask and expanding each sample back into a square. The 1024 sensitivity condition first upsamples the mask, corresponding on the 512 scoring grid to a stride of 4. The diagnostics used 796 earlier outputs, the reference images, and the original scoring masks. Both the covered and missed regions are subsets of the original hole. Luminance is a weighted value calculated from 0–1 sRGB using Rec.709, and MAE is the pixel mean for normalized RGB. The tables pool pixels from the relevant subset across successfully saved outputs. The diagnostics JSON records regional pixel counts, luminance, MAE, and near-black proportions for each output. [Pinned SDXL source](https://github.com/huggingface/diffusers/blob/v0.35.2/src/diffusers/pipelines/stable_diffusion_xl/pipeline_stable_diffusion_xl_inpaint.py) · [Pinned PowerPaint source](https://github.com/open-mmlab/PowerPaint/blob/5b4c3d52291709fcec2a1870d987da693fd3549c/powerpaint/pipelines/pipeline_PowerPaint.py)

| Initial and resolution comparisons | Output count | Missed coverage | MAE in covered region | MAE in missed region | Luminance in missed region, reference → output |
| --- | ---: | ---: | ---: | ---: | ---: |
| LaMa initial, same-coordinate comparison | 60 | 7.19% | 0.0756 | 0.0377 | 0.5223 → 0.5169 |
| SDXL initial | 240 | 7.19% | 0.2385 | 0.2162 | 0.5223 → 0.5371 |
| SDXL 1024 | 60 | 3.12% | 0.2145 | 0.1826 | 0.5226 → 0.5709 |
| SDXL 512 empty prompt | 60 | 7.19% | 0.2226 | 0.1783 | 0.5223 → 0.5391 |

| Native-scale model and condition | Output count | Missed coverage | MAE in covered region | MAE in missed region | Luminance in missed region, reference → output |
| --- | ---: | ---: | ---: | ---: | ---: |
| SDXL crack 1% | 16 | 55.96% | 0.3886 | 0.3945 | 0.4297 → 0.6003 |
| SDXL crack 5% | 16 | 25.20% | 0.3449 | 0.3360 | 0.4499 → 0.5454 |
| SDXL flake 1% | 16 | 53.14% | 0.3540 | 0.3431 | 0.4629 → 0.5667 |
| SDXL flake 5% | 16 | 25.43% | 0.2228 | 0.2237 | 0.4532 → 0.5542 |
| SDXL contiguous loss 1% | 16 | 14.05% | 0.2570 | 0.2643 | 0.4751 → 0.5609 |
| SDXL contiguous loss 5% | 16 | 6.39% | 0.2136 | 0.2189 | 0.4493 → 0.5506 |
| PowerPaint crack 1% | 15 | 56.29% | 0.1674 | 0.1834 | 0.4094 → 0.5107 |
| PowerPaint crack 5% | 14 | 24.67% | 0.0503 | 0.0498 | 0.4258 → 0.3956 |
| PowerPaint flake 1% | 16 | 53.14% | 0.2057 | 0.2047 | 0.4629 → 0.4854 |
| PowerPaint flake 5% | 15 | 25.36% | 0.0487 | 0.0495 | 0.4299 → 0.3974 |
| PowerPaint contiguous loss 1% | 14 | 14.29% | 0.0531 | 0.0604 | 0.4539 → 0.4322 |
| PowerPaint contiguous loss 5% | 14 | 6.40% | 0.0490 | 0.0497 | 0.4721 → 0.4431 |

Missed coverage varied by geometry and size. For 1% cracks and flakes, more than half of the original hole pixels were missed. Across the six native-scale SDXL conditions, the missed regions were on average brighter than the corresponding reference regions. In the initial SDXL outputs, the near-black proportion was 0.42% in the missed region and 0.41% in the covered region (near-black means luminance no greater than 0.05). The highest near-black proportion in the missed region across the six native-scale PowerPaint conditions was 1.44%. The diagnostics JSON also contains LaMa/MAT data analyzed at the same coordinates. Both UNet configurations on the server use 9 input channels. Missed cells reflect gaps in the conditioning mask. The coverage map cannot directly show whether the generated pixels retained their input values. The observed luminance and regional MAE do not support residual black prefill as the main cause of high error. The missed cells themselves altered the intended repainting conditions, so we corrected the mask geometry and measured whether model differences changed.

## Corrected Main Comparison and Shared Input

The protocol was frozen before inference (commit `be32fcab8a4f7859bf1b1b02e4e7952620fb5ca2`). The region to be repainted in the model input was expanded to every latent-grid cell intersecting the original hole. For 1024, the full expanded region projected onto the reference grid was occluded before upsampling the RGB image, which prevented hidden reference pixels from contributing to interpolation. The generated image was composited on the 1024 grid using the expanded mask and then downsampled to 512. Final compositing and all scoring used the original hole. The before–after comparison for 1024 thus includes changes in both occlusion and the order of scaling and compositing. Original masks, artworks, crops, and seeds were matched individually to their pre-rerun counterparts. [Frozen protocol](INNOVATION.md#pr-7-潜空间掩码修正方案)

The main comparison used the LaMa/MAT results with their original inputs. For the shared-input comparison, we also reran the corresponding pixel-space models with expanded masks, so the same area was occluded for each model within the comparison. The overall native-scale analysis used artworks with all six conditions complete for all four models. The coverage of the built-in PowerPaint safety checker was reported separately. We evaluated masked MAE, local LPIPS, mean per-pixel CIEDE2000 within the mask, CIEDE2000 between the two images’ respective mean Lab colors within the mask, and local DISTS. Both local perceptual metrics used the original mask bounding box with 8 pixels of context. The grouping followed the protocol fixed before inference.

Using PyTorch nearest-neighbor interpolation on the server, we checked 39 unique masks individually on both the 512 and 1024 grids, for 78 checks. The old coverage maps agreed with the analysis script. After expansion, no original hole cells were missed. The table first calculates the ratio of expanded input area to original hole area per mask, then averages ratios with equal weight within each condition. The 512 stride is 8, and the 1024 stride corresponds to 4 in scoring coordinates.

| Condition | Reference stride 8 | Reference stride 4 |
| --- | ---: | ---: |
| Initial center hole | 1.193 | 1.082 |
| crack 1% | 2.539 | 1.668 |
| crack 5% | 1.594 | 1.262 |
| flake 1% | 2.948 | 1.715 |
| flake 5% | 1.727 | 1.295 |
| contiguous loss 1% | 1.386 | 1.166 |
| contiguous loss 5% | 1.158 | 1.071 |

## Correction Results for the Initial Center Mask

All 60 works were completed. SDXL was first averaged over four seeds within each work. After correction, the overall SDXL MAE rose from 0.2369 to 0.2548, a paired change of +0.0179 [0.0076, 0.0310]. Local LPIPS increased by 0.0261 [0.0195, 0.0329]. With the same expanded region, LaMa MAE and LPIPS increased by 0.0072 [0.0043, 0.0107] and 0.0236 [0.0187, 0.0286], respectively.

All four groups favored LaMa in both the main and shared-input comparisons. Under both input settings, the within-group interval lower bounds for SDXL minus LaMa in MAE and local LPIPS exceeded the prespecified thresholds of 0.01 and 0.02, respectively. For the other three groups, the between-group intervals relative to the oil-on-canvas model difference included zero on both metrics. The table contains 15 works per group. Brackets give the percentile intervals based on 10,000 artwork-level resamples, at 95% confidence.

| Artwork group | Main-comparison MAE difference | Main-comparison LPIPS difference | Shared-input MAE difference | Shared-input LPIPS difference |
| --- | ---: | ---: | ---: | ---: |
| Oil on canvas | +0.2099 [0.1484, 0.2724] | +0.3294 [0.2797, 0.3809] | +0.1942 [0.1333, 0.2571] | +0.2974 [0.2450, 0.3509] |
| Oil on wood support | +0.1817 [0.1377, 0.2328] | +0.2921 [0.2354, 0.3517] | +0.1746 [0.1301, 0.2267] | +0.2638 [0.2063, 0.3260] |
| Watercolor on paper | +0.1588 [0.1014, 0.2231] | +0.2535 [0.2028, 0.3094] | +0.1558 [0.0988, 0.2202] | +0.2400 [0.1873, 0.2981] |
| Ink on paper | +0.1772 [0.1146, 0.2525] | +0.3053 [0.2305, 0.3907] | +0.1742 [0.1113, 0.2504] | +0.2848 [0.2079, 0.3733] |

| Initial center mask, 60 works | Mean per-pixel color difference in the mask | Mean color shift in the mask | Local DISTS |
| --- | ---: | ---: | ---: |
| LaMa original input | 7.70 | 2.79 | 0.1229 |
| LaMa shared input | 8.48 | 3.16 | 0.1333 |
| Corrected SDXL, mean over four seeds | 26.86 | 23.04 | 0.2973 |

Relative to its earlier version, SDXL increased mean per-pixel color difference within the mask by 2.35 [1.16, 3.88], mean color shift by 1.47 [0.28, 2.97], and local DISTS by 0.0142 [0.0084, 0.0203]. With shared inputs, SDXL minus LaMa still yielded a mean color shift difference of +19.88 [16.85, 23.01] and a DISTS difference of +0.1641 [0.1438, 0.1859].

## Single-Seed SDXL Sensitivity Checks

The 1024 and 512 empty-prompt conditions had 60 runs each, paired with the corrected 512 prompted results at seed 2026 and scored on the same set of 512 crops. The 1024 condition changes both the inference size and the mask expansion expressed on the scoring grid. Local LPIPS and DISTS decreased, and the interval for the MAE difference included zero. In the 512 empty-prompt condition, MAE, LPIPS, and DISTS all decreased.

| Corrected SDXL condition | MAE | Local LPIPS | MAE change [95% CI] | LPIPS change [95% CI] | DISTS change [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| 512 prompted, same-seed baseline | 0.2647 | 0.5067 | — | — | — |
| 1024 prompted | 0.2492 | 0.4339 | −0.0156 [−0.0342, 0.0029] | −0.0728 [−0.0858, −0.0602] | −0.0503 [−0.0614, −0.0395] |
| 512 empty prompt | 0.2320 | 0.4446 | −0.0327 [−0.0522, −0.0133] | −0.0620 [−0.0775, −0.0470] | −0.0470 [−0.0605, −0.0333] |

Relative to the same-seed 512 prompted condition, the changes in per-pixel color difference for 1024 and the empty prompt were −2.35 [−4.26, −0.46] and −2.89 [−5.11, −0.64], respectively. The intervals for the differences in mean color shift included zero in both conditions. When paired with LaMa at the same occlusion extent, the MAE for 1024 and the empty prompt remained higher by 0.1728 [0.1387, 0.2097] and 0.1519 [0.1261, 0.1801], respectively. Relative to their own uncorrected outputs at the same seed, MAE increased by 0.0356 [0.0232, 0.0506] and 0.0127 [0.0018, 0.0237], respectively.

## Native-Scale Four-Model Pilot

We retained the frozen cohort of four works in each of four groups. We reused 15 museum full-size files and one museum alternate file, cropping each source image at native pixel scale. LaMa, MAT, and SDXL each had 96/96 results. The earlier and corrected PowerPaint runs had 88/96 and 85/96 results, respectively. The 11 exclusions in the corrected run affected four works. The two versions shared 84 usable conditions, with 12 works complete in all six conditions. The overall four-model analysis for each period used the works complete in that period. The before–after comparisons in the following table paired the same artworks, conditions, and seeds. The intervals are percentile intervals based on 10,000 artwork-level resamples, at 95% confidence.

| Same model before and after correction | Paired conditions | Works with all six conditions | MAE, original → corrected | MAE change [95% CI] | Local LPIPS change [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| SDXL | 96 | 16 | 0.2963 → 0.2730 | −0.0233 [−0.0374, −0.0104] | −0.0104 [−0.0224, 0.0010] |
| PowerPaint | 84 | 12 | 0.0974 → 0.0550 | −0.0424 [−0.0617, −0.0251] | −0.0429 [−0.0682, −0.0182] |

In matched-condition pairs, PowerPaint MAE changes for 1% cracks and 1% flakes were −0.1252 [−0.1931, −0.0614] and −0.1553 [−0.1999, −0.1132], respectively. SDXL MAE also decreased in those two conditions and increased for 5% flakes and 5% contiguous loss. The two diffusion pipelines’ results varied with damage shape and area.

After correction, across the 12 works complete in all six conditions for all four models, overall MAE for PowerPaint and SDXL was higher than LaMa by 0.0269 [0.0198, 0.0346] and 0.2457 [0.1529, 0.3444], respectively. With shared inputs, the differences were 0.0238 [0.0162, 0.0319] and 0.2426 [0.1497, 0.3416], respectively. The mean MAT-minus-LaMa MAE differences under the two input settings were 0.0008 and 0.0027, respectively. Looking at individual conditions under original-mask inputs, MAT had slightly lower mean MAE for 1% cracks and flakes. Under shared inputs, LaMa had lower mean MAE in all six conditions. With either input, differences between LaMa and MAT condition means were below 0.01.

| Corrected procedural condition | Cases common to all four models | LaMa original-input MAE | MAT original-input MAE | PowerPaint MAE | SDXL MAE | LaMa shared-input MAE | MAT shared-input MAE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| crack 1% | 14 | 0.0270 | 0.0252 | 0.0595 | 0.2963 | 0.0320 | 0.0334 |
| crack 5% | 14 | 0.0290 | 0.0305 | 0.0640 | 0.2760 | 0.0323 | 0.0352 |
| flake 1% | 15 | 0.0273 | 0.0252 | 0.0530 | 0.2671 | 0.0322 | 0.0326 |
| flake 5% | 13 | 0.0283 | 0.0298 | 0.0507 | 0.2926 | 0.0314 | 0.0343 |
| contiguous loss 1% | 15 | 0.0347 | 0.0365 | 0.0539 | 0.2635 | 0.0372 | 0.0413 |
| contiguous loss 5% | 14 | 0.0340 | 0.0364 | 0.0544 | 0.2543 | 0.0353 | 0.0388 |

| Corrected main comparison, 12 complete works | Mean per-pixel color difference in the mask | Mean color shift in the mask | Local DISTS |
| --- | ---: | ---: | ---: |
| LaMa | 3.51 | 0.66 | 0.0410 |
| MAT | 3.52 | 0.57 | 0.0457 |
| PowerPaint | 6.28 | 3.73 | 0.1437 |
| SDXL | 27.86 | 26.41 | 0.3422 |

For matched conditions before and after correction, the PowerPaint change in per-pixel color difference was −4.31 [−5.79, −2.93], and the local DISTS change was −0.0262 [−0.0448, −0.0069]. The SDXL change in per-pixel color difference was −2.90 [−4.40, −1.44], and the local DISTS change was +0.0032 [−0.0036, 0.0103]. With shared inputs, PowerPaint and SDXL had local DISTS scores higher than LaMa by 0.0998 [0.0580, 0.1436] and 0.2983 [0.2639, 0.3321], respectively.

Sample sizes were small in each native-scale group, and the safety checker blocked outputs for only a few works. These observations apply to the usable synthetic-damage cases. The summary JSON contains all five full-reference scores and intervals by condition and medium.

## Artifacts

On the RTX 3090, the 864 planned conditions included 552 diffusion conditions and 312 shared-input pixel-model conditions. We saved 853 outputs. We verified each output and its seed, the frozen input hashes, and the one-to-one match between outputs and scores, then recomputed MAE for every output. All 853 outputs matched the reference pixel for pixel outside the original hole. The built-in PowerPaint safety checker blocked all 11 incomplete conditions.

The reruns are stored in six groups in `runs/latent-alignment-20261119/` on the server data disk. The earlier coverage diagnostics, corrected per-output color and DISTS scores, and `alignment-summary.json` are under `diagnostics/` there. The summary SHA-256 is `e7a49b83a9f803e7cdc049ff678bbd8608e57b3ced831dd8935c763d1f8d74cd`. We verified that both historical summaries match the checksums recorded before this run. [Supplementary record for the initial procedural masks](PROCEDURAL_PILOT.md) · [Supplementary record for the additional PR #5 experiments](PILOT_FOLLOWUP.md)
