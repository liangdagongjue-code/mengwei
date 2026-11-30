# Independent replication with the Art Institute of Chicago collection

## Frozen cohort and data acquisition

The main Cleveland cohort included artworks used in the pilot. For the independent replication, we drew four separate groups of artworks from the Art Institute of Chicago and estimated model differences and output coverage using the same digital cropping and masking protocol. Statistics for the artworks from the two museums were kept separate. [Main Cleveland experiment](NATIVE_MAIN.md)

The frozen protocol was committed at 2026-11-21 01:37:04 UTC as `2cbad0279167abd2d4ad2e69d885bf155b234b74`. The SHA-256 of the museum export package was `632d9b8796015c577ca54120a5466a8cd916ad24ff522b2650a9ef29573f7892`. Candidate ordering was completed at 01:41:26 UTC. The `candidate-order.json` SHA-256 was `09f5e80dafe9e3154ba11a32e4128fd8cbebbceb2b7c01c77d1a712a43e67ac3`. Within each group, we audited rights, identity, dimensions, and availability in the order fixed by SHA-256. Each group retained works by 15 distinct identifiable primary artists. [Museum data archive](https://github.com/art-institute-of-chicago/api-data) · [Frozen protocol](INNOVATION.md#pr-13-复审后的核查与复现实验)

| Medium and support | Frozen candidates | Primary artists among candidates | Images acquired |
| --- | ---: | ---: | ---: |
| Oil on canvas | 801 | 456 | 15 |
| Oil on wood | 236 | 171 | 15 |
| Watercolor on paper | 97 | 43 | 15 |
| Ink on paper | 35 | 33 | 15 |

The server received HTTP 403 from the museum's metadata endpoint, so we stopped using that route. We then retrieved records sequentially from the public API on the local machine, leaving at least 1 second between requests. After verification, we transferred the materials to the server data disk. From 01:44:57–01:50:01 UTC, we reviewed 84 candidates and included 60. We skipped 12 candidates because their artists were already represented in the same group. For another 11, requests for the 1686 rendition were redirected by the museum to the 843 rendition of the same image. We recorded the status and location and skipped them. The remaining 1 download failed the dimension requirement. Before acquiring each image, we verified the museum's public-domain flag, primary image ID, and medium. The artwork manifest SHA-256 was `ab5f15957cfbf9c9d61398dbe354715e93533a9659d56aaeac87d2504c992ae1`, and the object-by-object audit log SHA-256 was `f9ef9fada0f04b1643d747ca74a46c75c5e58cc7ceb4582ef77c76a70fda68fa`. [Open image policy](https://www.artic.edu/open-access/open-access-images) · [Image sizes and download guide](https://api.artic.edu/docs/#image-sizes)

All 60 images were 1686-pixel-wide museum JPEGs. We took an unresized 512×512 crop directly from each image, using the same group number and rank to generate crop positions and mask seeds. Each artwork had three mask families and two area levels. Cleveland used the museum's full-size rendition. Pixel spacing, compression, collection composition, and coverage may differ between the museums.

The museum records watercolor `aic-114337` as painted directly on paper, with the paper mounted on card. The frozen medium screen accepted that description, while the earlier collection audit used stricter language for composite supports. We retained the frozen sample here and report a separate exploratory analysis excluding this artwork. [Museum object record](https://api.artic.edu/api/v1/artworks/114337) · [Collection screening details](CC0_AVAILABILITY.md)

We recalculated the candidate order offline on the server. It matched the frozen order, and we checked the object-by-object logs to confirm the first 15 eligible objects in each group. The frozen plan used 360 conditions, with SHA-256 `5cb6c301a0469e2f5ecf7cc0d99c9b949fd105cea6a188037d748167f4c875af`. Comparing masks rank by rank confirmed that the two museums used masks with identical SHA-256 hashes. Neither the museum source images nor the crops shared any SHA-256 hashes across museums.

## Output availability and primary comparison

For each of the four models, we planned 360 conditions using the shared expanded inputs. SDXL, LaMa, and MAT each completed 360/360. With the PowerPaint safety checker enabled, 350/360 outputs were saved. All 10 blocks had two failure records with the same seed and involved 6 artworks. The table retains all planned cases in the denominators.

| Medium and support | Scorable PowerPaint conditions | Availability | Artworks with all six conditions |
| --- | ---: | ---: | ---: |
| Oil on canvas | 87 / 90 | 96.7% | 13 / 15 |
| Oil on wood | 86 / 90 | 95.6% | 12 / 15 |
| Watercolor on paper | 90 / 90 | 100% | 15 / 15 |
| Ink on paper | 87 / 90 | 96.7% | 14 / 15 |
| Total | 350 / 360 | 97.2% | 54 / 60 |

The four models shared 350 available conditions. For 54 artworks, all six conditions were available, so 324 conditions contributed to the artwork-level means below. The original-hole MAE ranking matched Cleveland. All five metrics for the four models used the same reference and scoring region. [Scoring definitions](NATIVE_MAIN.md#样本与评分)

| Model | Original-hole MAE | Local LPIPS | Mean per-pixel CIEDE2000 | CIEDE2000 of mean Lab | Local DISTS |
| --- | ---: | ---: | ---: | ---: | ---: |
| LaMa | 0.0387 | 0.0685 | 4.1787 | 0.9272 | 0.0570 |
| MAT | 0.0421 | 0.0773 | 4.4747 | 0.9173 | 0.0595 |
| PowerPaint v1 | 0.0650 | 0.1482 | 6.9000 | 3.1668 | 0.1234 |
| SDXL | 0.2709 | 0.4181 | 28.2618 | 26.4494 | 0.2906 |

We paired results by artwork and condition. We resampled artworks 10,000 times to obtain unadjusted 95% percentile intervals. Both overall difference intervals for MAT versus LaMa lay within the prespecified practical margins of 0.01 MAE and 0.02 LPIPS.

| Model minus LaMa | Artworks with complete conditions | MAE difference [95% CI] | Local LPIPS difference [95% CI] |
| --- | ---: | ---: | ---: |
| MAT | 60 | +0.0032 [0.0023, 0.0041] | +0.0088 [0.0066, 0.0110] |
| PowerPaint v1 | 54 | +0.0263 [0.0221, 0.0310] | +0.0797 [0.0625, 0.0990] |
| SDXL | 60 | +0.2480 [0.2035, 0.2956] | +0.3695 [0.3304, 0.4104] |

| Group | MAT minus LaMa MAE | PowerPaint minus LaMa MAE | SDXL minus LaMa MAE |
| --- | ---: | ---: | ---: |
| Oil on canvas | +0.0023 [0.0012, 0.0035] | +0.0215 [0.0165, 0.0274] | +0.2286 [0.1638, 0.3032] |
| Oil on wood | +0.0035 [0.0018, 0.0058] | +0.0318 [0.0238, 0.0409] | +0.3447 [0.2554, 0.4367] |
| Watercolor on paper | +0.0022 [0.0010, 0.0036] | +0.0312 [0.0220, 0.0422] | +0.2059 [0.1290, 0.2944] |
| Ink on paper | +0.0045 [0.0023, 0.0071] | +0.0210 [0.0134, 0.0295] | +0.2129 [0.1185, 0.3211] |

The MAT and SDXL paired comparisons each used 15 artworks per group. The PowerPaint paired comparisons used 13, 12, 15, and 14 artworks, respectively. The SDXL minus LaMa MAE difference was positive in all four groups. The contrast in this difference between watercolors and oils on canvas was −0.1303 [−0.2562, −0.0039] in Cleveland and −0.0228 [−0.1303, 0.0877] in Chicago. The between-group interval for Chicago included zero. Group membership was also associated with artwork subject, period, and imaging characteristics.

| Procedural condition | Common artworks | LaMa MAE | MAT MAE | PowerPaint MAE | SDXL MAE |
| --- | ---: | ---: | ---: | ---: | ---: |
| Crack 1% | 58 | 0.0302 | 0.0314 | 0.0514 | 0.3003 |
| Crack 5% | 58 | 0.0377 | 0.0417 | 0.0711 | 0.2670 |
| Small flaking 1% | 58 | 0.0312 | 0.0315 | 0.0500 | 0.2864 |
| Small flaking 5% | 58 | 0.0362 | 0.0391 | 0.0620 | 0.2823 |
| Contiguous loss 1% | 58 | 0.0404 | 0.0431 | 0.0628 | 0.2694 |
| Contiguous loss 5% | 60 | 0.0477 | 0.0558 | 0.0956 | 0.2954 |

## Sensitivity analyses and run verification

When LaMa and MAT received the original masks as input, MAE over the 54 complete artworks was 0.0325 for LaMa, 0.0334 for MAT, 0.0650 for PowerPaint, and 0.2709 for SDXL. In each paired comparison over all 60 artworks, expanded masks increased MAE relative to the original masks by 0.0058 [0.0047, 0.0070] for LaMa and 0.0081 [0.0066, 0.0097] for MAT. After we excluded the card-mounted artwork `aic-114337`, the overall MAE differences for the three candidate models versus LaMa were +0.0031, +0.0265, and +0.2480, using 59, 53, and 59 artworks, respectively. The MAE ranking held in both sensitivity analyses.

The inference window on the RTX 3090 ran from 2026-11-21 01:54:35.368 to 02:21:14.699 UTC. All 1,440 primary comparison conditions and 720 original-mask sensitivity conditions were run. We verified 2,150 outputs and 10 safety blocks. We recalculated original-hole MAE for each image, confirmed that input plans, masks, and output hashes matched, and verified that pixels outside the original holes were identical in each image. All nine regression tests for mask alignment and prefill passed.

Source materials are under `data/aic-replication-20261121/` in the project directory on the server data disk, including the frozen snapshot, candidate order, images, object-by-object verification logs, and artwork manifest. Model outputs and scores are in `runs/aic-replication-20261121/`, and run logs are in `logs/aic-replication-20261121/`.

| Summary file (relative to the run directory) | SHA-256 |
| --- | --- |
| `diagnostics/aic-summary.json` | `e0f6189a59731a47227aa4b96da8aec32cfd2c47bd92fd365e70e48f203394d0` |
| `diagnostics/mounted-paper-check.json` | `b53b82d5b3a94d26e39abe8cd3dd371a220a527b1015de045bf099b86c17e48f` |
