---
layout: single
published: true
mathjax: true
title: "Beyond PNG: Native Numerical Image Export with TINTOlib"
date: 2026-12-11
last_modified_at: 2026-12-11
permalink: /blog/2026/12/13-tintolib-native-image-export/
author_profile: true
read_time: true
share: true
related: true
classes: wide-blog-post
category: "TINTOlib"
categories:
  - TINTOlib
  - Synthetic Images
  - Tabular-to-Image
  - APIs
tags:
  - "PNG"
  - "NPY"
  - "BOTH export"
  - "Manifest"
  - "Numerical export"
  - "TINTOlib 1.4.1"
description: "Explore native PNG, NPY and dual synthetic image export in TINTOlib 1.4.1, with reproducible manifests, encoder-specific numerical contracts and leakage-free examples."
excerpt: "Learn to export synthetic images as PNG and native NumPy arrays, pair the files by sample identity, and understand when their numerical semantics differ."
image: "/images/Blog/2026-12-11-13-tintolib-native-image-export.png"
header:
  teaser: "/images/Blog/2026-12-11-13-tintolib-native-image-export.png"
post_number: 13
short_title: "Native numerical image export"
series: files
topics:
  - "PNG, NPY and scales"
  - "API and migration"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4 · Native Image Export · Numerical Processing</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Beyond PNG</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Native numerical image export, paired PNG/NPY manifests and reproducible raster inspection.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">PNG</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">NPY</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">BOTH</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Manifests</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2026-12-11-13-tintolib-native-image-export.png" alt="Conceptual tabular-to-image workflow with paired PNG and NPY exports" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
  </div>
</div>

---

## Tutorial metadata

- **Author:** Manuel Castillo-Cara, PhD
- **Affiliation:** Dpt. of Artificial Intelligence, Universidad Nacional de Educación a Distancia (UNED), Spain
- **Role:** Researcher, Professor, and TINTOlib Python Library Developer
- **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) unless otherwise stated. The TINTOlib package has its own license.
- **Software:** [TINTOlib (latest stable release)](https://pypi.org/project/TINTOlib/). Demonstrations and recorded outputs verified with version 1.4.1.
- **Official documentation:** [English (latest)](https://tintolib.readthedocs.io/en/latest/) · [Spanish (latest)](https://tintolib.readthedocs.io/es/latest/).
- **Level:** Intermediate / Advanced.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2026-12-11-13-tintolib-native-image-export.ipynb).

> **Evidence status.** The cover and Figures 1–3 are conceptual illustrations of the documented export contract, not literal numerical arrays. Figures 4–5 are the actual saved outputs of the companion notebook, executed with TINTOlib 1.4.1 on 48 TRAIN and 16 VALIDATION observations (seed 42). All 12 original code cells completed without a recorded error; the final receipt reports `EXPORT_CHECKS_COMPLETED`. The installation instructions now target the latest compatible stable release, but the retained outputs document the original 1.4.1 execution, not a new run under a later release. Section 13.1 separately discusses qualitative observations from ongoing research on synthetic-image morphology and numerical representation; they are not results of this teaching notebook or a validation of the library release.

---

> **Series note — Part II of VII.** This article continues **TINTOlib 1.4 — Advanced Synthetic Image Encoding and Numerical Image Processing**. [Tutorial 12 — From BIE to Correlated BIE](/blog/2026/12/12-tintolib-bie-cbie/) explained how a binary representation can be reorganized without changing individual bit rows. Here we focus on how synthetic images are exported and identified. Tutorial 14 will examine pixel values, precision and data types in greater depth.

## Video overview


{% assign t13_video = site.static_files | where: "path", "/video/Blog/2026-12-11-13-tintolib-native-image-export.mp4" | first %}
{% if t13_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2026-12-11-13-tintolib-native-image-export.png" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2026-12-11-13-tintolib-native-image-export.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2026-12-11-13-tintolib-native-image-export.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to select a native export format in TINTOlib (introduced or extended in release 1.4.1), identify which encoders support it, trace the same observation across PNG and NumPy files, and check the numerical and spatial meaning of the resulting arrays. You will also learn to distinguish image storage from image representation and to preserve the alignment of visual and tabular inputs without introducing data leakage.

## 1. Why move beyond PNG?

A synthetic image generated from tabular data is not merely a picture. It is an intermediate representation that may become the input of a convolutional network, Vision Transformer or hybrid neural architecture. A visual file is useful for inspection, but a numerical learning pipeline must also know the array's shape, dtype, range, channel layout and correspondence with the original observation. The research line behind TINTOlib investigates these spatial encodings across a range of tabular learning tasks; an export format is one component of the experimental recipe, not a new encoding algorithm.

PNG is a lossless image format with respect to the pixels that have already been rendered. This is different from saying that PNG preserves the pre-rendering scalar raster. A continuous-valued matrix may first be normalized for display, mapped to a colormap and represented by discrete channel values. Saving those channel values without further compression loss does not recover the preceding numerical transformations.

NumPy's `.npy` format stores a numerical array together with information needed to reconstruct its shape and dtype. TINTOlib 1.4.1 uses this format to expose the native raster contracts of seven encoders. A native NPY is not necessarily a floating-point array: BIE stores binary intensities in `uint8`, and Clusters defaults to quantized `uint8` as well. Conversely, an NPY obtained by decoding an existing PNG contains the decoded pixels, not necessarily the array before rendering. The extension alone does not determine the representation.

For a fixed fitted encoder and observation **x**, write **R** for the native raster at the requested spatial resolution. The visual representation can be expressed conceptually as

$$
P = Q\bigl(C(S(R))\bigr),
$$

where **S** represents any rendering scale, **C** a colormap or channel mapping and **Q** conversion to discrete pixel levels. This is a conceptual decomposition, not a universal formula for every encoder. In particular, Clusters may already construct a quantized raster and BIE already has discrete binary values. The native NPY writer stores the array selected by the method's own contract. The task is to keep both branches and their meanings explicit, rather than to assume that the composition above can always be inverted.

## 2. What is new in TINTOlib 1.4.1?

The five mapping-based encoders already accepted single-format NPY export before version 1.4.1. The release extends the native export capabilities in two directions: BIE/cBIE and Clusters now support NPY, and all seven capable classes support paired export using `format="both"`. This distinction is important when migrating existing scripts. The new release is not the first version to support any NPY export, nor does it introduce native NPY for every class in the library.

| Capability | Before 1.4.1 | In 1.4.1 |
| :--- | :--- | :--- |
| Single PNG | All twelve classes | All twelve classes; default preserved |
| Single NPY | Five mapping encoders | Seven classes, including BIE and Clusters |
| Paired PNG and NPY | Not supported natively | `format="both"` in seven classes |
| Paired sample manifest | Not part of single exports | `image_exports.csv` for dual mode |
| Clusters numerical dtype | PNG raster | `npy_dtype="uint8"` or `"float64"` with numerical export |

The `format` option is passed to the encoder constructor. It selects the output contract rather than a new fitting algorithm. In dual mode one per-sample rasterization supplies both writers; a separate fit for PNG and NPY is not required. This is especially useful when the encoder contains a learned geometry or stochastic fitting procedure. Running independent fits for the two formats would introduce an avoidable source of variation unless they are controlled explicitly.

A model should use the same fitted representation across its training and held-out data. Dual export is a convenient way to inspect both file types for each observation under that fixed representation. It is not a guarantee of prediction invariance under switching from one file type to another.

![One fitted encoder, one sample raster and paired PNG and NPY branches](/images/Blog/2026-12-11-13-export-pipeline.png)

*(Figure 1. Conceptual dual export: fit preprocessing and encoder state on TRAIN; reuse the state for all observations. The two files share sample identity, not necessarily numerical values.)*
## 3. Native export capabilities across all twelve classes

The complete capability matrix below is specific to the published TINTOlib 1.4.1 release. The five `MappingMethod` subclasses expose scalar native arrays; BIE has its binary representation; Clusters has a method-specific numerical contract. The other five classes do not expose a native `format` argument. A later tutorial will use the separate conversion APIs to turn their rendered PNG pixels into NumPy arrays.

| Encoder | Default PNG rendering | Native NPY | `both` | Positions CSV |
| :--- | :--- | :--- | :---: | :---: |
| TINTO | Matplotlib `binary` | `float64`, HW | Yes | Yes |
| IGTD | Matplotlib `gray` | `float64`, HW | Yes | Yes |
| REFINED | Matplotlib `viridis` | `float64`, HW | Yes | Yes |
| DeepInsight | Matplotlib `gray` | `float64`, HW | Yes | Yes |
| Fotomics | Matplotlib `gray` | `float64`, HW | Yes | Yes |
| BIE / cBIE | Matplotlib `gray`, fixed limits 0 and 1 | `uint8`, HW | Yes | No |
| Clusters | Pillow L or RGB | `uint8` / `float64`, HW or HWC | Yes | No |
| BarGraph | Pillow L | — | No | No |
| DistanceMatrix | Pillow L | — | No | No |
| Combination | Pillow RGB | — | No | No |
| FeatureWrap | Matplotlib `gray` | — | No | No |
| SuperTML | Pillow RGB | — | No | No |

Here HW denotes a two-dimensional array with height and width; HWC adds a trailing channel axis. Matplotlib's mapping-encoder PNG writer yields RGBA even when the colormap looks grayscale. Clusters writes monochrome L or RGB depending on the algorithm. Its RGB `mixMethod` output is not the same as the rendered RGBA image of a scalar mapping encoder. These layouts will become particularly important when loading arrays for deep learning.

![Capability matrix for all twelve encoder classes](/images/Blog/2026-12-11-13-native-capabilities.png)

*(Figure 2. Native export capabilities in TINTOlib 1.4.1. Conceptual table derived from the fixed documentation and implementation.)*
## 4. The export parameters and lifecycle

| Parameter | Where available | Default | Interpretation |
| :--- | :--- | :--- | :--- |
| `format` | TINTO, IGTD, REFINED, DeepInsight, Fotomics, BIE, Clusters | `"png"` | `"png"`, `"npy"` or `"both"`; keyword-only for BIE and Clusters |
| `zoom` | Five mapping classes, BIE, BarGraph, DistanceMatrix, Combination, FeatureWrap | `1` | Spatial enlargement; mapping classes and BIE repeat spatial cells |
| `cmap` | Five mapping classes | Method-specific | PNG colormap only; no effect on native NPY values |
| `npy_dtype` | Clusters only, keyword-only | `"uint8"` | `"float64"` requires `format="npy"` or `"both"` |
| `problem` | Encoder lifecycle | `"classification"` (effective) | Classification, regression or unsupervised input |
| `data` | `fit`, `transform`, `fit_transform` | Required | Numeric DataFrame or CSV path string; numeric target last for supervised problems |
| `folder` | `transform`, `fit_transform` | Required | Use separate output directories for each split and each run |

Clusters and SuperTML do not expose `zoom`; do not pass it indiscriminately to all classes. The five PNG-only constructors do not expose `format`, and manually setting their instance format to `"npy"` or `"both"` is not a supported way to enable native export. It is rejected by the export validation in 1.4.1.

The common lifecycle is straightforward: `fit` learns the preprocessing and encoder state; `transform` uses that state and writes the artifacts; `fit_transform` combines both operations. These methods are export-oriented, so they do not return a matrix of images. Use the resulting files and CSVs. A convenient `fit_transform` call is appropriate for a training-only dataset, but it should not be applied independently to validation data when the same representation is required.

The training and validation frames must contain the same feature schema in the same order. Supervised frames carry a numeric target as the final column. Classification class IDs should be suitable integers because they also define directory names. Regression uses a continuous target; unsupervised data contains only features. Preserve any external source identifier separately rather than letting it become an unintended feature.

## 5. Output directories, CSVs and sample identity

Single-format exports retain the familiar structure. If a classification sample at position zero belongs to class zero, the corresponding relative path is `00/000000.png` or `00/000000.npy`. In dual mode, the same sample has two relative paths with the same class subfolder and filename stem:

```text
output/
  png/00/000000.png
  npy/00/000000.npy
  classification.csv
  image_exports.csv
  features_positions.csv   # MappingMethod only
```
The problem CSV is named `classification.csv`, `regression.csv` or `unsupervised.csv`. Its columns are `images`, `values` and the original feature columns. `values` holds the target; in unsupervised mode it is generally empty, while TINTO and Clusters use a zero placeholder. The placeholder is not a learned label. In dual mode the `images` column points to the PNG, preserving the legacy path expected by consumers of the problem CSV. The numerical counterpart is located using `image_exports.csv`:

```csv
sample_index,png,npy
0,png/00/000000.png,npy/00/000000.npy
```
The zero-based `sample_index` refers to the order in the data passed to that export, not the original pandas index or a global subject ID. Two independent export folders may each contain a sample with index zero; a reliable dataset key therefore includes the split and export identity. If the original index or external ID is needed, keep a separate lineage table. For regression and unsupervised exports, the relative directory is `images/` rather than a class-specific folder: for example, `png/images/000000.png` and `npy/images/000000.npy`.

Only the five mapping-based classes write `features_positions.csv`. Its columns are `feature`, `row` and `column`, referring to the encoder grid **before zoom**. It is a feature-to-grid mapping, not a manifest of observations. BIE/cBIE and Clusters do not generate that CSV in this release. Do not invent a feature-coordinate export for them, and do not assume that a mapping CSV implies one distinct pixel per feature: different attributes may share a location.

![Dual classification directory structure and the two CSV schemas](/images/Blog/2026-12-11-13-dual-export-tree.png)

*(Figure 3. Illustrative dual-output tree and manifest for sample 0 in class 0. Regression and unsupervised output use an images subdirectory. Positions CSV is exclusive to mapping methods.)*
## 6. A reproducible teaching dataset

Install or upgrade to the latest compatible stable TINTOlib release from PyPI in a clean environment:

```bash
python -m pip install --upgrade TINTOlib
python -m pip install jupyter matplotlib pillow packaging
```

In Jupyter or Colab, use `%pip install --upgrade TINTOlib` in the active notebook environment. Restart the kernel if the package was previously imported, then run the checks. The notebook records the actual installed version; its displayed results were produced with 1.4.1. For exact historical reproduction, use the recorded 1.4.1 environment rather than assuming later releases are numerically identical. Consult the [latest official documentation](https://tintolib.readthedocs.io/en/latest/) for the current API. The capability tables in this article describe the documented 1.4.1 baseline.
The complete notebook is self-contained and records the installed package versions. It creates a new run directory, rather than overwriting a previous export. It independently reconstructs the six-feature teaching dataset introduced in Tutorial 12, with two latent factors and a binary and continuous target. No historical experiment or private dataset is accessed. The split uses seed 42 with 48 TRAIN and 16 VALIDATION observations. All preprocessing, mapping and clustering state is fitted on TRAIN. The validation data demonstrates out-of-sample export; it is not used to select a model or hyperparameter.

The example uses the same feature rows in three distinct input contracts: classification, regression and unsupervised. The source identifier is held outside the features. The three tasks here are chosen to illustrate the corresponding directory and CSV conventions, not to compare learning algorithms by predictive performance.

The core helper below calls `fit` once on the selected training frame, and writes each split to a fresh directory. Its variables are defined in the notebook's environment and dataset cells. The complete notebook also provides `audit_export` and `audit_splits`, which check the contents of the resulting artifacts rather than relying on filename sorting.

```python
def export_splits(encoder, problem, name):
    """One fit on TRAIN; reuse the fitted encoder for each split."""
    training = frames[problem]["TRAIN"]
    encoder.fit(training)
    roots = {}
    for split, frame in frames[problem].items():
        root = RUN / name / split.lower()
        assert not root.exists()
        encoder.transform(frame, str(root))
        roots[split] = root
    return roots
```
The audit checks the problem CSV row count, feature order and numeric values; verifies that the target matches the corresponding input (when present); checks unique relative paths and sample indices; loads arrays with `allow_pickle=False`; and checks file existence and dtype/shape in the method-specific cells. Numeric values read back from CSV are checked within a small explicit tolerance because decimal serialization is distinct from binary array storage. Paired NPY and PNG checks use exact element-wise comparisons where the encoder contract supports them.

## 7. Single and paired export with BIE

Binary Image Encoding is a useful first example because the native array has a particularly simple contract: HW, `uint8`, levels 0 and 255. To isolate file format, the notebook uses classic BIE (`correlated=False`) and otherwise identical settings for three independently created encoder instances. The first omits `format` to illustrate the default; the other two request NPY and BOTH. The previous tutorial explained how supervised cBIE changes the row order, so this time we hold that aspect fixed.

```python
bie_models = {
    "png": BIE(problem="classification", precision=32,
               correlated=False, zoom=1),
    "npy": BIE(problem="classification", precision=32,
               correlated=False, zoom=1, format="npy"),
    "both": BIE(problem="classification", precision=32,
                correlated=False, zoom=1, format="both"),
}
bie = {}
for fmt, encoder in bie_models.items():
    roots = export_splits(encoder, "classification", f"bie_{fmt}")
    bie[fmt] = audit_splits(roots, "classification", fmt)
```
For each split, the executed notebook compared the single-format NPY with the paired NPY and the single-format PNG with the decoded paired PNG. At fixed BIE preprocessing and precision, the native numerical shape for six features is `(6, 32)` per observation. The decoded PNG has shape `(6, 32, 4)` (RGBA). Its first three channels reproduced the binary intensity matrix exactly, and alpha was opaque for every observation in both splits. The equality is between decoded pixel arrays, not between compressed PNG file bytes or metadata.

```python
pair = bie["both"]["VALIDATION"]
np.testing.assert_array_equal(pair["png"], bie["png"]["VALIDATION"]["png"])
np.testing.assert_array_equal(pair["npy"], bie["npy"]["VALIDATION"]["npy"])
assert pair["npy"].dtype == np.uint8
assert pair["npy"].shape == (16, 6, 32)
for channel in range(3):
    np.testing.assert_array_equal(pair["png"][..., channel], pair["npy"])
assert (pair["png"][..., 3] == 255).all()
```
**Observed result (1.4.1):** all 48 TRAIN and 16 VALIDATION observations passed the exact single/dual BIE comparisons. These checks concern decoded arrays and do not establish equivalence for all encoders. A lossless binary example is especially helpful because it separates the representation itself from the wrapper used to store and decode it.

## 8. A scalar native raster with TINTO

The second example uses a mapping-based encoder, TINTO. Here the representation differs fundamentally from the binary example. The underlying matrix contains floating-point scalar values and the PNG branch maps them to a colormap. The example uses a regression problem, 20 pixels per side, no blur, default PCA, a spatial zoom of two and an explicit `viridis` colormap.

```python
# MappingMethod example: a regression table with the same X rows.
# PCA is TINTO's default. No blur; an explicit zoom of 2.
mapper = TINTO(problem="regression", pixels=20, blur=False, zoom=2,
               cmap="viridis", random_seed=SEED, format="both")
roots = export_splits(mapper, "regression", "tinto_both")
tinto = audit_splits(roots, "regression", "both", mapping=True)
```
The fitted mapping is determined on TRAIN. `cmap` affects the rendered PNG only: changing this option does not change the stored native `float64` values of the mapping raster. The colormap and per-image Matplotlib display scaling can alter the interpretation of a PNG across observations even though the native scalar arrays are preserved. In particular, zero-valued background, extrema, color polarity and rendering range must be interpreted according to the method, rather than assuming that a decoded channel is a scalar feature value.

The mapping CSV contains pre-zoom coordinates. A zoom factor of two repeats every spatial cell twice along each axis. For a base grid with height **H** and width **W**, the zoomed grid has dimensions

$$
H_z=zH,\qquad W_z=zW.
$$

A base coordinate with zero-based row **r** and column **c** occupies the block of rows from zr to zr + z − 1 and columns from zc to zc + z − 1. The native NPY already includes the zoom. Applying zoom a second time during loading would silently change the representation. The executed notebook confirmed the 40 × 40 output, exact repeated blocks and equality of the coordinate CSV between TRAIN and VALIDATION. In this fitted example, `proxy` and `signal` share the pre-zoom coordinate (row 15, column 12): the six features occupy five distinct assigned grid positions. Under this unblurred TINTO recipe, a later write can overwrite an earlier value at a coincident coordinate. The NPY preserves the raster after that encoding step, not the separate values of every original feature. Zoom repeats the resulting cells without adding information or resolving the collision. This is a structural observation, not an estimate of predictive information loss.

## 9. Native Clusters output: quantized or pre-quantization?

Clusters is an instance-centric encoder: it produces a representation from the observation's relationship to fitted latent structures. In this example, K-means learns four centroids on TRAIN. The distances to centroids and fitted intensity scaling produce a small monochrome raster. The `n_clusters` value is fixed, not selected by a new search. The problem is `unsupervised`, so the input excludes the target column entirely.

The native export behavior is different from the five mapping encoders. In Clusters, `npy_dtype="uint8"` is the default and stores the quantized raster used by the PNG writer. An explicit `npy_dtype="float64"` with numerical or dual export stores values before clipping and rounding. Those values follow the fitted intensity scaling and can extend outside [0, 255] on holdout observations. The float array is an encoded raster, not a restoration of the original tabular data.

```python
cluster_models = {
    "uint8": Clusters(problem="unsupervised", algorithm="kmeans",
                      n_clusters=4, random_seed=SEED, n_init=10,
                      format="both"),
    "float64": Clusters(problem="unsupervised", algorithm="kmeans",
                        n_clusters=4, random_seed=SEED, n_init=10,
                        format="both", npy_dtype="float64"),
}
clusters = {}
for kind, encoder in cluster_models.items():
    roots = export_splits(encoder, "unsupervised", f"clusters_{kind}")
    clusters[kind] = audit_splits(roots, "unsupervised", "both", xonly_zero=True)
```
The notebook fits these two small independent configurations on the same X-only training split. It verifies the pixel contract *within each pair* rather than assuming that independently fitted models are numerically identical. In the executed 1.4.1 notebook, the decoded L-mode PNG equalled the native uint8 array exactly for every observation in the first configuration. In the second configuration, the PNG exactly matched the result of quantizing that pair's native float array:

$$
Q(a)=\operatorname{uint8}\left(\operatorname{clip}(\operatorname{rint}(a),0,255)\right).
$$

Both within-pair checks passed for all 48 TRAIN and 16 VALIDATION observations. The observed validation float64 range was approximately 4.793596 to 229.284111, whereas the validation uint8 configuration ranged from 5 to 229. These two configurations were fitted separately, so the exact equality assertion is within each paired export, not between the independently fitted float64 and uint8 arrays. The observed validation range does not demonstrate a substantial out-of-range clipping case; the tiny TRAIN overshoot above 255 is floating-point roundoff. Rounding and clipping may lose information; the storage choice does not establish a performance advantage. The following tutorial will investigate dtype and channel semantics more thoroughly, and Tutorial 16 will distinguish global scaling, clipping and quantization in a dedicated example.

## 10. Inspecting the actual native and rendered outputs

The notebook selected validation row zero before inspecting any synthetic image. Its observed source ID is **1266**, shared across BIE, TINTO and Clusters because all three input contracts use the same split lineage. Figure 4 displays four real pairs, one per configuration. Native float arrays are visualized using a colormap solely for inspection, with their own colorbars; the decoded PNG is displayed as stored. Native uint8 grayscale arrays use the fixed [0, 255] display interval. No visual difference across algorithms establishes an improvement in the predictive task, and the methods need not share geometry, intensity semantics or channel count.

{% assign t13_f04 = site.static_files | where: "path", "/images/Blog/2026-12-11-13-native-pairs.png" | first %}
{% if t13_f04 %}
![Real paired native NPY and decoded PNG examples for BIE, TINTO and Clusters](/images/Blog/2026-12-11-13-native-pairs.png)

*(Figure 4. Source ID 1266, the pre-specified validation observation, under four export configurations. Native arrays and decoded PNGs are displayed with their actual shapes and dtypes/modes. The display colormaps of native float arrays are for visualization only. Generated by the executed notebook with TINTOlib 1.4.1.)*
{% else %}
*Figure 4 was generated by the executed notebook and is available in the accompanying figure package.*
{% endif %}
The second output figure focuses on the TINTO coordinate contract. The unzoomed view is obtained by subsampling one cell from each verified repeated block in the native 40 × 40 array. Feature positions are read from the CSV; the zoomed positions are marked at the centers of the corresponding blocks. Coincident feature coordinates may overlap, and the table retains each feature's identity. Both scalar views use the same display limits. The coordinate table shows the coincident `proxy` and `signal` assignments. With zoom 2, this position becomes a single repeated 2 × 2 block at rows 30–31 and columns 24–25, rather than two independent feature locations.

{% assign t13_f05 = site.static_files | where: "path", "/images/Blog/2026-12-11-13-mapping-zoom.png" | first %}
{% if t13_f05 %}
![Real TINTO base grid, zoomed native raster and feature positions table](/images/Blog/2026-12-11-13-mapping-zoom.png)

*(Figure 5. Pre-zoom grid and exported TINTO raster for source ID 1266, using the actual features_positions.csv. Six features map to five distinct positions; the coincident assignments remain visible in the table. Generated by the executed notebook with TINTOlib 1.4.1.)*
{% else %}
*Figure 5 was generated by the executed notebook and is available in the accompanying figure package.*
{% endif %}
### Observed export summary (TINTOlib 1.4.1)

| Configuration | Native shape and dtype | Decoded PNG shape and mode | TRAIN | VALIDATION |
| :--- | :--- | :--- | ---: | ---: |
| BIE | 6 × 32, `uint8` | 6 × 32 × 4, RGBA | 48 | 16 |
| TINTO | 40 × 40, `float64` | 40 × 40 × 4, RGBA | 48 | 16 |
| Clusters (`uint8`) | 2 × 2, `uint8` | 2 × 2, L | 48 | 16 |
| Clusters (`float64`) | 2 × 2, `float64` | 2 × 2, L | 48 | 16 |

These are per-observation shapes read from actual exports; the counts refer to the same underlying observations across configurations, not independent samples. Visually similar TINTO images do not establish numerical identity: the left panel is a display rendering of the scalar NPY and the right panel is the decoded PNG. No neural-network performance comparison is made.

For a hybrid architecture, these checks also have a practical implication: the correct tabular branch should be joined to the correct synthetic image by a stable sample key. Never pair two directories by assuming that sorted filenames encode the same global IDs, particularly in classification where subfolders are determined by the class. A manifest and the explicit split lineage are preferable to implicit traversal order.

## 11. PNG-only encoders and the scope of conversion

BarGraph, DistanceMatrix, Combination, FeatureWrap and SuperTML remain native PNG-only methods in TINTOlib 1.4.1. For example, the following valid constructor does not include `format`:

```python
bar = BarGraph(problem="classification", pixel_width=2, gap=1, zoom=1)
bar.fit(frames["classification"]["TRAIN"])
bar.transform(frames["classification"]["TRAIN"], str(RUN / "bargraph_png" / "train"))
```
The executed notebook exported this small TRAIN-only control and checked the L-mode PNG and problem CSV for all 48 observations. The actual per-observation PNG shape was 19 × 19. It does not claim that assigning `format="npy"` would create a native raster. The new image I/O conversion functions can decode PNG pixels into NPY arrays; those APIs are intentionally left for Tutorial 15. Conversion is a different stage of the pipeline from native export, and a converted NPY cannot in general reconstruct the scalar data that preceded an arbitrary rendering operation.

## 12. Destination safety, manifest integrity and reproducibility

Dual export requires a new or empty regular directory. An existing non-empty directory raises `FileExistsError`, while a symlink or non-directory is rejected with `ValueError`. `fit_transform` checks the dual destination before fitting. This guard is important: running again in a partially populated folder could otherwise mix files from different encoders or fits. Choose an isolated run directory and a separate subdirectory for each split, method and export recipe. Do not remove an existing experiment directory merely to make a notebook run again.

The implementation stages paired files and validates route counts, uniqueness, matching subfolders and filename stems before publishing the root CSVs. When export fails, it attempts to remove the artifacts created by the run and clean empty directories. This is **best-effort filesystem rollback**, not a database transaction or a guarantee of global atomicity across arbitrary failures. Do not share one output directory among concurrent writers. The executed teaching notebook recorded the expected `FileExistsError` when attempting to export to an occupied directory. It checks this guard only, without deliberately inducing a partial write or repeating a release validation suite.

A few principles are particularly useful in a scientific pipeline:

- Record the actual installed release, preprocessing, encoder parameters, geometry, dtype, layout and export mode. Pin those versions when reproducing a specific experiment; use the current stable release for new tutorials and check compatibility before changing a frozen pipeline.
- Split the observations before fitting the scaler, learned mapping or clustering state. Reuse that state on every held-out observation.
- Record observation identity and preserve the feature schema. Audit the problem CSV and dual manifest before preparing tensors.
- Treat a PNG as a rendered image, not as the original numerical array; identify exactly which channels and scale the loader produces.
- Keep native and converted NPY artifacts distinct. Never silently replace one with the other under the same experiment identity.
- Compare model performance only under a defined input contract. A native comparison with separate training on each representation is not the same question as switching representations at inference with frozen weights.

Although NPY avoids a PNG decoding step, no universal claim about storage size, runtime, memory consumption or model accuracy follows from the format alone. An NPY may contain wide floating-point values and PNG can compress repeated pixels efficiently. File size, raw array payload, decoding time and end-to-end training time are different quantities. A fair benchmark would record each separately under matched conditions. The companion notebook deliberately does not benchmark those performance measurements. Section 13.1 discusses relevant qualitative evidence from a separate research study.

## 13. Choosing the appropriate export mode

| Goal | Suggested starting configuration | Caution |
| :--- | :--- | :--- |
| Inspect rendered images or use an existing visual pipeline | `format="png"` | Preserve legacy rendering and channel contract |
| Consume native numeric rasters | `format="npy"` | Inspect dtype, shape and value range; do not assume float |
| Retain both visual and numerical views | `format="both"` | Use the manifest and an isolated output directory |
| Preserve pre-quantization Clusters values | `format="both", npy_dtype="float64"` | The paired PNG is still quantized |
| Use a native PNG-only method numerically | Export PNG, then use a conversion API | Decoded pixels are not an original scalar raster |

The choice depends on the scientific question and the consumer of the files. If the objective is to reproduce a historical PNG-based pipeline, changing the numerical contract may be an experimental intervention. If the objective is to investigate native encoded values, NPY exposes the method-specific array without forcing it through a PNG renderer. If both representations are needed, BOTH preserves their link under one rasterization. The manifest is useful regardless of whether the images are ultimately consumed by a vision-only model or a hybrid neural architecture.

### 13.1. Research-informed findings: what changes when the export route changes?

Our ongoing research on the spatial morphology of synthetic images (*Spatial Morphology in Tabular-to-Image Learning: Cross-Method Experiments with CNNs and ViTs*, working manuscript, not yet published) includes a dedicated numerical-representation study across binary classification, multiclass classification and regression. Its historical experiments used TINTOlib 1.4.0 and explicitly documented experimental adapters and controls, not a validation campaign of every native 1.4.1 exporter. The comparisons discussed below are descriptive, based on fixed historical datasets and recipes, including previously exposed holdout data. They motivate practical choices in this tutorial but are not new results generated by its notebook.

**Finding 1 — A lossless PNG need not preserve native numerical semantics.** In the historical native-route comparisons, TINTO and REFINED exhibited considerably larger differences between model-input tensors from PNG and scalar NPY than the other three mapping-based routes studied. TINTO's `binary` colormap reverses the intensity polarity, while REFINED's `viridis` rendering introduces a nonlinear chromatic representation. These are differences in numerical meaning, not merely rounding errors. In addition, the relevant error can differ between structurally occupied positions, internal background and external padding. Zero intensity is not a universal indicator of unoccupied support.

*Practical implication:* for new numerical pipelines, native NPY is a useful starting point when the scalar raster is the intended input. Record the rendering policy, channels, intensity scale and structural support when working with PNG. Do not expect any storage format to restore information already discarded through the encoder's collision handling, aggregation or other transformations.

**Finding 2 — Similar native predictive scores do not establish cross-representation compatibility.** The historical comparisons separated models trained and evaluated with their own PNG or NPY input contracts from the same frozen models evaluated with the alternative contract. The native-training differences varied in direction and were relatively small at the dataset-mean level compared with several crossed differences. The crossed dataset means were consistently negative in both directions for the evaluated native-route panel, although individual paired outcomes varied. Native PNG versus NPY changed the raster-to-tensor pipeline, including scale and rendering semantics; it was not an isolated comparison of file compression. Classification and regression metrics were evaluated separately.

*Practical implication:* keep the complete input contract consistent from training to deployment. Changing from a PNG-trained model's expected input to native NPY is not a transparent file-extension substitution. Either demonstrate tensor identity under a common loader or validate the changed contract and, where needed, train a model specifically for it. Exporting both views and keeping their manifest facilitates controlled comparisons; it does not demonstrate predictive equivalence by itself.

**Finding 3 — Match digital values before attributing effects to the storage format or precision.** The study included a controlled 8-bit PNG/NPY comparison in which the numerical values were made identical. The historical CLUSTERS K-means and K-medoids controls likewise established identical PNG and uint8 NPY pixels and model tensors under a common clipping, scaling and loading contract. The controlled post-clipping float representation preserved fractional precision, but separately trained float models did not show a uniform predictive advantage. Importantly, that historical float control was obtained *after* clipping and was not a stock CLUSTERS v1.4.0 float exporter. The native `npy_dtype="float64"` option in TINTOlib 1.4.1 instead preserves values before clipping and rounding, so its possible out-of-range values are a different numerical contract.

*Practical implication:* BIE's binary uint8 and Clusters' quantized uint8 are legitimate native numerical representations; float64 is not intrinsically better for prediction. Use the Clusters float64 option when pre-quantization analysis or a deliberately designed floating-point pipeline is required. Tutorial 14 examines value semantics and Tutorial 16 addresses scale, clipping and quantization in more detail.

**Finding 4 — Export efficiency, storage efficiency and training efficiency are distinct.** In the study's separate TRAIN-only I/O measurements, the native NPY route reduced the median encode-and-write time and decoding-from-memory time under the measured workload, while native NPY files consumed more logical bytes than PNG files. The loader advantage after a prior read was comparatively modest, and retrospective training times on preloaded tensors showed no systematic advantage. First-read-after-write timings did not constitute a cold-cache disk benchmark. These are workload- and environment-specific observations, not universal speed or storage guarantees.

*Practical implication:* use `format="both"` when auditing a representation or establishing a new pipeline, and retain only the artifacts required by a documented, validated workflow when appropriate. Measure encoding, writing, loading, logical storage and training separately if computational cost is part of the scientific question. Tutorial 18 will return to the complete model-input contract.

These observations support a central methodological rule: **select an export format according to the numerical representation and the downstream consumer, not according to an assumption that NPY must improve accuracy, preserve all original features, or be faster and smaller in every setting.** The results from the ongoing research are separate from the independent teaching checks in the companion notebook and do not establish statistical equivalence or a universal ranking of encoders, representations or architectures.

## 14. Conclusions

TINTOlib 1.4.1 expands native numerical export to BIE/cBIE and Clusters, and adds a paired PNG/NPY mode to seven encoders. The five mapping classes retain their scalar float64 native raster, while BIE and Clusters follow different numerical contracts. Paired manifests, consistent fitting, explicit sample lineage and correctly interpreted pre-zoom coordinates allow a research pipeline to preserve the relationship between visual and tabular representations. Native array storage and rendered pixels should be treated as distinct objects unless equivalence has been established for the specific method and configuration.

The companion notebook verified these contracts with TINTOlib 1.4.1 on a small independent teaching dataset (48 TRAIN, 16 VALIDATION) and produced Figures 4–5. It recorded exact BIE and Clusters within-contract comparisons, TINTO spatial repetition and shared pre-zoom positions, the PNG-only BarGraph control and the occupied-destination refusal. The observed TINTO collision also illustrates that native numerical storage is not synonymous with preservation of every original feature value. It does not train a neural network or report predictive superiority. The separate research observations in Section 13.1 reinforce the need for a consistent model-input contract, controlled numerical comparisons and an explicit computational-cost measurement rather than an assumed NPY advantage. The next article will focus on what the pixel values and data types actually mean.

## 15. Exercises

1. Explain why a PNG can be lossless yet fail to preserve the scalar raster preceding its rendering. Under what additional conditions can decoded PNG channels be compared directly to native values?
2. For a class-2 sample at position 17, write the two relative paths of a dual export and explain why `sample_index` is not a global ID.
3. For a feature at pre-zoom coordinate (3, 5), describe its location at zoom 3. How would a collision between two features affect interpretation of the coordinate CSV?
4. Design a control comparing a native Clusters uint8 raster and the quantized PNG associated with the same pre-quantization float64 raster. Explain why a separate fit is not needed for the within-pair comparison.
5. Propose a reproducible manifest-based input pipeline for a hybrid neural network without conducting any predictive experiment.

## 16. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI (latest stable release)](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **Versioned references (historical 1.4.1 contract, retained for reproducibility):** [native synthetic image export guide](https://github.com/oeg-upm/TINTOlib-Documentation/blob/a83e7b916accf666fd3fe40d35dc2fac06ff4efe/docs/source/image_export.rst), [export lifecycle](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/abstractImageMethod.py), [mapping export](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/mappingMethod.py), [BIE](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/bie.py), [Clusters](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/clusters.py), [image I/O](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/utils/image_io.py), and [changelog](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/CHANGELOG.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Original BIE and cBIE publications

- Briner, N., Cullen, D., Halladay, J., Miller, D., Primeau, R., Avila, A., Basnet, R., & Doleck, T. (2023). Tabular-to-image transformations for the classification of anonymous network traffic using deep residual networks. *IEEE Access, 11*, 113100–113113. [DOI: 10.1109/ACCESS.2023.3323927](https://doi.org/10.1109/ACCESS.2023.3323927).
- Halladay, J., Cullen, D., Briner, N., Miller, D., Primeau, R., Avila, A., Watson, W., Basnet, R., & Doleck, T. (2025). BIE: Binary Image Encoding for the Classification of Tabular Data. *Journal of Data Science, 23*(1), 109–129. [DOI: 10.6339/24-JDS1122](https://doi.org/10.6339/24-JDS1122).

- **Scientific Articles** (TINTOlib research line):  
    - Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **A comprehensive benchmark of spatial encoding methods for tabular data with deep neural networks**. *Information Fusion, 130*, 104088. DOI: [10.1016/j.inffus.2025.104088](https://doi.org/10.1016/j.inffus.2025.104088).
    - Liu, J., González-Fernández, D., Castillo-Cara, M., & García-Castro, R. (2025). **TINTOlib: A Python library for transforming tabular data into synthetic images for deep neural networks**. *SoftwareX, 32*, 102444. DOI: [10.1016/j.softx.2025.102444](https://doi.org/10.1016/j.softx.2025.102444).
    - Castillo-Cara, M., Martínez-Gómez, J., Ballesteros-Jerez, J., García-Varea, I., García-Castro, R., & Orozco-Barbosa, L. (2025). **MIMO-Based Indoor Localisation With Hybrid Neural Networks: Leveraging Synthetic Images From Tidy Data for Enhanced Deep Learning**. *IEEE Journal of Selected Topics in Signal Processing, 19*(3), 559–571. DOI: [10.1109/JSTSP.2025.3555067](https://doi.org/10.1109/JSTSP.2025.3555067).
    - Escalera-González, F., Castillo-Cara, M., Rincón-Zamorano, M., & Orozco-Barbosa, L. (2026). **PermGrad: Interpretable Hybrid Neural Networks with synthetic images for tabular data**. *Knowledge-Based Systems, 350*, 116507. DOI: [10.1016/j.knosys.2026.116507](https://doi.org/10.1016/j.knosys.2026.116507).
    - Mondragon-Ruiz, G., Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **Interpretable CNN–KAN hybrid architectures for tabular data with synthetic image encoding**. *Information Processing & Management, 63*(8), 104954. DOI: [10.1016/j.ipm.2026.104954](https://doi.org/10.1016/j.ipm.2026.104954).
    - Martínez-Moreno, S., Liu, J., Castillo-Cara, M., Suni-Lopez, F., & García-Castro, R. (2026). **CLUSTERS: Instance-Centric Synthetic Images for Tabular Learning and Functional Analysis of Hybrid Fusion**. *HAL Open Science* (preprint). [HAL: hal-05755301](https://hal.science/hal-05755301/).

---

## Where to go next

The next article in this series, **Understanding Pixel Values, Precision and Data Types**, will examine the numerical meaning of scalar and channel-based rasters, floating-point versus integer storage and the consequences of changing representation contracts.

{% include blog-footer.html %}
