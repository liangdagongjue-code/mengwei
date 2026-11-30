# Inference code version records

Before starting a model, `run_pilot.py` obtains Git metadata and a source digest from the directory containing the script. `run_followup.py` and `run_latent_aligned.py` share this entry point. Prefer the Git checkout on the server's data disk. Before each inference run, confirm that the directory is at the intended commit, and point data and output paths separately to the data disk.

```bash
git -C "$CODE" rev-parse HEAD
git -C "$CODE" status --porcelain=v1
```

| `code_provenance` field | Source |
| --- | --- |
| `git_head` | `git rev-parse HEAD` |
| `git_dirty` | Whether the Git porcelain status shows index entries, working-tree entries, or untracked entries that are not ignored |
| `git_diff_sha256` | The two binary diffs, from HEAD to the index and from the index to the working tree, respectively. Prefix the raw bytes of each diff with its decimal length and a NUL, then compute SHA-256 over the result in that order. |
| `source_python_sha256` | The top-level regular Python files under `experiments/`, sorted by file name and including untracked files among them. Apply the same length prefix separately to each UTF-8 file name and its raw contents. |
| `git_state` | A Git checkout is `checkout`. A source copy without `.git` is `source_archive`. If no Git executable can be detected, the value is `git_executable_missing`. |

The diff digest uses `git diff --binary --no-color --no-ext-diff --no-textconv --cached HEAD --` and `git diff --binary --no-color --no-ext-diff --no-textconv --`. The records retain only digests, statuses, and the Python file count. When a historical source copy has no verifiable Git commit, the three corresponding Git fields are `null`, and the digest of the actual Python files can still be checked.

Each invocation first writes the record to `provenance/<model>/<execution_id>.json`. `run_<model>.json` summarizes the total counts and records the identity of the most recently completed invocation. New scores use `execution_id` to link to their own run record, allowing distinct batches to be tracked when a run resumes. The technical smoke test's `smoke_<model>.json` also contains `code_provenance`. For version evidence for old scores, consult the original archives.

## Cleveland diffusion arm without mask expansion

Use the frozen directory from the native-scale main experiment as the reference, and execute with the main experiment's SDXL and PowerPaint environments, respectively. This arm uses the same seed and model configuration. The input hole uses the original scoring mask, and PowerPaint retains its safety checks. When an output is blocked by a safety check, the existing failure records and the main comparison's definition of availability still apply.

```bash
"$PYTHON" -B "$CODE/experiments/run_latent_aligned.py" prepare \
  --arm native-main-unexpanded-diffusion --reference "$CMA_ROOT/prepared" --run-dir "$UNEXPANDED"
"$PYTHON" -B "$CODE/experiments/run_latent_aligned.py" run \
  --arm native-main-unexpanded-diffusion --model sdxl --models-dir "$MODELS" --run-dir "$UNEXPANDED"
"$POWERPAINT_PYTHON" -B "$CODE/experiments/run_latent_aligned.py" run \
  --arm native-main-unexpanded-diffusion --model powerpaint --models-dir "$MODELS" --run-dir "$UNEXPANDED"
"$PYTHON" -B "$CODE/experiments/diagnostic_metrics.py" \
  --run-dir "$UNEXPANDED" --output "$SCORES"
```

When PowerPaint leaves conditions without outputs, the inference entry point returns status code 2. Check `failures/` to verify each failure reason. Diagnostic scores and inference outputs use different file paths.
