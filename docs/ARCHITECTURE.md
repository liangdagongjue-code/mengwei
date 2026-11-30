# Architecture

The pilot's procedural-mask stratification is currently implemented. The experiments use fixed artworks, masks, and model versions as inputs, and retain outputs for multiple seeds and automated scores for each artwork.

## Directory structure

```
README.md
AGENTS.md                      Working instructions for all AI assistants
CLAUDE.md                      Points to AGENTS.md
docs/
  literature-tree/
    literature-tree-v1.md      Literature tree v1 (drafted by Claude, read-only)
  ARCHITECTURE.md
  PROGRESS.md
  DECISIONS.md
literature/
  search-log.md                Search log (append-only)
  papers.csv                   Bibliography
experiments/
  prepare_artworks.py          Verify licenses through the museum API, collect images, and build the manifest
  models.py                    Loading and inference for LaMa and diffusion inpainting models
  run_pilot.py                 Crops, masks, inference, scoring, and artwork-level analysis
  run_followup.py              SDXL sensitivity analysis and the native-scale crop pilot
  patch_design.py              Sampling at native pixel scale and procedural masks of three types and two area levels
  additional_models.py        Adapters for pinned versions of MAT and PowerPaint v1
  diagnostic_metrics.py       Post-hoc computation of masked color differences and local DISTS
  analyze_followup.py         Within-artwork pairing and stratified summaries for follow-up experiments
  latent_mask_diagnostic.py   Diagnose grid undercoverage and brightness by region using old outputs
  latent_aligned.py           Expand input masks and composite over the original holes
  run_latent_aligned.py       Reruns with aligned masks for six arms and shared-input controls
  analyze_aligned.py          Same-seed pairing before and after correction and four-model complete-case summaries
  analyze_official.py         Same-size pairing, resolution comparisons, and model comparisons for SDXL model-card settings
  verify_official.py          Verify model-card run artifacts and paired brightness shifts
  analyze_prefill.py         Verify per-image pairing for three prefills and summarize artwork-level metrics
  analyze_native_main.py     Verify the native-scale main experiment, denominators for blocked cases, and artwork-level model pairing
```

## Planned data flow (draft, to be finalized)

Intact CC0 paintings → transplant real damage shapes (ARTeFACT, etc.) or simulate damage by painting medium → restore with multiple open-source inpainting models → compare with the original painting (fidelity, naturalness, and degree of fabrication) → compute statistics and make plots by painting type and damage type.

## Data disk layout

Under the project directory on the data disk, `code/` holds the code used for runs, `data/` holds collection manifests and original input images, and `models/` holds pinned model weights. The `cache/`, `venv/`, and `tmp/` directories hold the environment and caches, `logs/` holds run logs, and `runs/` holds crops, masks, inpainted outputs, scores, and analyses. Images and weights are managed on the data disk. The repository records the code, methods, and aggregated results.

## Procedural-mask workflow

Before running, point `TMPDIR`, `XDG_CACHE_HOME`, `HF_HOME`, `TORCH_HOME`, and `PIP_CACHE_DIR` to subdirectories of the project on the data disk. Use the existing CUDA PyTorch environment and install Diffusers 0.35.2 and LPIPS 0.1.4. LaMa uses TorchScript weights released by IOPaint and verifies their SHA-256. For the diffusion model versions, see `experiments/models.py`. Prefetch the corresponding pinned FP16 Safetensors snapshots to `$MODELS/huggingface`. Diffusion inference uses 25 steps, CFG 7.5, strength 1.0, and a fixed generic prompt for painting restoration.

```bash
python -B experiments/prepare_artworks.py --output "$DATA" --exclude-id cma-121867
python -B experiments/run_pilot.py prepare --manifest "$DATA/artworks.csv" --run-dir "$RUN"
python -B experiments/run_pilot.py smoke --run-dir "$SMOKE" --models-dir "$MODELS" --model lama
python -B experiments/run_pilot.py smoke --run-dir "$SMOKE" --models-dir "$MODELS" --model sdxl
python -B experiments/run_pilot.py run --manifest "$DATA/artworks.csv" --run-dir "$RUN" --models-dir "$MODELS" --model lama
python -B experiments/run_pilot.py run --manifest "$DATA/artworks.csv" --run-dir "$RUN" --models-dir "$MODELS" --model sdxl
python -B experiments/run_pilot.py analyze --run-dir "$RUN" --model sdxl
```

Technical verification runs first on synthetic images. The pilot's `prepared.json` fixes artwork grouping, the manifest hash, and the crop and mask hashes. Save PNGs and scores by artwork, model, and seed, reusing successful records on reruns. Analysis outputs `summary.json` and the artwork-level `artwork_scores.csv`. The manifest for this run was reviewed before model outputs were collected, and the collection object `cma-121867` was excluded because it was a wooden door despite being labeled a painting by the museum.

## Follow-up experiments

`run_followup.py prepare-sensitivity` uses `--baseline` to point to the initial run directory and freezes the same crops and masks in a new `--run-dir`. `prepare-native` takes the initial `--manifest`, downloads original images from the museum into `--data-dir`, and freezes 16 native-scale crops and 96 conditions in a new `--run-dir`. Use the `smoke` and `run` subcommands to specify each model and `--models-dir` individually.

```bash
python -B experiments/run_followup.py prepare-sensitivity --baseline "$BASELINE" --run-dir "$SENSITIVITY"
python -B experiments/run_followup.py run --run-dir "$SENSITIVITY" --models-dir "$MODELS" --model sdxl_1024
python -B experiments/run_followup.py run --run-dir "$SENSITIVITY" --models-dir "$MODELS" --model sdxl_empty
python -B experiments/run_followup.py prepare-native --manifest "$DATA/artworks.csv" --data-dir "$NATIVE_DATA" --run-dir "$NATIVE"
python -B experiments/run_followup.py run --run-dir "$NATIVE" --models-dir "$MODELS" --model lama
```

The model names for native-scale runs are `lama`, `sdxl`, `mat`, and `powerpaint`. MAT also uses timm 1.0.15 and a pinned version of the authors' source code. See `additional_models.py` for the weights and code versions. For PowerPaint, a separate environment on the data disk is recommended (Diffusers 0.27.0, Transformers 4.40.2, Hugging Face Hub 0.25.2, and Accelerate 0.34.2). Use the pinned authors' source code and two replacement sets of weights, and verify their SHA-256. The SDK cache remains at `$MODELS/huggingface`. Verify each available model in turn on a synthetic image before loading it for the actual runs.

`diagnostic_metrics.py --run-dir "$RUN" --output "$NEW_JSON"` computes additional diagnostic scores outside the input directory, using scikit-image 0.25.2, DISTS-pytorch 0.1, and its pinned VGG16 weights. Summarize with `analyze_followup.py --baseline "$BASE_SCORES" --sensitivity "$SENS_SCORES" --native "$NATIVE_SCORES" --native-plan "$NATIVE/prepared.json" --output "$SUMMARY"`. Conditions enter the same paired analysis only if their artworks and data manifests match.

## Latent-grid correction

Use `latent_mask_diagnostic.py --run-dir "$OLD" --output "$DIAG"` to read old outputs and record statistics on missed coverage by output and by condition. The corrected `prepare` stage verifies and copies the reference crops and scoring masks from the old plan, then saves their hashes and the area of the new model inputs. See the six `--arm` options in `run_latent_aligned.py`. PowerPaint continues to use its separate environment.

```bash
python -B -m unittest -v experiments.test_latent_aligned
python -B experiments/run_latent_aligned.py prepare --arm baseline --reference "$BASELINE" --run-dir "$ALIGNED"
python -B experiments/run_latent_aligned.py smoke --arm baseline --model sdxl --models-dir "$MODELS" --run-dir "$SMOKE"
python -B experiments/run_latent_aligned.py run --arm baseline --model sdxl --models-dir "$MODELS" --run-dir "$ALIGNED"
python -B experiments/diagnostic_metrics.py --run-dir "$ALIGNED" --output "$ALIGNED_SCORE"
```

`analyze_aligned.py` takes the diagnostic scoring JSON for the old, corrected, and shared-input runs. The arguments distinguish the initial, sensitivity, and native-scale runs. The native-scale analysis also reads the old `prepared.json` and checks coverage by artwork and condition.

<a name="sdxl-模型卡参数敏感性"></a>

## Sensitivity to SDXL model-card settings

Run `official-baseline`, `official-1024`, and `official-native` in a new directory on the data disk. The three arms use the frozen plans from `procedural-v1-qualified`, `sdxl-sensitivity-v1`, and `native-v2`, respectively. The corresponding model names are `sdxl`, `sdxl_1024`, and `sdxl`. The run plans record the three model-card settings. All arms use the same seed and the original scoring masks.

```bash
python -B experiments/run_latent_aligned.py prepare --arm official-baseline --reference "$BASELINE" --run-dir "$NEW/official-baseline"
python -B experiments/run_latent_aligned.py smoke --arm official-baseline --model sdxl --models-dir "$MODELS" --run-dir "$SMOKE"
python -B experiments/run_latent_aligned.py run --arm official-baseline --model sdxl --models-dir "$MODELS" --run-dir "$NEW/official-baseline"
python -B experiments/diagnostic_metrics.py --run-dir "$NEW/official-baseline" --output "$NEW/diagnostics/official-baseline.json"
python -B experiments/verify_official.py --new-root "$NEW" --aligned-root "$ALIGNED_ROOT" --output "$NEW/diagnostics/verified-brightness.json"
```

Run verification after diagnostic scores have been computed for all three arms. Use `analyze_official.py --help` to confirm which inputs to pass. The inputs are historical grid-corrected scores at matching sizes, new scores for the three arms, scores for pixel-space models with their original and shared inputs, and the native-scale plan. [Analysis definitions and upstream settings](OFFICIAL_INFERENCE.md)

<a name="sdxl-预填充颜色对照"></a>

## SDXL prefill color comparison

Use `run_latent_aligned.py` to prepare and run `gray-baseline`, `ring-baseline`, `gray-native`, and `ring-native`. The two center-crop arms reuse the plan from `procedural-v1-qualified`, and the two native-scale arms reuse the plan from `native-v2`. All arms use `sdxl`. The lock file records `init_prefill` and the fixed settings, and the actual start and end times are written to each arm's `run_sdxl.json`.

```bash
python -B -m unittest -v experiments.test_latent_aligned experiments.test_sdxl_prefill
python -B experiments/run_latent_aligned.py prepare --arm ring-native --reference "$NATIVE" --run-dir "$PREFILL/ring-native"
python -B experiments/run_latent_aligned.py run --arm ring-native --model sdxl --models-dir "$MODELS" --run-dir "$PREFILL/ring-native"
python -B experiments/analyze_prefill.py --new-root "$PREFILL" --official-root "$OFFICIAL" --output "$PREFILL/diagnostics/prefill-summary.json"
```

The analysis requires complete results for the four new arms and the two historical black-prefill arms. It recalculates MAE and brightness shifts using the pixels inside the original holes and produces paired summaries by artwork. The `--prereg-commit` and `--prereg-utc` arguments can be supplied together to verify that the plan was frozen before actual inference. [Prefill comparison results](SDXL_PREFILL.md)

<a name="原尺度主实验"></a>

## Native-scale main experiment

Use `prepare-native-main` to verify the registered manifest digest. In a fixed order, select 15 works in each of four groups to build the `native-v3` source plan. Then use the same plan across the three execution directories. `native-main` runs SDXL and PowerPaint. `native-main-shared` runs LaMa and MAT with expanded masks, and `native-main-original` runs LaMa and MAT with the original input masks. PowerPaint uses its frozen, separate environment.

```bash
python -B experiments/run_followup.py prepare-native-main --manifest "$MANIFEST" --data-dir "$NATIVE_DATA" --run-dir "$NATIVE/prepared"
python -B experiments/run_latent_aligned.py prepare --arm native-main --reference "$NATIVE/prepared" --run-dir "$NATIVE/native-main"
python -B experiments/run_latent_aligned.py run --arm native-main --model sdxl --models-dir "$MODELS" --run-dir "$NATIVE/native-main"
python -B experiments/diagnostic_metrics.py --run-dir "$NATIVE/native-main" --output "$NATIVE/diagnostics/native-main.json"
```

Once scoring is complete for all three arms, use `analyze_native_main.py --help` to see the required arguments for the source plan, the three execution directories, the metrics computed afterward for each arm, and the summary file. PowerPaint safety failure statuses should match `failures/` and the run counts, with each affected image included in the planned denominator. Run records contain UTC start and end times. Supply `--prereg-commit` and `--prereg-utc` to verify the actual sequence. [Main experiment report](NATIVE_MAIN.md)

## Cleveland review controls

Use a separate directory on the data disk, `$REVIEW`, and retain the original `$NATIVE`. Run with the same GPU and pinned weights. The SDXL execution arm is `native-review-sdxl`, with inputs frozen from `$NATIVE/prepared`. PowerPaint's `native-review-pp-replay` reads both the source plan and failure records from `$NATIVE/native-main`, verifies the exact set of 79 prior blocks, and uses a single-execution budget. This arm uses PowerPaint's separate environment.

```bash
python -B experiments/run_latent_aligned.py prepare --arm native-review-sdxl \
  --reference "$NATIVE/prepared" --run-dir "$REVIEW/native-review-sdxl"
python -B experiments/run_latent_aligned.py run --arm native-review-sdxl --model sdxl \
  --models-dir "$MODELS" --run-dir "$REVIEW/native-review-sdxl"
python -B experiments/run_latent_aligned.py prepare --arm native-review-pp-replay \
  --reference "$NATIVE/prepared" --blocked-reference "$NATIVE/native-main" --run-dir "$REVIEW/native-review-pp-replay"
"$POWERPAINT_PYTHON" -B experiments/run_latent_aligned.py run --arm native-review-pp-replay --model powerpaint \
  --reference "$NATIVE/prepared" --blocked-reference "$NATIVE/native-main" \
  --models-dir "$MODELS" --run-dir "$REVIEW/native-review-pp-replay"
```

Score both arms with `diagnostic_metrics.py`, then use `analyze_native_review.py --help` to see the arguments for the archives, scores, freeze times, and outputs. For the sampled checks, `audit_native_outputs.py` reads the frozen plan for the original main experiment, scores for both arms, run logs, and saved outputs, and generates four contact sheets and a verification JSON file. [Review report](NATIVE_REVIEW.md)

## Independent replication with the Chicago collection

`prepare_aic_replication.py freeze` reads a fixed export from the museum, first generating `candidate-order.json` and recording its SHA-256. Use that hash to constrain the subsequent `acquire` and `prepare` steps. Images, item-level eligibility records, and license evidence are stored on the data disk alongside the artwork manifest.

```bash
python -B experiments/prepare_aic_replication.py freeze --snapshot "$CATALOG" --data-dir "$AIC_DATA" \
  --prereg-commit "$PREREG_COMMIT" --prereg-utc "$PREREG_UTC"
python -B experiments/prepare_aic_replication.py acquire --data-dir "$AIC_DATA" --candidate-sha256 "$CANDIDATE_SHA"
python -B experiments/prepare_aic_replication.py prepare --data-dir "$AIC_DATA" --candidate-sha256 "$CANDIDATE_SHA" \
  --run-dir "$AIC_RUN/prepared"
```

Use `run_latent_aligned.py prepare` with the same `$AIC_RUN/prepared` to create `aic-replication`, `aic-replication-shared`, and `aic-replication-original`. The models assigned to the three directories match those of the corresponding Cleveland execution arms. PowerPaint still uses safety checks in the main comparison. After scoring, run `analyze_native_main.py --cohort aic` with the run and scoring paths for the three corresponding arms, and supply `--prereg-commit "$PREREG_COMMIT" --prereg-utc "$PREREG_UTC"` to verify the freeze time. [Independent collection report](AIC_REPLICATION.md)

## Paper figures and full-cohort original-mask comparison

For both museums, `make_paper_figures.py` reads verified experiment archives and generates five figures and a hash manifest on the data disk. The full-cohort Cleveland original-mask comparison runs `native-main-unexpanded-diffusion` in a separate directory, using the archived shared expanded-mask arm as the paired reference. Inference records include the Git commit, working-tree status, and a code digest. [Figures and artifacts](https://github.com/Casey-sketch-cyber/wei-xiong-ai3d-research/blob/704e0dae0f792bb00fcc9e383e3a569ebfd0a3c2/docs/paper/FIGURES.md) · [Original-mask results](NATIVE_APERTURE.md) · [Run commands and provenance fields](RUN_PROVENANCE.md)
