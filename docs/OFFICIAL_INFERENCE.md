# Sensitivity to Official Inference Settings

## Parameters and Pairing

The protocol was committed separately before inference (`a7bf504dc1fa056a6cbd5946b78a1c243956675f`). SDXL used the same model snapshot, Euler scheduler, painting-restoration prompt, expanded input masks, and original-hole scoring. The comparison used the parameter combination `0.99 / 8.0 / 20` against the previous round's `1.0 / 7.5 / 25`, in the order strength, CFG, and requested steps. Recalculation on the server with the pinned version of Diffusers gave 19 and 25 effective denoising steps, with starting timesteps of 901 and 961. With strength set to 0.99, the entire expanded region was already erased in the input encoded by the VAE. The same seed, 2026, was used for pairing. The two initialization procedures differ in their random-number calls. [Frozen protocol](INNOVATION.md#pr-7-复审后的官方推理设置敏感性方案) · [Pinned model card](https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/blob/115134f363124c53c7d878647567d04daf26e41e/README.md) · [Pinned inference implementation](https://github.com/huggingface/diffusers/blob/v0.35.2/src/diffusers/pipelines/stable_diffusion_xl/pipeline_stable_diffusion_xl_inpaint.py) · [Scheduler configuration](https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/blob/115134f363124c53c7d878647567d04daf26e41e/scheduler/scheduler_config.json)

Each of the 60 works with a center mask was run once at 512 and once at 1024, and the 16 native-scale works were each tested under six conditions at 512. Within each size, only the parameter combination above changed. At 1024, the frozen damaged 512 crop was upscaled and the completed image was resized back to the same scoring coordinates. This comparison also involved changes in mask expansion extent, interpolation, and size conditioning. Overall native-scale estimates weight the six conditions equally within each work. PowerPaint filtering affected the denominator shared across the four models. The pixel-model reference under matched occlusion used independently frozen shared-input results.

Local LPIPS and DISTS were computed on the original mask's bounding box with an 8-pixel border. The brightness shift is the mean difference between the output and the reference in Rec.709-weighted sRGB over the original hole. Values are normalized to 0–1, with a positive shift denoting a brighter output. Confidence intervals were calculated by resampling works 10,000 times and taking unadjusted 95% percentile intervals.

<a name="黑色预填充如何进入初始化"></a>

### How Black Prefill Enters Initialization

The pinned SDXL implementation has two image paths. The damaged image passed as `image` contains RGB 0 throughout the expanded region, which becomes −1 in the normalized `init_image`. When strength is below 1, the pipeline encodes all of `init_image`, and the Euler scheduler initializes the latent with `z_img + σ·ε`. Under the β configuration of this snapshot, at t=901, σ is about 8.391. The first UNet call divides the latent by √(1+σ²), giving the image latent a coefficient of about 0.118. In the separate `masked_image` conditioning path, normalized values inside the hole are set to 0. The historical setting strength=1.0 initializes the latent with pure noise while retaining image conditioning outside the hole. [Initialization and conditioning source](https://github.com/huggingface/diffusers/blob/v0.35.2/src/diffusers/pipelines/stable_diffusion_xl/pipeline_stable_diffusion_xl_inpaint.py) · [Euler scaling and noise addition source](https://github.com/huggingface/diffusers/blob/v0.35.2/src/diffusers/schedulers/scheduling_euler_discrete.py) · [Pinned scheduler configuration](https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/resolve/115134f363124c53c7d878647567d04daf26e41e/scheduler/scheduler_config.json)

Accordingly, the 0.99 results in this report apply to damaged images prefilled with black. Passing the intact reference image with the scoring ground truth would also encode the hole's contents during initialization. The value 0.118 is the latent scaling coefficient. The effects on brightness and MAE in the actual output need to be measured by pairing prefill colors with the parameters held fixed. See the subsequent report for its use and how it is described in the manuscript. [Prefill color comparison](SDXL_PREFILL.md)

<a name="同尺寸结果"></a>

## Within-Size Results

All 216 planned conditions were completed. Changes in the tables below are model-card parameters minus historical parameters. For the 1024 center-mask condition, strength 0.99 was tested with black prefill only. All 96 native-scale conditions were included in SDXL's within-model pairing. For the 512 center-mask condition, color difference and LPIPS decreased, and the intervals for changes in MAE and DISTS included zero. For the 1024 center-mask condition, MAE, both color differences, and DISTS increased. At native-scale 512, MAE, LPIPS, and both color differences decreased, and the interval for the DISTS difference included zero.

| Condition | Paired works | MAE, historical → model card | MAE change [95% CI] | Local LPIPS change [95% CI] | Local DISTS change [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| Center mask, 512 | 60 | 0.2647 → 0.2342 | −0.0305 [−0.0658, 0.0030] | −0.0333 [−0.0581, −0.0088] | +0.0086 [−0.0069, 0.0246] |
| Center mask, 1024 | 60 | 0.2492 → 0.3465 | +0.0974 [0.0300, 0.1603] | +0.0324 [−0.0079, 0.0717] | +0.0305 [0.0068, 0.0535] |
| Native-scale 512 | 16 | 0.2730 → 0.1513 | −0.1217 [−0.2094, −0.0418] | −0.0841 [−0.1352, −0.0335] | −0.0092 [−0.0314, 0.0119] |

| Condition | Change in mean per-pixel color difference within the mask [95% CI] | Change in mean color shift within the mask [95% CI] | Signed brightness shift, historical → model card | Brightness shift change [95% CI] |
| --- | ---: | ---: | ---: | ---: |
| Center mask, 512 | −3.43 [−6.50, −0.51] | −5.24 [−9.04, −1.56] | −0.0080 → −0.1685 | −0.1605 [−0.2052, −0.1142] |
| Center mask, 1024 | +7.87 [1.93, 13.43] | +9.87 [3.27, 16.09] | +0.0697 → −0.3483 | −0.4180 [−0.4467, −0.3884] |
| Native-scale 512 | −11.55 [−19.59, −4.12] | −14.76 [−23.06, −7.00] | +0.1117 → −0.0847 | −0.1963 [−0.2856, −0.1109] |

The mean color shift within the mask is CIEDE2000 calculated between the two images' respective mean Lab colors. All three groups were darker on average under the model-card parameters, with the largest shift at 1024. The parameter combination simultaneously changed VAE initialization with added noise, CFG, and the timestep schedule. The brightness and color differences therefore correspond to the full combination. Among the six native-scale conditions, the MAE difference interval for 5% contiguous loss included zero, whereas MAE decreased in the other five under the model-card combination. See the summary JSON for a breakdown by condition and medium.

## Resolution and Between-Model Differences

For both center-mask parameter sets, 1024 minus 512 was compared using the same seed. Under the historical settings, 1024 lowered local LPIPS and DISTS, and the MAE difference interval included zero. Under the model-card settings, 1024 increased MAE, DISTS still decreased, and the LPIPS difference interval included zero. Increasing the inference size with the same parameters can move different full-reference metrics in different directions.

| Center mask, 1024 minus 512 | MAE difference [95% CI] | Local LPIPS difference [95% CI] | Local DISTS difference [95% CI] |
| --- | ---: | ---: | ---: |
| Historical parameters | −0.0156 [−0.0342, 0.0029] | −0.0728 [−0.0858, −0.0602] | −0.0503 [−0.0614, −0.0395] |
| Model-card parameters | +0.1123 [0.0807, 0.1442] | −0.0071 [−0.0316, 0.0176] | −0.0284 [−0.0419, −0.0141] |

With shared inputs, the overall MAE difference for SDXL minus LaMa at 512 was +0.1541 [0.1271, 0.1851], and at 1024 it was +0.2702 [0.2239, 0.3170]. At both sizes, LaMa was selected in all four medium groups. In every group, the lower bounds of the MAE and LPIPS difference intervals exceeded the original practical thresholds. The MAE differences below are paired by work, with 15 works per group.

| Medium group | 512 shared-input MAE difference | 1024 shared-input MAE difference |
| --- | ---: | ---: |
| Oil on canvas | +0.1022 [0.0732, 0.1333] | +0.1265 [0.0732, 0.1847] |
| Oil on wood | +0.0975 [0.0705, 0.1257] | +0.1410 [0.0882, 0.1940] |
| Watercolor on paper | +0.1661 [0.1103, 0.2353] | +0.4012 [0.3307, 0.4723] |
| Ink on paper | +0.2507 [0.1937, 0.3147] | +0.4121 [0.3486, 0.4814] |

At native scale, 85 conditions were shared by all four models, with all six conditions available for 12 works. The primary comparison uses the original input masks for LaMa and MAT, and the shared-input comparison uses expanded masks. In both comparisons, the overall MAE ranking from lowest to highest is LaMa, MAT, PowerPaint, and SDXL. Under shared occlusion, SDXL's MAE exceeded LaMa's by 0.1092 [0.0639, 0.1685]. The PowerPaint denominator comes from the available outputs after the earlier alignment.

| Native scale, 12 complete works | Primary comparison MAE | Shared-input MAE | Shared-input local LPIPS | Shared-input local DISTS |
| --- | ---: | ---: | ---: | ---: |
| LaMa | 0.0281 | 0.0312 | 0.0667 | 0.0439 |
| MAT | 0.0289 | 0.0339 | 0.0733 | 0.0502 |
| PowerPaint v1 | 0.0550 | 0.0550 | 0.1664 | 0.1437 |
| SDXL model-card parameters | 0.1404 | 0.1404 | 0.4089 | 0.3331 |

This is a single-seed sensitivity experiment on frozen crops. For the SDXL comparisons in the paper, report the model-card parameters, historical parameters, inference size, and scoring coordinates together, and interpret primary and secondary metrics separately.

## Check of Weights and Upstream Settings

| Model | Authors' sources and settings | Settings used for comparison in this project |
| --- | --- | --- |
| SDXL Inpainting | The model card uses 1024 for training and examples. The example uses strength 0.99, CFG 8, and 20 steps. The authors note that strength=1 degrades quality. | This round used the example combination with the general painting prompt and grid alignment retained. The 1024 group used the example inference size. The 512 group was paired with historical outputs at the same size. [Pinned model card](https://huggingface.co/diffusers/stable-diffusion-xl-1.0-inpainting-0.1/blob/115134f363124c53c7d878647567d04daf26e41e/README.md) |
| PowerPaint v1 | The contextual inpainting benchmark in §4.1 of the paper uses `P_ctxt` as the positive task token and `P_obj` as the negative task token, without free text. The Gradio demo at the pinned commit usually resizes the shorter side to 640, with defaults of 45 steps and CFG 7.5. Object removal and outpainting have separate prompts and higher recommended CFG. | We used the same version of the weights and DDIM, added a general restoration instruction to the positive task token, and retained `P_obj` as the negative token, with 512, 25 steps, CFG 7.5, and strength 1.0. The comparison applies to this configuration, which retains the frozen crops, the previous budget shared by the diffusion models, and safety checks. [Paper §4.1](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/07554.pdf#page=10) · [Pinned demo](https://github.com/open-mmlab/PowerPaint/blob/5b4c3d52291709fcec2a1870d987da693fd3549c/app.py) |
| MAT | The authors' Places 512 example loads the native `G_ema` with `truncation_psi=1` and the default `noise_mode=const`. The official batch process first initializes the random state with 240 and then generates latent vectors for images in sequence. | We used the state dict released by IOPaint and the Places 512 network of the same version, with truncation set to 1. Server checks found that this state dict lacks the `noise_const` and `noise_strength` keys, so explicit decoder noise was disabled. Latent vectors and dropout used fixed seeds by condition for pairing. [Authors' pinned script](https://github.com/fenglinglwb/MAT/blob/d273d891ecdad2e1df106516423a75bc45b2d800/generate_image.py#L60-L150) |
| LaMa | In the authors' standard inference, RGB values are normalized to floating point, the hole is masked, the input is padded to a multiple of 8, and the result is composited with the original image. Iterative refinement at high resolution is optional. | We kept IOPaint TorchScript for standard inference on 512 crops. Per-image numerical equivalence with the authors' native weights has yet to be checked. [Authors' pinned script](https://github.com/advimman/lama/blob/786f5936b27fb3dacd2b1ad799e4de968ea697e7/bin/predict.py) · [Authors' default configuration](https://github.com/advimman/lama/blob/786f5936b27fb3dacd2b1ad799e4de968ea697e7/configs/prediction/default.yaml) |

This round addressed the SDXL model-card differences first. If further comparison of PowerPaint task tokens is needed, changing only the positive prompt in an A/B test to `P_ctxt` would isolate the effect of free text. A constant-noise comparison for MAT requires the authors' Places 512 release weights that can restore the noise path. [Decision record](https://github.com/Casey-sketch-cyber/wei-xiong-ai3d-research/blob/704e0dae0f792bb00fcc9e383e3a569ebfd0a3c2/docs/DECISIONS.md)

## Outputs and Verification

On the RTX 3090, PyTorch's peak allocated GPU memory for both groups at 512 was 7,354.6 MiB, and for the group at 1024 it was 9,179.9 MiB. For each of the 216 new outputs, the frozen image, mask, seed, scoring identity, and PNG hash were checked. MAE was recomputed and pixels outside the hole were checked. The 216 historical reference PNGs used for brightness were also checked individually against their hashes from the previous round. All five mask regression tests passed locally and on the server.

The data-disk directory `runs/official-inference-20261119/` contains the images and scores for the three groups. The SHA-256 of `diagnostics/official-summary.json` is `84e2b505cbc997e06b191eab8e74eeb3a0fca51086ad7b6cd7ec3b53024e8787`, and the SHA-256 of `diagnostics/verified-brightness.json` is `c0832d0cbd97759abd4cb077e5c0a2538b6e07b0a4b78afe855d081e87827589`. The former contains paired summaries for five metrics. The latter stores per-condition brightness, work-level intervals, and the corresponding input hashes. [Run instructions](ARCHITECTURE.md#sdxl-模型卡参数敏感性)
