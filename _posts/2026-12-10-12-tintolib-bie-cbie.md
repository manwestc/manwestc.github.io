---
layout: single
published: true
mathjax: true
title: "From BIE to Correlated BIE in TINTOlib: Floating-Point Encoding and Supervised Feature Ordering"
date: 2026-12-10
last_modified_at: 2026-12-10
permalink: /blog/2026/12/12-tintolib-bie-cbie/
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
tags:
  - "BIE"
  - "cBIE"
  - "IEEE-754"
  - "Pearson correlation"
  - "Feature ordering"
  - "Binary images"
description: "Explore binary image encoding and correlation-driven feature ordering in TINTOlib 1.4, with reproducible IEEE-754 examples, leakage-free fitting and numerical raster checks."
excerpt: "Learn how BIE represents floating-point values as synthetic images and how cBIE reorganizes their rows using training-only correlations."
image: "/images/Blog/2026-12-10-12-tintolib-bie-cbie.png"
header:
  teaser: "/images/Blog/2026-12-10-12-tintolib-bie-cbie.png"
post_number: 12
short_title: "From BIE to correlated BIE"
series: methods
topics:
  - "Spatial encoding"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4 · Binary Image Encoding · Learned Feature Layouts</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">From BIE to Correlated BIE</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Understanding IEEE-754 binary representations, supervised feature ordering and correlation-driven synthetic images.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">BIE</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">cBIE</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">IEEE-754</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Pearson</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2026-12-10-12-tintolib-bie-cbie.png" alt="Conceptual binary feature rows reordered from BIE to cBIE" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
  </div>
</div>

---

## Tutorial metadata

- **Author:** Manuel Castillo-Cara, PhD
- **Affiliation:** Dpt. of Artificial Intelligence, Universidad Nacional de Educación a Distancia (UNED), Spain
- **Role:** Researcher, Professor, and TINTOlib Python Library Developer
- **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) unless otherwise stated. The TINTOlib package has its own license.
- **Software:** TINTOlib 1.4.1 (cBIE integration introduced in 1.4.0).
- **Level:** Intermediate / Advanced.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2026-12-10-12-tintolib-bie-cbie.ipynb).

> **Evidence status.** The cover is a conceptual schematic; its short bit strips do not depict the full IEEE-754 encodings of the displayed numbers. Figures 1, 2 and 6 are conceptual illustrations. Figures 3–5 were generated from the executed companion notebook using TINTOlib 1.4.1. All representation checks completed successfully. No predictive training or benchmark is reported.

---

> **Series note — Part I of VII.** This article opens **TINTOlib 1.4 — Advanced Synthetic Image Encoding and Numerical Image Processing**, a seven-part series about correlation-driven encoding, native numerical export, pixel semantics, conversion, scaling, image loading and end-to-end integration. The preceding [hands-on series](/blog/2026/10/28-tintolib-hands-on-hybrid-networks-part-2/) examined vision-based and hybrid learning models. Here we turn to the representation itself. The next article will examine native PNG and NumPy exports.

## Video overview

{% assign t12_video = site.static_files | where: "path", "/video/Blog/2026-12-10-12-tintolib-bie-cbie.mp4" | first %}
{% if t12_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2026-12-10-12-tintolib-bie-cbie.png" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2026-12-10-12-tintolib-bie-cbie.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2026-12-10-12-tintolib-bie-cbie.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to describe the two binary encoding modes, calculate a Pearson/greedy feature order without data leakage, select the appropriate floating-point precision and zoom, inspect numerical exports, and design a fair future comparison of spatial layouts. No neural network training is necessary to understand the encoding mechanism.

## 1. Why encode tabular data as binary images?

A tabular observation is usually a vector of scalar attributes. A convolutional network, in contrast, operates on a spatial grid. Many tabular-to-image methods attempt to arrange related attributes in neighbouring cells, for example by projecting features into two dimensions or optimizing a feature-to-pixel assignment. Binary Image Encoding (BIE) starts from a different question: what if the internal numerical representation of each scalar were itself an image row?

Briner et al. (2023) introduced BIE in a study of anonymous network traffic classification. Halladay et al. (2025) investigated BIE and correlated Binary Image Encoding (cBIE) in the context of tabular classification. Their empirical results are tied to the tasks and architectures evaluated in those publications. TINTOlib 1.4.0 integrated the correlation-driven variant into the same `BIE` class, with classic ordering available as an explicit opt-out.

The resulting synthetic images are **encodings of existing observations**. They do not constitute newly generated records, data augmentation or a generative model. Every image in this tutorial corresponds to one observation of a controlled teaching table. The learning problem is how to represent that observation, not how to synthesize additional training samples.

## 2. From floating-point values to pixels

A normal IEEE-754 floating-point number can be written as

$$
v=(-1)^s(1+m)2^{e-b},
$$

where $s$ denotes the sign, $m$ the fractional part of the significand, $e$ the stored exponent and $b$ the exponent bias. Binary32 uses one sign bit, eight exponent bits and 23 fraction bits; binary64 uses one, eleven and 52, respectively. Their biases are 127 and 1023. This formula applies to normal numbers; zero, subnormal numbers and special values follow their own IEEE-754 rules. The example uses finite normal values and zero, rather than relying on any special-value encoding.

For instance, $0.75=1.5\times 2^{-1}$ has sign zero, biased exponent 126 and a fractional field beginning with a one in binary32. Its 32-bit representation is `0 | 01111110 | 10000000000000000000000`. BIE maps every zero bit to intensity 0 and every one bit to intensity 255. This is not a conversion of the decimal characters `0.75` into an image. Nor is the bit sequence a linear grayscale encoding of the scalar magnitude: sign, exponent and fraction carry different numerical meanings.

![IEEE-754 binary32 and binary64 fields and binary pixels](/images/Blog/2026-12-10-12-ieee754-binary-pixels.png)

*(Figure 1. Exact IEEE-754 structure for 0.75 and the binary32 pixel-row mapping. Conceptual mathematical illustration; field widths are shown explicitly.)*

The following independent reference uses Python's `struct` rather than the library's `bitstring` conversion. It will be used later to validate the actual exports. The article excerpts follow the companion notebook; install the environment in Section 7 before running them. For the complete executable sequence, use the notebook.

```python
import struct
import numpy as np

def bit_row(value, precision=32):
    if precision not in (32, 64):
        raise ValueError("precision must be 32 or 64")
    packed = struct.pack(">f" if precision == 32 else ">d", float(value))
    return np.unpackbits(np.frombuffer(packed, dtype=np.uint8)) * np.uint8(255)

for precision, exponent_width in [(32, 8), (64, 11)]:
    bits = "".join(str(int(v > 0)) for v in bit_row(0.75, precision))
    print(f"{precision} bits: {bits[0]} | {bits[1:1+exponent_width]} | {bits[1+exponent_width:]}")
assert "".join(str(int(v > 0)) for v in bit_row(0.75)) == "00111111010000000000000000000000"
```

## 3. Classic Binary Image Encoding

Consider a preprocessed observation $\tilde{\mathbf{x}}=(\tilde{x}_1,\ldots,\tilde{x}_d)$, where $d$ is the number of input features. Let $B_p(v)$ return the sequence of $p\in\{32,64\}$ IEEE-754 bits for value $v$. Classic BIE constructs the raster

$$
I_{j,k}=255\,B_p(\tilde{x}_j)_k,
\qquad I\in\{0,255\}^{d\times p}.
$$

Each feature occupies a row and each bit occupies a column. The original feature order defines the vertical arrangement; classic BIE does not learn a different order from the target. BIE normally preprocesses the numeric features using an independent `MinMaxScaler` instance. Thus the bits describe the scaled values, not necessarily the original units. Explicit `transformer=None` bypasses preprocessing. Binary32 can round values to its representable precision; even binary64 is not a guarantee of recovering an arbitrary original table after preprocessing or datatype conversions.

For a fixed feature schema, the native binary raster contains no target row and no geometric feature collisions between rows. This distinguishes BIE from methods that place multiple features on the same pixel. Identical encoded values or rounding can still produce identical rows. Distinct feature names are therefore important even when their observed bit patterns coincide.

## 4. Why does feature ordering matter?

A CNN is sensitive to spatial neighbourhoods: adjacent pixels can participate in the same local receptive field. In a BIE raster, horizontal adjacency describes positions in a floating-point word, whereas vertical adjacency joins bits from different attributes. A change of row order changes which features are spatial neighbours without creating new attributes. A ViT can also respond differently to row arrangements through patch boundaries, positional information and the learned model; the effect is architecture-dependent.

Let $P$ denote a permutation matrix. At fixed preprocessing, bit precision and unit zoom, a row permutation transforms an image by $I'=PI$. The global histogram of zero and one pixels is unchanged. Nevertheless, vertical adjacency, local binary patterns and spatial statistics can change. One should not infer that a particular ordering is superior because a raster looks more structured or because a statistic increases. Spatial geometry and predictive performance are different estimands.

A rigorous subsequent study would compare classic, learned and fixed random orders with the same input values, dimensions, preprocessing, training budget and architecture. Random layouts should remain consistent across observations and splits of each fitted comparison. Shuffling independently per observation changes the semantics of feature identity and is not the same intervention. For model comparison, include a strong tabular baseline; report variability across matched splits and seeds and avoid treating each pixel as an independent experimental unit. These are methodological recommendations, not new performance claims about cBIE.

## 5. Correlated Binary Image Encoding

Supervised cBIE learns a permutation from the training set. Let **X̃** denote the preprocessed training feature matrix and **y** the corresponding numeric training target. For two nonconstant columns **a** and **b**, Pearson correlation is defined as follows:

$$
\rho(a,b)=\frac{\sum_i(a_i-\bar a)(b_i-\bar b)}{\sqrt{\sum_i(a_i-\bar a)^2}\sqrt{\sum_i(b_i-\bar b)^2}}.
$$

TINTOlib computes the absolute correlation matrix of the features and target. The sign of a relationship is not used as a selection criterion: strong anticorrelation and strong positive correlation have the same absolute magnitude. It then selects a starting feature and builds a path greedily:

$$
\pi_1=\arg\max_j |\rho(\tilde X_j,y)|,
$$

$$
\pi_k=\arg\max_{j\notin S_{k-1}} |\rho(\tilde X_j,\tilde X_{\pi_{k-1}})|,
\qquad S_{k-1}=\{\pi_1,\ldots,\pi_{k-1}\}.
$$

The first choice is target-driven. Subsequent choices are driven by correlation with the **last selected feature**, not by the target alone. Exact ties are resolved by `np.argmax` in input-column order. The algorithm is a greedy local path, not a proof of globally optimal geometry. It captures linear association, not causality or every form of nonlinear dependence. It also does not guarantee that each of the most target-relevant variables appears near the start of the path.

![Training-only Pearson matrix, target-based start and greedy path](/images/Blog/2026-12-10-12-cbie-greedy-order.png)

*(Figure 2. Conceptual cBIE workflow: initialize from absolute feature–target correlation; append the strongest unvisited neighbour of the last feature; freeze the permutation for transform.)*

After fitting, the permutation is shared across observations. For a fixed preprocessed sample, the cBIE raster is

$$
I^{\mathrm{cBIE}}_{k,l}=255\,B_p(\tilde{x}_{\pi_k})_l.
$$

The target influences the layout during fitting but is not encoded as another row. The same mapping is used on validation observations. Under `problem="unsupervised"`, no target is supplied, so both values of `correlated` preserve the original order in the published implementation.

## 6. BIE and cBIE in TINTOlib 1.4

Both modes are provided by `TINTOlib.bie.BIE`. The public constructor in 1.4.1 is `BIE(problem=None, transformer=_DEFAULT_TRANSFORMER, verbose=None, precision=32, zoom=1, correlated=True, *, format="png")`. The internal sentinel denotes a fresh default scaler; callers normally omit the argument rather than import the sentinel. `format` was added in 1.4.1 and is keyword-only.

| Parameter | Default (effective) | Meaning |
| :--- | :--- | :--- |
| `problem` | `"classification"` | `"classification"`, `"regression"`, `"unsupervised"` |
| `transformer` | Fresh `MinMaxScaler()` | Compatible feature-preserving transform, or `None` |
| `verbose` | `False` | Progress output |
| `precision` | `32` | IEEE-754 32 or 64 bits per feature |
| `zoom` | `1` | Positive integer; repeated rows and columns |
| `correlated` | `True` | Supervised Pearson/greedy order; `False` retains classic order |
| `format` | `"png"` | `"png"`, `"npy"`, `"both"` in 1.4.1 |

A supervised DataFrame or string CSV path must include a numeric target as its last column. For classification, encode labels externally as suitable numeric class IDs; integer class IDs are appropriate for the class-directory convention. Supply features in the same order and with the same names at fit and transform. For unsupervised input supply feature columns only. The method is an export-oriented encoder: `fit`, `transform` and `fit_transform` return `None`; the files are the results. Do not assign their returns to the encoder variable.

## 7. Practical implementation: a controlled dataset

Install the exact release used throughout this series in a clean environment:

```bash
pip install TINTOlib==1.4.1 jupyter matplotlib
```

The notebook first records the installed package versions, creates an isolated run directory `RUN` and initializes `rng = np.random.default_rng(42)`. The snippets below rely on the notebook imports and environment setup. The companion notebook constructs 64 observations of six finite numeric features from two latent factors and independent noise, with a binary class and a continuous target. The same six variables are used throughout; neither target nor the source identifier is included among the features. The two targets define separate teaching tasks. The random generator and split use seed 42. A non-consecutive DataFrame index illustrates why positional alignment of features and labels matters.

```python
# Environment and imports are defined in the notebook.
n = 64
u, v = rng.normal(size=(2, n))
X = pd.DataFrame({
    "noise": rng.normal(size=n),
    "inverse_signal": -0.85 * u + 0.35 * rng.normal(size=n),
    "secondary": v + 0.20 * rng.normal(size=n),
    "mixed": 0.55 * u + 0.55 * v + 0.30 * rng.normal(size=n),
    "proxy": 0.85 * u + 0.25 * rng.normal(size=n),
    "signal": u + 0.08 * rng.normal(size=n),
}, index=1000 + 7 * np.arange(n))
FEATURES = X.columns.tolist()
y_class = pd.Series((u > 0).astype(np.int64), index=X.index, name="target")
y_reg = pd.Series(1.7 * u + 0.35 * v + 0.15 * rng.normal(size=n),
                  index=X.index, name="target")
assert np.isfinite(X.to_numpy()).all()
assert X.nunique().gt(1).all()
assert X.index.is_unique and not X.duplicated().any()
print(X.head())
```

The notebook reserves 48 observations for TRAIN and 16 for VALIDATION using a stratified split on the class.

```python
train_idx, val_idx = train_test_split(np.arange(n), test_size=0.25,
                                     random_state=SEED, stratify=y_class.to_numpy())
assert len(train_idx) == 48 and len(val_idx) == 16
assert not set(train_idx) & set(val_idx)
X_train, X_val = X.iloc[train_idx].copy(), X.iloc[val_idx].copy()

def supervised_frame(indices, target):
    return X.iloc[indices].assign(target=target.iloc[indices].to_numpy())

train_df = supervised_frame(train_idx, y_class)
validation_df = supervised_frame(val_idx, y_class)
train_reg = supervised_frame(train_idx, y_reg)
validation_reg = supervised_frame(val_idx, y_reg)
assert train_df.columns.tolist() == FEATURES + ["target"]
assert train_df.nunique().gt(1).all() and train_reg.nunique().gt(1).all()
pd.DataFrame({"split": ["TRAIN"] * len(train_idx) + ["VALIDATION"] * len(val_idx),
              "sample_index": list(range(len(train_idx))) + list(range(len(val_idx))),
              "source_id": X.index.to_numpy()[np.r_[train_idx, val_idx]]}).to_csv(
                  RUN / "split_lineage.csv", index=False)
```

It fits an independent reference `MinMaxScaler` and both encoders exclusively on TRAIN. The validation set exists to demonstrate out-of-sample transformation, not model selection. No historical data or TEST partition is accessed. The source IDs remain separate from features, and a positional lineage table identifies each exported sample within its split.

```python
reference_scaler = MinMaxScaler().fit(X_train)

def pearson_matrix(training_frame, scaler):
    scaled = pd.DataFrame(scaler.transform(training_frame[FEATURES]), columns=FEATURES)
    aligned = pd.concat([scaled, training_frame["target"].reset_index(drop=True)], axis=1)
    corr = aligned.corr().abs()
    if not np.isfinite(corr.to_numpy()).all():
        raise ValueError("Undefined Pearson correlation in reference computation")
    return corr

corr_class = pearson_matrix(train_df, reference_scaler)
print(corr_class.round(3))
```

The reference matrix contains seven rows and columns: six preprocessed features and the target. Its numerical entries and the resulting permutation are not assumed in advance. The actual matrix obtained from the executed notebook is shown in Figure 3. The following independent reconstruction documents the ordering rule without using private implementation attributes.

```python
def greedy_order(corr):
    A = corr.to_numpy()
    d = len(FEATURES)
    order = [int(np.argmax(A[:d, d]))]
    visited = np.zeros(d, dtype=bool)
    visited[order[0]] = True
    for _ in range(d - 1):
        candidates = A[:d, order[-1]].copy()
        candidates[visited] = -1.0
        nxt = int(np.argmax(candidates))
        order.append(nxt)
        visited[nxt] = True
    return [FEATURES[i] for i in order]
order_class = greedy_order(corr_class)
```

{% assign t12_f03 = site.static_files | where: "path", "/images/Blog/2026-12-10-12-train-correlations.png" | first %}
{% if t12_f03 %}
![TRAIN absolute Pearson correlation matrices before and after the greedy permutation](/images/Blog/2026-12-10-12-train-correlations.png)

*(Figure 3. Absolute Pearson correlations on TRAIN in the original and greedy orders, with target correlations retained at the last row/column. Generated by the executed notebook; no validation values enter the matrix.)*
{% else %}
*Figure 3 was generated by the executed companion notebook; its PNG file is not currently available on this page.*
{% endif %}

Reordering a matrix for display does not change its correlation values. The figure is designed to show whether the greedy path places strongly associated features near each other in this particular dataset. It is not a new covariance estimate after rearrangement and does not demonstrate a predictive gain.

## 8. Same observation, different feature order

The two encoder instances differ only in `correlated`. We use paired PNG/NPY export to retain a visual representation and a native array without trying to recover the original bit matrix from a colormapped PNG.

```python
# Classic BIE vs. cBIE: the only changed parameter is correlated.
bie = BIE(problem="classification", precision=32, zoom=1,
          correlated=False, format="both")
cbie = BIE(problem="classification", precision=32, zoom=1,
           correlated=True, format="both")

def export_splits(encoder, training, validation, name):
    encoder.fit(training)
    folders = {"TRAIN": RUN / name / "train", "VALIDATION": RUN / name / "validation"}
    encoder.transform(training, str(folders["TRAIN"]))
    encoder.transform(validation, str(folders["VALIDATION"]))
    return folders

classic_paths = export_splits(bie, train_df, validation_df, "classic")
correlated_paths = export_splits(cbie, train_df, validation_df, "correlated")
```

The helper calls `fit` exactly on the training frame and then `transform` separately on TRAIN and VALIDATION. Use new or empty regular export directories for `format="both"`. Both modes generate `image_exports.csv` with `sample_index`, `png` and `npy`, and a `classification.csv` with image routes, `values` (targets) and original feature columns. BIE is not a `MappingMethod` and produces no `features_positions.csv`. The row order is reconstructed from the TRAIN reference and checked against the actual numerical arrays, rather than invented from an unavailable coordinate export.

The notebook verifies the complete correspondence between the manifest and original rows, and loads each NPY with `allow_pickle=False`. The two arrays are independently checked against the IEEE-754 oracle. The following invariant then compares all observations in a split:

```python
perm = [FEATURES.index(f) for f in order_class]
np.testing.assert_array_equal(
    correlated["VALIDATION"], classic["VALIDATION"][:, perm, :]
)
```

This mathematical relationship was verified exactly for all 48 training and 16 validation observations in the executed notebook. It is stronger than comparing visual similarity or pixel histograms: it checks exact element-wise agreement after applying the independently reconstructed feature permutation. It also tests that the TRAIN order is reused on the validation cohort. A mismatch would trigger an assertion and should be investigated, not corrected by selecting a different seed or changing the installed release.

{% assign t12_f04 = site.static_files | where: "path", "/images/Blog/2026-12-10-12-bie-cbie-same-observation.png" | first %}
{% if t12_f04 %}
![Native BIE and cBIE bit matrices for the same validation observation](/images/Blog/2026-12-10-12-bie-cbie-same-observation.png)

*(Figure 4. Native HW arrays for the same pre-specified VALIDATION sample. Row labels follow the original and reconstructed greedy orders. A fixed black–white scale and nearest-neighbour rendering retain the binary levels. Generated by the notebook.)*
{% else %}
*Figure 4 was generated by the executed companion notebook; its PNG file is not currently available on this page.*
{% endif %}

In Figure 4 the rows are interpreted as named attributes. The comparison deliberately selects the first validation sample by position rather than choosing an especially attractive image. If the learned permutation happens to be the original order, both images should be identical; that is a valid outcome. Changes in arrangement alone cannot support a claim of better classification or regression.

## 9. Exploring precision and zoom

Increasing `precision` from 32 to 64 changes the floating-point format, including both exponent and fraction widths. The representation is not obtained by merely appending zeros to the 32-bit row. Wider precision can preserve a more detailed floating-point representation but does not guarantee higher predictive accuracy. A downstream convolution, patch embedding or pooling operation sees a different input width; comparisons need to account for that architectural interaction.

`zoom` repeats every row and column. For $d$ features, precision $p$ and positive integer zoom $z$, the dimensions are

$$
H=dz,\qquad W=pz.
$$

| `precision` | `zoom` | Expected and verified shape (6 features) | Native NPY dtype |
| :---: | :---: | :---: | :--- |
| 32 | 1 | (6, 32) | `uint8` |
| 64 | 1 | (6, 64) | `uint8` |
| 32 | 2 | (12, 64) | `uint8` |
| 64 | 2 | (12, 128) | `uint8` |

These analytical shapes were confirmed by the numerical arrays generated in the executed notebook. In every case the native raster remains binary-valued, with values drawn from {0, 255}. Zoom does not produce new information; it changes spatial sampling and the number of array elements. A zoom of two quadruples the raw element count at fixed precision. It may affect a model's receptive field and computation even though the row content is redundant. Wider precision similarly changes geometry, so it should not be confused with a controlled row-order comparison.

{% assign t12_f05 = site.static_files | where: "path", "/images/Blog/2026-12-10-12-precision-zoom.png" | first %}
{% if t12_f05 %}
![Four real cBIE rasters with different bit precision and zoom](/images/Blog/2026-12-10-12-precision-zoom.png)

*(Figure 5. The same validation sample with 32/64 bits and zoom 1/2. Array shapes and dtypes are read from the generated NPYs. All four rasters use the same TRAIN-derived ordering. Generated by the notebook.)*
{% else %}
*Figure 5 was generated by the executed companion notebook; its PNG file is not currently available on this page.*
{% endif %}

The notebook uses independent reference bit rows and checks exact spatial repetition for each precision. Do not compare images by resizing to a shared square and then claim that only precision changed: the resizing or padding would be an additional intervention. Native rectangular geometry is an informative part of this encoding.

## 10. Classification, regression and unsupervised encoding

For classification, the first feature is selected with respect to the numeric class codes. In multiclass problems those codes impose an artificial numeric structure on nominal labels. Changing a multiclass encoding can change Pearson correlations and the learned layout without altering class membership. Treat class coding as part of the experimental recipe, not as a neutral implementation detail. For a binary target, reversing the two numeric codes changes the sign but not the absolute correlation under an exact affine recoding.

Regression replaces the class codes with a continuous target and uses the same algorithm. The example computes a second reference order from `train_reg`; it must not reuse the classification order without justification. Since the features and split are identical in the teaching comparison, the feature–feature matrix is shared mathematically under the same scaler, but the initial choice can differ.

```python
reg = BIE(problem="regression", correlated=True, format="both")
reg.fit(train_reg)
reg.transform(validation_reg, str(RUN / "regression_validation"))
```

In the X-only example, there is no target. Two fresh instances are fitted on `X_train` with `correlated=True` and `False`, respectively, and their native validation rasters are tested for exact equality. This demonstrates the documented no-target behaviour; it does not mean that a supervised cBIE encoder has a new label-free deployment interface. The supervised `transform` method still expects the last numeric target column for its input contract and export routes. Do not add dummy labels or change the problem mode as an undocumented workaround.

## 11. Numerical export with TINTOlib 1.4.1

The historical PNG writer uses a grayscale colormap and fixed rendering bounds; the native NPY writer stores a two-dimensional binary array in `uint8`. `format="both"` produces both representations from one rasterization per sample. A PNG reader may return multiple channels (including alpha), whereas the BIE native array is HW. The correct comparison for the invariant above is NPY against NPY, not an arbitrary decoded PNG against an assumed scalar matrix. An NPY file does not automatically imply float precision, and `precision=64` does not mean that each of its pixels is a `float64`.

| Concept | Controls | BIE example |
| :--- | :--- | :--- |
| Numerical representation | `precision` | Binary32 or binary64 word |
| Raster geometry | `precision`, `zoom`, feature count | 6 × 32 at default zoom |
| Storage dtype | Native NPY contract | `uint8` |
| Rendering | Legacy grayscale PNG writer | Rendered image, not raw numeric dtype |
| Export selection | `format` | PNG, NPY or BOTH |

For the next articles, keep the distinction between native numerical export and conversion of a previously rendered PNG. An equivalent downstream model should receive a consistently defined input representation during training and validation. Changing numerical scaling, channels, polarity, quantization or spatial size at inference can alter model behaviour. Even a numerically exact decoded-pixel round trip does not imply equality with the latent scalar raster of other encoders.

## 12. Common errors and methodological considerations

A constant training feature or target has zero variance, so its Pearson correlation is undefined. Supervised cBIE in TINTOlib raises a descriptive `ValueError` rather than replacing undefined correlations. The notebook demonstrates both cases using copies of the teaching training table. Any removal or transformation of constant features must be learned on TRAIN and applied consistently elsewhere. Do not silently drop a feature only from validation data. Check finite numeric inputs and consistent feature schema before fitting. With the default scaler, a holdout observation may fall outside the fitted training range; default MinMaxScaler does not clip. This is meaningful for the sign and exponent bits.

![Split-first protocol with fitted scaler and feature order reused for validation](/images/Blog/2026-12-10-12-leakage-free-data-splitting.png)

*(Figure 6. Leakage-free fit/transform: only TRAIN defines preprocessing and the supervised order; both splits use the frozen encoding. Conceptual workflow.)*

A practical checklist for a reproducible representation study is:

- Fix the version, preprocessing, feature schema, numeric target coding and precision before fitting.
- Split first; fit all preprocessing and target-aware layout on TRAIN only.
- Preserve sample identity across tabular and visual files using manifests and explicit split lineage.
- Inspect native raster shape, dtype and range; distinguish scalar, rendered and channel representations.
- Keep layout constant across observations of a split and the corresponding holdout; avoid conflating geometry with bit values, padding, interpolation or scaling.
- Evaluate downstream models with matched settings and suitable baselines. Do not extrapolate relative gains from one dataset or architecture to another, or interpret spatial correlations as feature causality.

## 13. When should we use BIE or cBIE?

Classic BIE is a natural baseline when preserving the original feature order is desirable, or when one wants to isolate the effect of target-dependent arrangement. Supervised cBIE is a candidate when relationships between variables may be useful for the local interactions of a visual model. The absence of a supervised target in X-only workflows makes cBIE's reordering inactive in the published class.

| Goal | Suggested starting configuration | Caution |
| :--- | :--- | :--- |
| Preserve original order | `correlated=False` | Does not use target correlations for layout |
| Explore supervised locality | `correlated=True` | Pearson is linear and greedy; validate performance separately |
| Inspect native bit rows | `precision=32, zoom=1, format="both"` | Keep NPY and PNG semantics distinct |
| Explore numerical precision | `precision=64` | Wider width and changed floating-point word |
| Encode unlabeled data | `problem="unsupervised"` | Both correlated flags retain original order |

These are starting points, not universally optimal hyperparameters. In particular, changing an input geometry or numerical representation in a trained model is a separate intervention from training the same architecture natively on each representation. When designing a subsequent experiment, compare those questions separately. Use the same metric within a task; do not aggregate classification and regression metrics as if they were interchangeable.

## 14. Migrating from previous TINTOlib versions

| Version | Relevant changes |
| :--- | :--- |
| 1.3.3/1.3.4 | Inherited corrections to preprocessing isolation, unsupervised workflows and other encoders; 1.3.4 was a collaborator-testing release. |
| 1.4.0 | Supervised cBIE becomes the default in `BIE`; `correlated=False` restores the classic order. Positional X/y alignment corrected; REFINED's historical random MDS initialization retained across supported scikit-learn versions; Python 3.14 classifier declared. |
| 1.4.1 | Native NPY and paired export for BIE/cBIE via keyword-only `format`, plus broader numerical I/O APIs. |

The important behavioural change for existing supervised scripts is that the default call `BIE()` no longer means classic ordering. Specify `correlated=False` when classic order is required, and pin the release. A Python classifier is a declared compatibility claim, not proof that every dependency or optional platform configuration has been tested. Do not infer universal byte identity with historical images; reproducibility requires the same versions, inputs, recipe and rendering environment. The full [versioned changelog](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/CHANGELOG.md) distinguishes new capabilities from inherited fixes. Thanks to Javier López for the cBIE contribution integrated through [PR #30](https://github.com/oeg-upm/TINTOlib/pull/30).

## 15. Conclusions

BIE offers a direct, structured way to encode numeric observations as binary synthetic images. cBIE changes the spatial arrangement by learning a feature permutation from absolute TRAIN correlations. The individual floating-point bit encoding is shared. Precision, zoom and export format govern different aspects of the representation; they should be chosen and reported independently. The companion notebook successfully verifies these invariants using a controlled teaching dataset. It deliberately avoids claiming a predictive advantage from image appearance or from a particular greedy ordering.

## 16. Exercises

1. Encode an exactly representable negative value directly with `transformer=None`; compare the sign field with a MinMax-scaled value. Explain the difference between precision and dtype.
2. Propose a multiclass recoding control and explain why Pearson-based ordering may depend on the mapping from classes to numbers.
3. Design a fixed random permutation of the six feature rows and a matched future experiment comparing it against classic BIE and cBIE. Specify the estimator, split and architecture controls without running a new benchmark.
4. Explain what happens to the number of cells when zoom is doubled. Would interpolation and zero padding be equivalent interventions? Why not?

## 17. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI 1.4.1](https://pypi.org/project/TINTOlib/1.4.1/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **Versioned references:** [BIE source 1.4.0](https://github.com/oeg-upm/TINTOlib/blob/75842497a83aca5a5c493ae6ab0fb0909388a785/TINTOlib/bie.py), [BIE source 1.4.1](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/bie.py), [fixed 1.4.1 BIE reference](https://github.com/oeg-upm/TINTOlib-Documentation/blob/a83e7b916accf666fd3fe40d35dc2fac06ff4efe/docs/source/bie.rst), and [changelog](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/CHANGELOG.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation.**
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

The next article in this series, **Beyond PNG: Native Numerical Image Export with TINTOlib**, will explain the native numerical export contracts across the supported encoding methods, paired manifests and how to avoid confusing a decoded PNG with the raster used to produce it.

{% include blog-footer.html %}
