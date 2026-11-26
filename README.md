# Museum Paintings Inpainting Benchmark

Research code for *Three Protocol Choices Shape Measured Fidelity of AI Inpainting on Museum Paintings*. This snapshot contains the museum acquisition and crop scripts, procedural masks, pinned model adapters, scoring and analysis scripts, and figure generators used for the manuscript.

## Start here

Python 3.12 was used for the experiment workflow. Install NumPy and Pillow to run the CPU tests and inspect the entry points.

```sh
python -m pip install numpy Pillow
python -m unittest -v experiments.test_latent_aligned experiments.test_sdxl_prefill
python experiments/run_latent_aligned.py --help
python experiments/prepare_aic_replication.py --help
```

For model inference and metric computation, use the GPU and package configurations documented in [Architecture](docs/ARCHITECTURE.md). Keep the PowerPaint environment separate from the main Diffusers environment. The adapters document the exact weight releases, revisions, and required layout.

## Reproduce the study

1. Prepare the two museum cohorts from the documented public sources. Match the archived input and cohort checksums for an exact replication. A fresh catalog request can return a different selection. [Cleveland main experiment](docs/NATIVE_MAIN.md) · [Chicago replication](docs/AIC_REPLICATION.md)
2. Run the fixed crop, mask, and inference protocols. The archived run directories must contain the frozen case plans and model outputs to recompute the article's metrics and tables. [Analysis and sensitivity checks](docs/NATIVE_REVIEW.md) · [Supplementary notes](docs/paper/SUPPLEMENT.md)
3. Run the scoring and summary scripts in `experiments/`. Use `python experiments/make_paper_figures.py --help` for the data-figure inputs. Figures 1 and 2 use FigGenie at revision `c136a6aeefc6f6fe11fc615a5199cca57be3322a`; set `FIGGENIE` to its skill folder and `FIGURE_ARCHIVE` to the project archive root. Create `docs/paper/figures/previews/` before running `bash docs/paper/figures/src/build.sh`. [Execution provenance](docs/RUN_PROVENANCE.md)

This code snapshot derives from the experiment source in the [PeerJ review branch at 704e0da](https://github.com/Casey-sketch-cyber/wei-xiong-ai3d-research/tree/704e0dae0f792bb00fcc9e383e3a569ebfd0a3c2). The frozen artwork manifests, downloaded images, model weights, output images, and full per-condition score archives are separate research artifacts. Obtain the model weights from their upstream releases and follow the respective terms. The manuscript's data availability statement tracks access to the frozen research artifacts.

## License

The repository code is distributed under the [MIT License](LICENSE). Upstream model weights and museum assets have their own terms.
