# Underwater Image Enhancement: Proposed Technique

MATLAB implementation and demonstration of an underwater image enhancement pipeline combining dark-channel-prior (DCP) dehazing, base/detail decomposition, mean-curvature filtering (MCF), layer recombination, and guided filtering.

**Repository:** https://github.com/vijaymadaan786/Underwater_image_Proposed_Technique

## 1. Scope and reproducibility status

This README documents how to execute the **single-image demonstration provided in the manuscript code**, using the supplied parameter settings. It also identifies what must be released to reproduce the complete evaluation requested by reviewers. **The single-image demonstration must not be confused with reproduction of all published benchmark, comparison, ablation, or statistical results.** Those results require additional run scripts, input/reference manifests, configurations, and archived outputs.

## 2. Requirements

- MATLAB with Image Processing Toolbox (for `imread`, `im2double`, `imshow`, `imwrite`, and `imguidedfilter`).
- The repository files, including the DCP helper functions and metric-calculation script.
- The exact input/reference image pair. The supplied demo refers to `TURBID_Dataset/Milk/a10.jpg` and `TURBID_Dataset/Milk/ref.jpg`.

**Environment still to be stated by authors:** MATLAB release, OS, Image Processing Toolbox release, and any other required dependencies. The demo has not been executed or validated here.

## 3. Files and expected arrangement

The GitHub repository lists `dehaze_clahe_with_metrics_fixed.m`, `dehaze_fast.m`, `mean_curvature_filter.m`, `main_calculate_metrics.m`, `Dark-Channel-Haze-Removal-master/`, and `TURBID_Dataset/`. Confirm which copy of `dehaze_fast.m` was used in the paper, since similarly named files appear in the repository.

Expected layout for the supplied example:

```text
Underwater_image_Proposed_Technique/
├── README.md
├── dehaze_clahe_with_metrics_fixed.m
├── dehaze_fast.m
├── mean_curvature_filter.m
├── main_calculate_metrics.m
├── Dark-Channel-Haze-Removal-master/
│   └── [DCP helper functions]
└── TURBID_Dataset/
    └── Milk/
        ├── a10.jpg
        └── ref.jpg
```

**Important:** This is the layout the supplied demonstration expects, not a verified manifest of every dataset file. If `ref.jpg` is not the correct **paired ground-truth reference for `a10.jpg`**, replace it with the correct reference and document the mapping before calculating full-reference metrics. Never treat an unrelated image as a reference.

## 4. Running the provided single-image demonstration

1. Download the repository as a ZIP from GitHub and extract it, or clone it using `git clone https://github.com/vijaymadaan786/Underwater_image_Proposed_Technique.git`.
2. Open MATLAB and set **Current Folder** to the extracted repository root.
3. Confirm that the following files are accessible: `TURBID_Dataset/Milk/a10.jpg`, `TURBID_Dataset/Milk/ref.jpg`, `dehaze_fast.m`, `mean_curvature_filter.m`, and `main_calculate_metrics.m`.
4. Open `dehaze_clahe_with_metrics_fixed.m` and compare its contents with the provided processing workflow. If it differs, save the supplied demonstration as `run_single_image.m` at the repository root. Do not silently assume that the existing file runs the same algorithm.
5. Execute the verified demonstration script from MATLAB. The key operations and fixed parameters are:

```matlab
close all; clc; clear;
addpath('Dark-Channel-Haze-Removal-master');
hazy_img = im2double(imread(fullfile('TURBID_Dataset','Milk','a10.jpg')));

% DCP
 dehazed_img = dehaze_fast(hazy_img, 0.95, 15);

% Base/detail decomposition
 detail_layer = hazy_img - dehazed_img;
 base_layer = dehazed_img;

% MCF (requires mean_curvature_filter.m on the MATLAB path)
 enhanced_baselayer = mean_curvature_filter(base_layer, 3, 0.03);
 imwrite(enhanced_baselayer, 'BaseLayer_MCF.png');

% Recombine and refine
 f = enhanced_baselayer + detail_layer;
 f_final = imguidedfilter(f, f, ...
     'NeighborhoodSize', [6 6], ...
     'DegreeOfSmoothing', 0.02^2);
 figure; imshow(f_final);

% Only use this if ref.jpg is the verified matched reference
 ref = im2double(imread(fullfile('TURBID_Dataset','Milk','ref.jpg')));
 metricsr = main_calculate_metrics(ref, f_final);
 disp(metricsr);
```

If `mean_curvature_filter` exists as a local function at the bottom of your original script, either retain it there or use the stand-alone repository file, not two conflicting implementations. If MATLAB reports function resolution problems, inspect `which dehaze_fast -all` and `which mean_curvature_filter -all`, then select the correct implementation via path ordering. Do not rename a different implementation as if it were equivalent.

The supplied script displays the enhanced image and saves `BaseLayer_MCF.png`. **It does not automatically save the final enhanced image or a metrics table.** To archive the final output, add (after `f_final` is computed):

```matlab
imwrite(min(max(f_final,0),1), 'a10_enhanced.png');
```

This added save command clamps values to the display range and is not part of the original reported procedure. Report whether clamping was used when computing metrics. For fair reproduction, preserve the original processing data and specify any clipping precisely.

## 5. Processing pipeline

1. Read RGB underwater image and convert to floating-point intensity using `im2double`.
2. Apply DCP-based dehazing: `dehaze_fast(image, 0.95, 15)`.
3. Define base layer as the DCP output and detail layer as `input - DCP output`.
4. Apply iterative mean-curvature filtering to the base layer.
5. Fuse the filtered base with the residual detail by addition.
6. Apply self-guided filtering to the fused result.
7. Display the enhanced image; evaluate against an **appropriately paired** reference where available.

## 6. Parameter configuration (supplied demo only)

| Stage | Parameter | Value in supplied script |
| --- | --- | --- |
| DCP | First `dehaze_fast` argument after image | `0.95` |
| DCP | Second `dehaze_fast` argument after image | `15` |
| Base/detail | Detail definition | `input - DCP_output` |
| MCF | Iterations (`iters`) | `3` |
| MCF | Time step (`dt`) | `0.03` |
| MCF | Denominator stabilizer (`epsv`) | `1e-6` |
| Fusion | Combination | Filtered base + detail |
| Guided filter | Neighborhood | `[6 6]` |
| Guided filter | Smoothing | `0.02^2` = `0.0004` |
| Evaluation | Demo input | `TURBID_Dataset/Milk/a10.jpg` |
| Evaluation | Demo reference path | `TURBID_Dataset/Milk/ref.jpg` (pairing needs verification) |

The finite-difference MCF implementation uses `circshift` for spatial derivatives, which implies wraparound treatment at image boundaries. Confirm and document the actual implementation version used for published results.

## 7. Dataset and reference-image identification

For **every** benchmark sample included in the publication, provide a machine-readable manifest, e.g., `experiments/dataset_manifest.csv`, with at least:

- Dataset name, source and citation/URL, dataset version, license/redistribution conditions.
- Sample ID and exact *repository-relative* input path.
- Exact paired reference path, or `none` if no ground-truth exists.
- Experiment subset (main, supplementary, ablation, etc.).
- File hashes (preferably SHA-256) for integrity checks.
- Image dimensions and, if relevant, cropping/resizing and color-channel preprocessing.

**Required before claiming full reproduction:** publish and validate the manifest identifying each image used in each manuscript figure and table. Do not create reference pairs based only on similar filenames.

## 8. Metric evaluation

The repository lists `main_calculate_metrics.m`, and the supplied example calls:

```matlab
metricsr = main_calculate_metrics(ref, f_final);
```

Before generating a benchmark table, document the **exact** quantities the function returns (metric names, output order/fields, reference-based versus no-reference), any constituent helper scripts, and whether metrics are computed on unclipped floating-point images, clipped images, or saved/reloaded outputs. Verify image dimensions and color spaces match. Do not claim a particular metric is implemented without checking the function.

For each reported table, export image-level values (one row per image × method) as CSV, then provide the aggregation formula, precision, and any missing-value policy. Commit the corresponding scripts and outputs, rather than relying on screenshots or manually transcribed averages.

## 9. Benchmark comparisons: items still needed

The provided single-image pipeline does **not** reproduce comparisons with other approaches. To make each manuscript comparison reproducible, release:

1. `experiments/run_benchmark.m` that loops through named samples in the dataset manifest.
2. The runnable code, exact version/commit, model weights (if applicable), and dependencies for every comparison method; include source acknowledgments and permissions.
3. Per-method parameters, supported input-size policy, preprocessing and output normalization.
4. `experiments/benchmark_config.csv` mapping experiment/table ID, algorithm, sample list, parameters, and code commit.
5. Raw enhanced images and per-image metric records, accompanied by a table-to-results mapping.

**Status:** No validated execution instructions or numerical benchmark outputs are supplied in this README because they were not provided in the question. These must be uploaded before the reviewer request is considered fully addressed.

## 10. Ablation experiments: items still needed

Ablation configurations must match the actual experiments in the manuscript. Possible stage labels for documenting *performed* tests include DCP-only, DCP + MCF, DCP + residual-detail fusion, and full pipeline, **but these are examples, not claims that the authors ran them**. For each reported ablation, release:

- Exact stage changes and unchanged settings.
- Sample list and paired references when required.
- Driver scripts or switches to reproduce each variant.
- Saved images, per-image metrics, and table/figure identifiers.

Add `experiments/ablation_config.csv` and `experiments/run_ablation.m` only when configured to replicate the actual reported ablations.

## 11. Statistical analysis: items still needed

If statistical tests are reported in the manuscript or response letter, release `experiments/statistics/` containing:

- Exact per-image numerical inputs from the comparison/ablation results.
- Test name, one-/two-sided alternatives, significance threshold, multiple-comparison correction where applicable.
- MATLAB (or other language) script that computes the statistics, p-values, and any effect sizes or confidence intervals actually reported.
- Handling of paired observations, excluded observations, ties, and missing values.
- An output file mapping each statistical statement/table to its reproducible test result.

Do not infer that ANOVA, Wilcoxon, or post-hoc tests were performed from this demonstration code alone; document the tests actually used.

## 12. Versioned outputs and correspondence to the paper

For every manuscript table and figure, archive a traceability record linking:

`manuscript table/figure ID -> experiment config -> input manifest -> source commit -> generated outputs -> per-image metrics -> summary/statistics`.

Suggested release structure (not claimed to exist yet):

```text
experiments/
  dataset_manifest.csv
  benchmark_config.csv
  ablation_config.csv
  run_benchmark.m
  run_ablation.m
  statistics/
results/
  release_v1/
    run_metadata.txt
    enhanced_images/
    per_image_metrics.csv
    summary_metrics.csv
    statistical_results.csv
    table_figure_mapping.csv
```

Record MATLAB/toolbox versions, OS, repository revision, processing-time measurement settings (if timing is reported), and SHA-256 hashes for input and output files. Attach a numbered GitHub release or tag and a dated archive (e.g., an archived repository snapshot) so the published results can be tied to an immutable revision.

## 13. Checklist before citing the release as a complete reproducibility package

- [ ] Confirm the demo entry-point filename and resolve duplicate `dehaze_fast.m` implementations.
- [ ] Verify that `Milk/a10.jpg` and `Milk/ref.jpg` are genuinely paired.
- [ ] Verify MATLAB/toolbox versions and run the demo end to end.
- [ ] Publish a manifest for all exact images in the reported experiments.
- [ ] Verify and document all metrics and include all helper scripts.
- [ ] Add benchmark drivers, baseline code/dependencies, and actual configurations.
- [ ] Add exact ablation drivers, configurations, and outputs.
- [ ] Add statistical scripts, input observations, methods, and outputs.
- [ ] Archive per-image metrics, processed images, raw summaries, and table mapping.
- [ ] Tag a release and make supporting data accessible under appropriate license terms.

## 14. Citation and attribution

Cite the associated manuscript (authors to insert the final verified bibliographic record), original dataset publication(s), and any external dehazing or comparison implementations used. Preserve license and attribution notices included in third-party components.

---

**Transparency:** This README was prepared from the user-supplied MATLAB script and a review of the visible GitHub repository file listing. It is an execution guide and reproducibility checklist, **not evidence that the missing benchmark, ablation, statistical data, or complete experimental results have already been released**.
