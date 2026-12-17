# Underwater Image Enhancement Using DCP, Mean Curvature Filtering and Guided Filtering

This repository contains MATLAB code for the proposed underwater image enhancement technique. The pipeline applies **dark channel prior (DCP) dehazing**, **base/detail decomposition**, **mean curvature filtering (MCF)** on the base layer, **base/detail recombination**, and **guided filtering**. The information below explains how to run the five Milk-subset images, reproduce the supplied implementation, and organize supporting experimental evidence.

**Repository:** https://github.com/vijaymadaan786/Underwater_image_Proposed_Technique

## 1. Dataset: Milk subset

The five input images selected from `TURBID_Dataset/Milk/` are:

1. `a10.jpg`
2. `a12.jpg`
3. `a14.jpg`
4. `a16.jpg`
5. `a18.jpg`

They should be stored in the path `TURBID_Dataset/Milk/` under the repository root. The original single-image demonstration reads `TURBID_Dataset/Milk/ref.jpg` as its reference. **Before computing reference-based metrics**, the user must verify from the dataset documentation whether that reference is valid for each of the five inputs. The existence of `ref.jpg` alone does not establish correct reference pairing.

| Image ID | Input file | Reference used for metrics |
| --- | --- | --- |
| a10 | `TURBID_Dataset/Milk/a10.jpg` | Verify correct reference; original demo uses `Milk/ref.jpg` |
| a12 | `TURBID_Dataset/Milk/a12.jpg` | Verify correct reference |
| a14 | `TURBID_Dataset/Milk/a14.jpg` | Verify correct reference |
| a16 | `TURBID_Dataset/Milk/a16.jpg` | Verify correct reference |
| a18 | `TURBID_Dataset/Milk/a18.jpg` | Verify correct reference |

For fully reproducible evaluation, add `dataset_manifest.csv` to the repository with dataset source/URL, dataset version, image ID, exact input path, verified reference path (or `none`), dimensions, preprocessing, and file checksums. If all five inputs genuinely share the same ground-truth `ref.jpg`, document that fact and its authoritative source explicitly.

## 2. Requirements and repository files

- MATLAB with **Image Processing Toolbox** for `imguidedfilter` and image I/O.
- `dehaze_fast.m` and any DCP helper functions required by it.
- `mean_curvature_filter.m` (or the equivalent local function from the original script).
- `main_calculate_metrics.m` and any functions it calls, if metrics are calculated.
- `Dark-Channel-Haze-Removal-master/` and `TURBID_Dataset/Milk/` folders.

Repository files listed on GitHub include `dehaze_clahe_with_metrics_fixed.m`, `dehaze_fast.m`, `mean_curvature_filter.m`, `main_calculate_metrics.m`, and the two folders above. **Specify the MATLAB release, toolbox version, OS, and exact function implementations used for the submitted paper** in the final experimental archive; those facts are not established by the provided code.

Suggested folder layout when adding the five-image runner supplied with this README:

```text
Underwater_image_Proposed_Technique/
  README.md
  dehaze_clahe_with_metrics_fixed.m
  dehaze_fast.m
  mean_curvature_filter.m
  main_calculate_metrics.m
  run_milk_five_images.m                  # Added five-image driver
  Dark-Channel-Haze-Removal-master/
  TURBID_Dataset/
    Milk/
      a10.jpg
      a12.jpg
      a14.jpg
      a16.jpg
      a18.jpg
      ref.jpg                          # Only if supplied and verified
  results/
    milk_five_images/                  # Automatically created by driver
```

## 3. How to run the five Milk images in MATLAB

**Step 1. Download the code.** Open the GitHub repository and select **Code > Download ZIP**, then extract the archive. Alternatively, clone the repository using Git.

**Step 2. Open MATLAB.** Set the MATLAB **Current Folder** to the extracted repository root.

**Step 3. Check the inputs.** Confirm that `a10.jpg`, `a12.jpg`, `a14.jpg`, `a16.jpg`, and `a18.jpg` are all inside `TURBID_Dataset/Milk/`. Keep the directory and filenames unchanged.

**Step 4. Check dependencies.** Confirm that `dehaze_fast`, `mean_curvature_filter`, and `imguidedfilter` can be found. In the MATLAB Command Window, you can use:

```matlab
which dehaze_fast -all
which mean_curvature_filter -all
which imguidedfilter -all
```

If multiple `dehaze_fast` implementations exist, select the version used in the published experiments; changing the path can change the actual method run.

**Step 5. Execute all five inputs.** Place `run_milk_five_images.m` (provided separately with this README) in the repository root, then execute:

```matlab
run_milk_five_images
```

The driver loops over `a10`, `a12`, `a14`, `a16`, and `a18` **in that order**. It applies the same pipeline and fixed parameter settings to each image. There is no need to edit the input filename and rerun the main script individually.

**Step 6. Inspect outputs.** The driver saves the following for each input under `results/milk_five_images/`:

- `a10_enhanced.png`, `a12_enhanced.png`, `a14_enhanced.png`, `a16_enhanced.png`, `a18_enhanced.png` for visual inspection.
- One `*_BaseLayer_MCF.png` file per input.
- One `*_raw.mat` file per input preserving unquantized `f_final` values for subsequent metric calculations.

The five-image driver is **new supporting code based on the supplied single-image workflow**, not a statement that this batch driver existed in the original GitHub release or was used to generate any previously reported table.

**Step 7. Calculate metrics with verified references.** By default, the driver sets `calculateMetrics = false`, since the five input/reference mappings have not been independently established. Once verified, set it to `true` and set `referencePath` appropriately. As written, that enables the **same** `Milk/ref.jpg` reference for all five files; use a per-image reference manifest and modify its lookup if references differ. Only then rerun and inspect each `*_metrics.mat` output. The metric function is invoked as:

```matlab
metricsr = main_calculate_metrics(ref, f_final);
```

The exact metric names, output ordering, definitions, toolbox/helper dependencies, handling of color, and any clipping or numeric scaling must be documented from the **actual implementation** of `main_calculate_metrics.m`. For reported tables, provide per-image values and ensure the aggregation rule matches the manuscript.

## 4. Processing steps and selected parameters

The following settings are taken directly from the supplied MATLAB demonstration and are applied unchanged across the five images in the provided batch driver:

| Stage | Process or parameter | Value |
| --- | --- | --- |
| Input | Loading and numeric conversion | `im2double(imread(...))` |
| DCP dehazing | `dehaze_fast` parameter 1 | `0.95` |
| DCP dehazing | `dehaze_fast` parameter 2 | `15` |
| Base layer | Definition | DCP-dehazed image |
| Detail layer | Definition | Input minus DCP-dehazed image |
| MCF | Iterations | `3` |
| MCF | Time step (`dt`) | `0.03` |
| MCF | Stabilization (`epsv`) | `1e-6` |
| Fusion | Combination | Enhanced base + residual detail |
| Guided filter | Neighborhood size | `[6 6]` |
| Guided filter | Degree of smoothing | `0.02^2` (`0.0004`) |

Execution order: **input image → DCP → base/detail decomposition → MCF of base → addition of enhanced base and detail → self-guided filtering → enhanced output**.

The provided MCF implementation estimates derivatives using `circshift`, which wraps at image boundaries. The driver saves PNG copies with value clipping to `[0,1]` for inspection, but also saves the raw `f_final` arrays separately. The original demo's metric call uses `f_final` before PNG quantization. State explicitly which representation is measured in any manuscript table.

## 5. Reproducing the benchmark comparisons

The Milk-subset driver reproduces the **proposed technique on the five named images**. It does not automatically run third-party baseline methods or reconstruct comparative manuscript tables. To reproduce every reported benchmark, the release must include:

1. All exact images used in the benchmark, including any non-Milk subsets, with a verified input/reference manifest.
2. A list of every compared algorithm and its source code or accessible implementation/model checkpoint, version, and license.
3. The actual parameter settings and preprocessing for **each method**, not only those of the proposed method.
4. A benchmark execution script and a configuration file linking each method to the corresponding images and table.
5. Saved enhanced results and per-image metrics for all methods, followed by summary values calculated using the same aggregation rules as the paper.

**Status:** Comparison-method names, their verified parameters, original result tables, and baseline outputs were not provided with the present request. They must be added from actual experiment records and cannot be reconstructed reliably from the five-image demo.

## 6. Reproducing ablation studies

Provide the exact ablation variants used in the manuscript alongside a driver that executes all variants with identical input images and consistent metric settings. For any ablation actually performed, document which stage was disabled or modified, the parameter values for remaining stages, and the matching output, metric table, and figure number.

An ablation configuration file should contain at least: `experiment_id`, `variant`, `images`, `DCP parameters`, `MCF status/iterations/dt`, `detail-fusion status`, `guided-filter status/parameters`, `output_directory`, and `manuscript_table`.

**Status:** The supplied code shows only the *complete pipeline*. It does not specify the actual manuscript ablation variants or their experimental outputs. Do not label hypothetical configurations as completed ablations.

## 7. Reproducing statistical analysis

For each statistical comparison reported in the manuscript or reviewer response, provide a statistical script plus the exact paired per-image metric records it analyzes. The documentation must identify:

- Exact test(s) performed, including hypotheses, significance level, and any multiple-testing correction.
- The measurement being tested and which images and methods supply the observations.
- How missing measurements or ties were handled, where relevant.
- Recomputed test statistics, p-values, and any post-hoc results actually reported.
- The corresponding manuscript table/figure and the script used to create the reported values.

**Status:** No statistical analysis script, statistical input data, or verified test configuration was supplied here. The batch driver does not perform statistical testing. Do not claim the statistical results are reproducible until the underlying data and scripts are deposited.

## 8. Linking manuscript tables to versioned outputs

To make the published results auditable, publish a versioned release with folders such as:

```text
experiments/
  dataset_manifest.csv
  benchmark_parameters.csv
  ablation_parameters.csv
  run_benchmark.m
  run_ablation.m
  run_statistics.m
results/
  release_v1/
    milk_five_images/
    benchmark_outputs/
    ablation_outputs/
    per_image_metrics.csv
    statistical_results.csv
    manuscript_table_mapping.csv
    run_environment.txt
```

Each row in `manuscript_table_mapping.csv` should identify **manuscript table/figure → experiment → dataset/sample IDs → algorithm/configuration → source commit → output and metrics file(s)**. Identify the exact Git commit or release tag used to produce the outputs; record dependencies, program versions, and processing-time measurement conditions if runtimes are published. For files distributed outside GitHub, provide stable links plus checksums and access rights.

The directory layout above is a **recommended reporting structure**, not a declaration that those materials are presently in the repository.


Authors should also supply the verified manuscript citation, original dataset source and license, acknowledgments for third-party code, and the permanent release/tag used in the published analysis.
