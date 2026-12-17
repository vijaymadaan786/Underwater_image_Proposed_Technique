# Underwater Image Dehazing Using Fast Dark Channel Prior and Mean Curvature Filtering

## 1. Overview

This repository contains the MATLAB implementation of the proposed underwater image dehazing and enhancement technique. The proposed approach combines Fast Dark Channel Prior (DCP), base-detail layer decomposition, Mean Curvature Filtering (MCF), and Guided Filtering to improve underwater image visibility and preserve important image details.
---

## 2. Repository Structure

The repository contains the MATLAB implementation, supporting functions, and experimental input data.

| File/Folder | Description |
|---|---|
| `Dehaze_with_fixed.m` | Main MATLAB implementation of the proposed underwater image dehazing technique. It performs DCP dehazing, base-detail decomposition, MCF-based base-layer enhancement, image fusion, and guided filtering. |
| `main_calculate_metrics.m` | MATLAB script/function for calculating quantitative image quality assessment metrics between the reference image and the enhanced image. |
| `Dark-Channel-Haze-Removal-master/` | Supporting implementation of the Fast Dark Channel Prior dehazing algorithm. |
| `TURBID_Dataset/` | Contains the underwater input images and their corresponding reference images used for experimental evaluation. |

---

## 3. Software Requirements

The implementation requires:

- MATLAB.
- Image Processing Toolbox.
---

## 4. Dataset Description

The experiments are conducted using the TURBID underwater image dataset.

The repository uses the Milk category of the TURBID dataset for the reported experimental evaluation.

The five input images considered in the experiments are:

| Experiment | Input Image | Reference Image |
|---|---|---|
| Dataset 1 | `a10.jpg` | Corresponding reference image |
| Dataset 2 | `a12.jpg` | Corresponding reference image |
| Dataset 3 | `a14.jpg` | Corresponding reference image |
| Dataset 4 | `a16.jpg` | Corresponding reference image |
| Dataset 5 | `a18.jpg` | Corresponding reference image |

The input images are located in:

`TURBID_Dataset/Milk/`

The corresponding reference images should be placed in a separate reference directory or maintained using the actual naming convention provided with the dataset.

**Dataset correspondence:** Each input image must be evaluated against its own corresponding reference image. The same reference image must not be used for all five inputs unless that is how the original dataset is defined.

---

## 5. Installation and Execution Procedure

### Step 1: Download the Repository

Clone or download the repository:

```bash
git clone https://github.com/vijaymadaan786/UnderwaterimageProposed_Technique.git
```

Extract the downloaded repository if ZIP format is used.

### Step 2: Open MATLAB

Open MATLAB and set the repository directory as the current working directory.

Alternatively, navigate to the downloaded repository folder through MATLAB.

### Step 3: Add the Supporting Directory

Execute the following command:

```matlab
addpath("Dark-Channel-Haze-Removal-master\");
```

This adds the supporting Fast DCP implementation to the MATLAB search path.

### Step 4: Execute the Main Program

Open the following file:

`Dehaze_with_fixed.m`

Run the script to execute the proposed dehazing and enhancement procedure.

The main script performs the complete processing sequence:

1. Reads the input underwater image.
2. Applies Fast DCP dehazing.
3. Extracts the base and detail layers.
4. Applies Mean Curvature Filtering to the base layer.
5. Combines the enhanced base layer and detail layer.
6. Applies Guided Filtering.
7. Displays and saves the final enhanced image.

### Step 5: Evaluate the Results

Open and execute:

`main_calculate_metrics.m`

Provide the corresponding reference image and final enhanced image as inputs to calculate the quantitative evaluation metrics.

---

## 6. Running the Proposed Method on All Five Images

The main demonstration script is initially configured to process image `a10.jpg`. To reproduce the experiments on all five images, the input filename must be changed accordingly.

### 6.1 Changing the Input Image

In `Dehaze_with_fixed.m`, locate the input image reading statement:

```matlab
hazy_img = im2double(imread( ...
    "TURBID_Dataset/Milk/a10.jpg"));
```

Change only the image filename according to the required experiment.

| Experiment | Image filename |
|---|---|
| Dataset 1 | `a10.jpg` |
| Dataset 2 | `a12.jpg` |
| Dataset 3 | `a14.jpg` |
| Dataset 4 | `a16.jpg` |
| Dataset 5 | `a18.jpg` |

For example, to execute the method on Dataset 2, replace:

```matlab
hazy_img = im2double(imread( ...
    "TURBID_Dataset/Milk/a10.jpg"));
```

with:

```matlab
hazy_img = im2double(imread( ...
    "TURBID_Dataset/Milk/a12.jpg"));
```

Similarly, replace `a10.jpg` with `a14.jpg`, `a16.jpg`, or `a18.jpg` to execute the remaining experiments.

**Note:** The processing parameters should remain unchanged when reproducing the original five-image experimental evaluation. This ensures that the same configuration is applied to every image.

### 6.2 Recommended Output Naming

To maintain correspondence between the input images and experimental results, save the enhanced images using their original image identifiers.

For example:

```matlab
imwrite(f_final, ...
    'Final_Enhanced_Results/a10_enhanced.png');
```

For the remaining images, use:

```text
a10_enhanced.png
a12_enhanced.png
a14_enhanced.png
a16_enhanced.png
a18_enhanced.png
```

This naming convention helps identify the output corresponding to each input image.

---

## 7. Parameter Configuration

The proposed method contains parameters controlling DCP dehazing, Mean Curvature Filtering, and Guided Filtering.

The default parameter settings used in the supplied implementation are described below.

### 7.1 Fast Dark Channel Prior Parameters

The following statement is used in the main MATLAB script:

```matlab
dehazed_img = dehaze_fast(hazy_img, 0.95, 15);
```

| Parameter | Value | Description |
|---|---:|---|
| Omega | 0.95 | Controls the haze-removal strength in the Fast DCP implementation. |
| Window size | 15 | Defines the local window size used by the DCP implementation. |

To modify these parameters, change the second and third arguments of `dehaze_fast()`.

### 7.2 Mean Curvature Filtering Parameters

The Mean Curvature Filtering stage is controlled by the following parameters:

```matlab
iters = 3;
dt = 0.03;

enhanced_baselayer = mean_curvature_filter( ...
    base_layer, iters, dt);
```

| Parameter | Default value | Description |
|---|---:|---|
| `iters` | 3 | Number of iterations of mean curvature evolution. |
| `dt` | 0.03 | Time-step size controlling the evolution at each iteration. |
| `epsv` | 1e-6 | Small numerical stabilization constant used in the curvature calculation. |

**Changing the number of iterations:**

To increase the number of filtering iterations, modify:

```matlab
iters = 3;
```

For example:

```matlab
iters = 5;
```

This applies five iterations of mean curvature filtering instead of three.

**Changing the time step:**

To modify the time-step size, change:

```matlab
dt = 0.03;
```

For example:

```matlab
dt = 0.02;
```

A smaller time step produces a smaller evolution update per iteration, whereas a larger time step produces a larger update.

Both parameters can be modified independently. However, the default configuration (`iters = 3` and `dt = 0.03`) must be retained when reproducing the reported results.

### 7.3 Guided Filtering Parameters

The guided filtering stage uses:

```matlab
r = 6;
eps = 0.02^2;

f_final = imguidedfilter(f, f, ...
    'NeighborhoodSize', [r r], ...
    'DegreeOfSmoothing', eps);
```

| Parameter | Default value | Description |
|---|---:|---|
| `r` | 6 | Controls the guided filter neighborhood size. |
| `eps` | 0.0004 | Degree of smoothing used for edge-preserving refinement. |

These parameters can be modified to investigate their influence on the final enhanced image.

---

## 8. Quantitative Performance Evaluation

The file `main_calculate_metrics.m` is used for quantitative evaluation of the enhanced underwater images.

The evaluation requires two inputs:

1. Reference image.
2. Final enhanced image.

The metric calculation must use the corresponding reference and enhanced image pair for each experiment.

For example:

| Experiment | Reference | Enhanced image |
|---|---|---|
| Dataset 1 | Reference for a10 | a10_enhanced.png |
| Dataset 2 | Reference for a12 | a12_enhanced.png |
| Dataset 3 | Reference for a14 | a14_enhanced.png |
| Dataset 4 | Reference for a16 | a16_enhanced.png |
| Dataset 5 | Reference for a18 | a18_enhanced.png |

The metric-calculation script should retain the exact metric definitions and implementation used to generate the manuscript's experimental tables.

The calculated values should be exported and stored with the corresponding image identifiers to maintain reproducibility and traceability.

---

## 10. Experimental Configuration and Ablation Studies

For reproducibility, each experimental configuration should be documented separately.

### 10.1 Main Experimental Configuration

The default configuration used for the proposed method is:

| Component | Parameter | Value |
|---|---|---:|
| Fast DCP | Omega | 0.95 |
| Fast DCP | Window size | 15 |
| MCF | Iterations | 3 |
| MCF | Time step | 0.03 |
| Guided Filter | Neighborhood size | [6 6] |
| Guided Filter | Degree of smoothing | 0.02² |

### 10.2 Ablation Study

The ablation experiments should be documented by specifying which component is removed or modified in each variant.

The following experimental variants can be used to organize the ablation evaluation, provided they correspond to the actual experiments performed:

| Variant | Experimental configuration |
|---|---|
| Full proposed method | Complete pipeline with DCP, base-detail decomposition, MCF, fusion, and guided filtering. |
| Without MCF | Base layer is used without mean curvature filtering. |
| Without detail component | Only the enhanced base layer is retained. |
| Without guided filtering | Guided filtering is omitted after image fusion. |

The same input images, reference images, and evaluation metrics should be used for all ablation variants.

The ablation results should be stored separately from the main experimental results.

---

## 11. Statistical Analysis and Benchmark Comparisons

For complete reproducibility of the manuscript's benchmark comparisons, the statistical evaluation should be maintained separately from the main dehazing implementation.

The repository should include the actual MATLAB scripts used for:

- Benchmark comparison across the evaluated methods.
- Dataset-wise metric aggregation.
- Friedman statistical testing.
- Post-hoc analysis, if performed.
- Confidence interval and standard deviation calculations.
- Generation of comparative tables and statistical plots.

The statistical analysis must use the same experimental observations and dataset-wise results reported in the manuscript and supplementary material.

The benchmark and statistical analysis scripts should be provided as separate MATLAB files, with their input data, parameter settings, and output descriptions documented.

---

## 12. Experimental Output Organization

To maintain a clear relationship between the implementation and the reported experimental results, the following directory structure is recommended:

```text
Experimental_Results/
│
├── Main_Results/
│   ├── a10_enhanced.png
│   ├── a12_enhanced.png
│   ├── a14_enhanced.png
│   ├── a16_enhanced.png
│   └── a18_enhanced.png
│
├── Ablation_Results/
│   ├── Full_Method/
│   ├── Without_MCF/
│   ├── Without_Detail/
│   └── Without_Guided_Filter/
│
├── Metric_Results/
│   └── Quantitative_Metrics.xlsx
│
└── Statistical_Analysis/
    ├── Friedman_Test/
    ├── Confidence_Intervals/
    └── Comparative_Analysis/
```

The output directories should contain the actual generated experimental files. The filenames should be consistent with the image identifiers and experimental configurations.

---

## 13. Reproducibility Guidelines

To reproduce the main experimental results:

1. Download the complete repository.
2. Install MATLAB and the required Image Processing Toolbox.
3. Add the Fast DCP supporting directory to the MATLAB path.
4. Open `Dehaze_with_fixed.m`.
5. Select the required input image (`a10.jpg`, `a12.jpg`, `a14.jpg`, `a16.jpg`, or `a18.jpg`).
6. Retain the default parameter configuration for reproducing the reported results.
7. Execute the main MATLAB script.
8. Save the enhanced output using the corresponding image identifier.
9. Execute `main_calculate_metrics.m` using the matching reference and enhanced image.
10. Repeat the procedure for all five input images.

For ablation studies and statistical comparisons, execute the corresponding experimental scripts and use the documented configurations and saved metric results.

**Reproducibility note:** The default parameter settings listed in this README correspond to the supplied main MATLAB implementation. Additional benchmark, ablation, and statistical results should be included in the repository as executable scripts and supporting data before claiming that those experiments can be independently reproduced.

---

## 14. Code Availability

The MATLAB implementation and supporting experimental resources are publicly available at:

GitHub Repository:

https://github.com/vijaymadaan786/UnderwaterimageProposed_Technique

The repository is intended to facilitate independent verification and reproduction of the proposed underwater image dehazing and enhancement method.
