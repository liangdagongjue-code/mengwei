# Cleveland Full-Cohort Original-Mask Input Comparison

## Sample and Comparison

The earlier native-scale pilot of 16 works found that when the 512-pixel diffusion pipelines downsampled binary masks to the latent grid, 1% cracks and small flakes could leave more than half of the original-hole pixels uncovered. This comparison extends to the 60 works of the main Cleveland cohort, using the same six procedural damage conditions and the same original holes. At 2026-11-21 04:54:35 UTC, the protocol was committed as `f2c6a327ad81186906cfffe0c16ead83dcbbf8b0` before the run. The frozen source plan's SHA-256 is `c2bc7621d3ae660f2336f2b9edba206a2e73838035c5dcd092878e9a8a3128d0`. [Pilot diagnostics](LATENT_ALIGNMENT.md) · [Frozen protocol](INNOVATION.md#pr-15-复审后的全量原掩码输入对照)

The new group used the original hole alone as the model's inpainting mask, with RGB set to zero in that region. The paired reference was the archived shared-expansion group, which masked every 8×8 grid cell intersecting the original hole. Both groups composited and scored within the original hole and kept 512, strength 1.0, CFG 7.5, 25 requested steps, fixed weights, prompt, scheduler, and seed 2026. PowerPaint safety checks were enabled in both groups, and same-seed repeats were used to rule out sporadic interruptions.

Missed coverage was calculated by downsampling the binary input mask and mapping it back to the original grid. The denominator is all original-hole pixels in each damage condition, regardless of whether the model produced an output. Within each model, the difference is shared expansion minus original input. The overall analysis includes works with all six conditions paired, weights them equally within each work, and resamples by work 10,000 times for unadjusted 95% intervals. Condition-level analyses can use the works paired for that condition. The input change affects both latent conditioning coverage and visible context, so error changes reflect the overall input protocol.

## More Than Half of Fine Cracks and Small Flakes Remained Uncovered

Each damage type used 15 distinct masks, repeated by position in the four groups, for 60 planned conditions. After nearest-neighbor downsampling of the original masks, 1% cracks and small flakes had missed coverage of 59.54% and 52.93%, respectively. After expansion, no original-hole pixels were missed in any of the six conditions. The ratio of expanded area to original-hole area reflects how much context was hidden from the model.

| Damage condition | Missed coverage with original input | Expanded input area / original-hole area |
| --- | ---: | ---: |
| Crack 1% | 59.54% | 2.649 |
| Crack 5% | 22.46% | 1.566 |
| Small flake 1% | 52.93% | 2.870 |
| Small flake 5% | 25.01% | 1.725 |
| Contiguous loss 1% | 13.85% | 1.371 |
| Contiguous loss 5% | 6.63% | 1.164 |

## PowerPaint Error Decreased Along With Output Availability

The original-mask group produced 300/360 (83.3%) scorable PowerPaint outputs. The shared-expansion group produced 281/360 (78.1%), a difference of 19 outputs. Both groups produced outputs in 275 conditions. Outputs were available in 25 conditions only in the original-mask group and in 6 only in the expanded group, and were blocked in both groups in 54 conditions. The overall error comparison used the 40 works, covering 240 conditions, that were complete in both groups. Their MAE decreased from 0.1055 to 0.0583, with a paired within-work difference of −0.0471 [−0.0589, −0.0360]. All results used outputs obtained with safety checks enabled.

| Model | Available original-mask conditions | Available expanded-mask conditions | Complete works with original masks | Complete works with expanded masks | Complete works in both groups |
| --- | ---: | ---: | ---: | ---: | ---: |
| SDXL | 360/360 | 360/360 | 60/60 | 60/60 | 60/60 |
| PowerPaint v1 | 300/360 | 281/360 | 44/60 | 41/60 | 40/60 |

| PowerPaint group | Available original-mask conditions | Available expanded-mask conditions |
| --- | ---: | ---: |
| Oil on canvas | 64/90 | 55/90 |
| Oil on wood | 70/90 | 64/90 |
| Watercolor on paper | 79/90 | 78/90 |
| Ink on paper | 87/90 | 84/90 |

## SDXL Had a Small Overall Difference With Varying Directions Across Conditions

SDXL had paired results for all 60 works across 360 conditions. The shared-expansion group's overall MAE was 0.0008 higher than that of the original-mask group, with an interval that crossed zero. For 1% cracks and flakes, MAE decreased by 0.0704 and 0.0652, respectively. Mean MAE increased for 5% flakes and for contiguous loss at both area levels. PowerPaint improved most for 1% cracks and flakes, while the paired mean increased for 5% cracks and 5% contiguous loss.

| Damage condition | SDXL paired works | SDXL MAE difference [95% CI] | PowerPaint paired works | PowerPaint MAE difference [95% CI] |
| --- | ---: | ---: | ---: | ---: |
| Crack 1% | 60 | −0.0704 [−0.0878, −0.0540] | 45 | −0.1494 [−0.1853, −0.1143] |
| Crack 5% | 60 | −0.0034 [−0.0257, 0.0201] | 46 | +0.0164 [0.0055, 0.0297] |
| Small flake 1% | 60 | −0.0652 [−0.0811, −0.0507] | 47 | −0.1707 [−0.2015, −0.1409] |
| Small flake 5% | 60 | +0.0594 [0.0459, 0.0737] | 45 | +0.0082 [−0.0003, 0.0175] |
| Contiguous loss 1% | 60 | +0.0269 [0.0024, 0.0533] | 46 | −0.0016 [−0.0048, 0.0012] |
| Contiguous loss 5% | 60 | +0.0574 [0.0388, 0.0770] | 46 | +0.0206 [0.0067, 0.0385] |

The table below uses only works with all six conditions available in both groups. Differences are expanded minus original mask and are calculated from unrounded within-work values.

| Metric | SDXL original → expanded, 60 works | SDXL difference [95% CI] | PowerPaint original → expanded, 40 works | PowerPaint difference [95% CI] |
| --- | ---: | ---: | ---: | ---: |
| Original-hole MAE | 0.3007 → 0.3015 | +0.0008 [−0.0081, 0.0101] | 0.1055 → 0.0583 | −0.0471 [−0.0589, −0.0360] |
| Local LPIPS | 0.4885 → 0.4920 | +0.0035 [−0.0030, 0.0101] | 0.2139 → 0.1714 | −0.0425 [−0.0593, −0.0248] |
| Mean per-pixel CIEDE2000 | 31.2788 → 31.3677 | +0.0889 [−0.9315, 1.1786] | 11.0931 → 6.3145 | −4.7786 [−5.8002, −3.8261] |
| CIEDE2000 between mean Lab colors | 30.3659 → 30.0251 | −0.3409 [−1.3855, 0.7605] | 8.5506 → 3.5543 | −4.9963 [−6.0864, −3.9571] |
| Local DISTS | 0.3365 → 0.3438 | +0.0074 [0.0041, 0.0107] | 0.1650 → 0.1430 | −0.0220 [−0.0340, −0.0096] |

## Run and Outputs

The original-mask group ran from a clean checkout of `a1743606efbf0fc97739db356eb073c84189bcdc` on an RTX 3090. From 2026-11-21 04:57:20.337 to 05:20:15.988 UTC, 720 planned conditions were run, verifying 660 outputs and 60 PowerPaint safety blocks. Scores, outputs, input hashes, and pixels outside the original hole were verified per image. Both models had matching Python source digests, and their run sidecars were recorded before their respective inference runs. [Provenance fields and reproduction commands](RUN_PROVENANCE.md)

The project's `runs/native-aperture-20261121/` directory on the server data disk holds the frozen plan, run records, per-image scores, and outputs. Logs are in `logs/native-aperture-20261121/`. The SHA-256 of `diagnostics/aperture-summary.json` is `fea81e7c7b9bf53c9c898a3d9111d50f8f29f32ca86ab52929ffd0c700a4a119`. It contains results by condition and medium, paired sample sizes, and intervals for both groups.
