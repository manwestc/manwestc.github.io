---
layout: single
published: true
mathjax: true
title: Understanding Pixel Values, Precision and Data Types in TINTOlib
date: 2026-12-11
last_modified_at: 2026-12-11
permalink: /blog/2026/12/14-tintolib-pixel-values-precision/
author_profile: true
read_time: true
share: true
related: true
classes: wide-blog-post
category: TINTOlib
categories:
- TINTOlib
- Synthetic Images
- Tabular-to-Image
- APIs
tags:
  - "Pixel values"
  - "dtype"
  - "Precision"
  - "uint8 and float64"
  - "RGBA channels"
  - "Memory"
description: Understand native scalar rasters, RGB and RGBA channels, IEEE-754 bit
  width, uint8 and float64 storage, and numerical fidelity in TINTOlib.
excerpt: Learn to distinguish array dtype, encoding precision, channel semantics and
  quantization in synthetic images generated from tabular data.
image: /images/Blog/2026-12-11-14-tintolib-pixel-values-precision.png
header:
  teaser: /images/Blog/2026-12-11-14-tintolib-pixel-values-precision.png
post_number: 14
short_title: "Pixel values, precision and data types"
series: files
topics:
  - "PNG, NPY and scales"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4 · Pixel Values and Precision · Numerical Processing</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Pixel Values &amp; Precision</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Understand scalar rasters, binary precision, numerical data types and channel semantics.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">HW / HWC</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">uint8</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">float64</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">RGB / RGBA</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2026-12-11-14-tintolib-pixel-values-precision.png" alt="Conceptual illustration of raster values, data types and channel representations" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
  </div>
</div>

---

## Tutorial metadata

- **Author:** Manuel Castillo-Cara, PhD
- **Affiliation:** Dpt. of Artificial Intelligence, Universidad Nacional de Educación a Distancia (UNED), Spain
- **Role:** Researcher, Professor, and TINTOlib Python Library Developer
- **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) unless otherwise stated. The TINTOlib package has its own license.
- **Software:** [TINTOlib (latest stable release)](https://pypi.org/project/TINTOlib/). Documented API baseline: version 1.4.1. The notebook records the actual installed version.
- **Official documentation:** [English (latest)](https://tintolib.readthedocs.io/en/latest/) · [Spanish (latest)](https://tintolib.readthedocs.io/es/latest/).
- **Level:** Intermediate / Advanced.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2026-12-11-14-tintolib-pixel-values-precision.ipynb).

> **Evidence status.** The cover and Figures 1-2 are conceptual illustrations of representation contracts, not literal encoded arrays or an assertion that uint8 is binary in general. Figures 3-5 are the saved outputs of the executed companion notebook. The recorded execution used TINTOlib 1.4.1, seed 42, 48 TRAIN and 16 VALIDATION observations (IGTD: TRAIN only). All 13 code cells completed without a recorded error, and the final receipt reports `PIXEL_CONTRACT_CHECKS_COMPLETED`. Installation targets the latest compatible stable release; the retained results document the 1.4.1 execution, not later versions. Section 12 discusses qualitative findings of a separate ongoing research manuscript; these are not new results of this tutorial or certification of a later release.

---

> **Series note - Part III of VII.** This article continues **TINTOlib 1.4 - Advanced Synthetic Image Encoding and Numerical Image Processing**. [Tutorial 12 - From BIE to Correlated BIE](/blog/2026/12/12-tintolib-bie-cbie/) introduced binary encoding and supervised feature ordering. [Tutorial 13 - Beyond PNG](/blog/2026/12/13-tintolib-native-image-export/) described native export and manifest-based identity. Here we examine what the numbers in the files actually mean. Tutorial 15 will introduce explicit image conversion.

## Video overview



{% assign t14_video = site.static_files | where: "path", "/video/Blog/2026-12-11-14-tintolib-pixel-values-precision.mp4" | first %}
{% if t14_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2026-12-11-14-tintolib-pixel-values-precision.png" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2026-12-11-14-tintolib-pixel-values-precision.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2026-12-11-14-tintolib-pixel-values-precision.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}


## Learning objectives

By the end of this tutorial, you should be able to distinguish spatial layout, channel count, numerical range, dtype, and encoding precision; interpret the native rasters produced by different encoder families; inspect the actual arrays and their paired PNG files; identify clipping and rounding separately; and make an informed choice of representation before building a CNN, Vision Transformer or hybrid neural pipeline.

## 1. A pixel value is not a universal quantity

The term *synthetic image* describes an encoded observation, not a natural photograph and not a newly generated tabular observation. In tabular-to-image learning, a cell can represent a preprocessed feature, an aggregate of colliding features, a binary digit, or a latent coordinate. These are different numerical objects. Two rasters with identical dimensions and visually similar patterns may therefore contain different information. Conversely, the same native array can be displayed in different colours without changing its stored numbers.

A useful representation contract has at least five components: geometry, semantic origin of the cells, numerical scale, storage dtype and channel construction. A sixth component, the loader, determines the actual tensor supplied to the model. The file extension alone identifies none of these in full. Tutorial 13 explained why native NPY and decoded PNG are not interchangeable without checking the contract. We now examine each of its components.

| Property | Question to ask | Example |
| :--- | :--- | :--- |
| Geometry | What does each spatial position represent? | A feature coordinate or a centroid-distance coordinate |
| Shape | Which axes and dimensions exist? | `(20, 20)` or `(20, 20, 4)` |
| dtype | What is the stored numerical type? | `uint8` or `float64` |
| Numerical range | Which values can actually occur? | Binary 0/255; a nominal 0-255 scale; out-of-range holdout cells |
| Channels | How were the planes constructed? | A colour lookup, repeated intensity, or different latent strategies |
| Precision | Which values were encoded or rounded? | IEEE-754 binary32 versus binary64; integer quantization |

## 2. Shape, dtype and memory payload

An HW array has one number at each of its height-by-width positions. HWC has an additional trailing channel axis. A single-channel HW array has no explicit channel dimension, whereas `(H, W, 1)` does. They can contain the same scalar values but their interfaces differ. RGBA has four channels, including alpha; RGB has three. Neither the fourth channel nor the three visible colour channels necessarily constitute additional tabular variables. Batch and tensor dimensions will be addressed in Tutorial 17.

NumPy records `shape`, `dtype` and storage order in its NPY container. The logical uncompressed array payload is

$$
B_{\mathrm{payload}}=H W C\,b,
$$

where **C** is one for an HW array and **b** is the number of bytes per stored element. This formula describes the array payload, not the complete `.npy` file or the compressed PNG. It does not include headers, file-system allocation, array views or framework copies.

| Illustrative array | Stored elements | Bytes per element | Payload |
| :--- | ---: | ---: | ---: |
| `20 x 20`, float64 HW | 400 | 8 | 3,200 B |
| `20 x 20`, uint8 HW | 400 | 1 | 400 B |
| `20 x 20 x 3`, uint8 RGB | 1,200 | 1 | 1,200 B |
| `20 x 20 x 4`, uint8 RGBA | 1,600 | 1 | 1,600 B |
| `20 x 20 x 3`, float64 HWC | 1,200 | 8 | 9,600 B |

These are analytical examples, not measured TINTOlib output sizes. A PNG compresses its already rendered pixels losslessly. The compression ratio depends on the actual image, and a wide floating-point NPY may be larger even when it contains fewer channels. A cast from float64 to float32 changes the array dtype; whether it changes the values that matter is a separate numerical question. An ordinary integer cast is not a safe replacement for a declared clipping and rounding policy.

## 3. The native numerical contracts of TINTOlib

The following contracts describe the documented 1.4.1 baseline. The installation instructions below use the latest stable compatible release; consult the current documentation if the API changes.

| Encoder family | Native NPY | Native PNG | Meaning |
| :--- | :--- | :--- | :--- |
| TINTO, IGTD, REFINED, DeepInsight, Fotomics | `float64`, HW | Matplotlib RGBA | Scalar raster after the method-specific mapping and scaling |
| BIE/cBIE | `uint8`, HW | Matplotlib RGBA | Binary digits represented as 0 or 255 |
| Clusters monochrome | `uint8` default or `float64`, HW | Pillow L | Scaled latent coordinates; float64 before clipping and rounding |
| Clusters `mixMethod` | `uint8` default or `float64`, HWC with 3 channels | Pillow RGB | Independently scaled latent views in the stated channel order |
| Other five PNG-only classes | No native NPY | Method-dependent L, RGB or RGBA | Rendered pixels; use a conversion API if needed |

The five mapping classes have a native floating-point contract; the `format` option does not change it into a selectable `float32` or `uint8` dtype. Only Clusters exposes the `npy_dtype` option in this baseline. The five PNG-only classes are BarGraph, DistanceMatrix, Combination, FeatureWrap and SuperTML. A NumPy array decoded from their PNG is a numerical representation of those stored pixels, not a newly exposed pre-rendering raster. Tutorial 15 will deal with this distinction explicitly.

## 4. Scalar rasters, colour lookup and opacity

The MappingMethod family stores an HW float64 array and renders its PNG using Matplotlib's selected `cmap` and per-image display scaling. The colormap option changes PNG rendering, not the native NPY values. A grayscale colormap still produces RGBA; the RGB planes describe the rendered intensity and alpha describes opacity. For a nonconstant scalar array, a conceptual display transformation first rescales its values between its displayed minimum and maximum, then applies a colour lookup and digital channel representation.

$$
t_{ij}=\frac{r_{ij}-r_{\min}}{r_{\max}-r_{\min}},\qquad
(R,G,B,A)_{ij}=\mathrm{LUT}(t_{ij}).
$$

For this equation assume finite nonconstant inputs and the default per-image linear scaling; constant arrays require the renderer's explicit convention. The formula is not a universal description of all encoders. In particular, BIE uses a fixed binary rendering contract and Clusters writes already quantized rasters through Pillow. Even for a fixed scalar-to-colour LUT, identical colours do not identify a unique continuous scalar when digital quantization or repeated LUT entries are present.

![Scalar raster and RGBA representation](/images/Blog/2026-12-11-14-scalar-rgba-contract.png)

*(Figure 1. Conceptual scalar-versus-rendered layout. The illustrated 2 x 2 numbers and colour patches are teaching schematics, not library output.)*

### 4.1. Default polarity and intensity ranges

TINTO defaults to the `binary` colormap; for its conventional scalar display, higher normalized values are darker. IGTD, DeepInsight and Fotomics default to `gray`, and REFINED to `viridis`. These are rendering defaults, not a universal ordering of feature magnitude. IGTD's native path itself inverts the transform cohort's scaled values onto a 0-255 scale and fills unassigned positions with 255. Thus black may indicate high original scaled value under its grey rendering. TINTO's raster, by contrast, has its own construction and background. A native value of zero is not a universal marker for unused support. In a `viridis` display, the low endpoint is purple rather than black. Alpha is not an additional latent feature.

### 4.2. Luma versus native scalar values

Converting RGB to a scalar is a separate projection. An example used in our morphology study is the BT.601-derived weighted sum on digital R, G and B values:

$$
L=0.2989R+0.5870G+0.1140B.
$$

This is a numerical luma proxy without rounding, not a linear-light luminance measurement. Its value depends on the colormap and digital encoding. It cannot generally recover the pre-rendering array, even after dividing by 255. A high correlation between luma and a scalar proxy does not imply exact identity. Similarly, dropping alpha from RGBA is not sufficient to make three colour channels equivalent to three independently generated views.

## 5. Encoding precision versus storage dtype in BIE and cBIE

Binary Image Encoding uses the IEEE-754 representation of each preprocessed feature. The `precision` parameter is either 32 or 64. With six features and zoom one, the corresponding native arrays are 6 x 32 and 6 x 64; both use uint8, because each cell stores a binary intensity (0 or 255). The encoding precision determines the bit pattern and width, not the dtype of the pixels. The two bit strings are not generally related by appending 32 zeros: the layouts of the exponent and fraction fields differ. cBIE changes the supervised feature order, not the storage contract.

| Parameter | Values | What it controls |
| :--- | :--- | :--- |
| `precision` | 32 (default), 64 | IEEE-754 bit width before zoom |
| `correlated` | `True` (default), `False` | Supervised ordering versus classic order |
| `zoom` | Positive integer, default 1 | Repetition along the two spatial axes |
| `format` | `png`, `npy`, `both` | Storage paths; native dtype remains uint8 |

For **d** features, **p** encoded bits and zoom **z**, the binary raster has dimensions `d*z` by `p*z`; its payload is `d*p*z*z` bytes. Zoom replicates cells, not bits of extra precision. For six variables and zoom one, the raw payloads are 192 B and 384 B, respectively. Neither number is the full NPY size. This example does not assume that the higher precision improves classification or regression.

## 6. Clusters: latent intensity, clipping and numerical type

Clusters represents observations by their relationship to fitted latent structures. A K-means configuration uses distances or a configured distance transform, rather than mapping each original feature into one spatial cell. The native `npy_dtype="uint8"` option preserves the quantized raster used by its PNG writer. The opt-in `npy_dtype="float64"` requires `format="npy"` or `"both"` and stores the pre-quantization raster on the TRAIN-fitted intensity scale. A held-out value can exceed the nominal interval [0, 255]. These floats are not the original distances in arbitrary units, nor the original feature vector.

For finite values, the stock 1.4.1 quantization uses ties-to-even rounding and clipping on [0, 255]:

$$
Q(a)=\operatorname{uint8}\left(\operatorname{clip}(\operatorname{rint}(a),0,255)\right).
$$

Clipping before rounding produces the same result for these integer endpoints. Separating the two displacements makes their interpretation clear. Let **c** be the clipped value and **q** the quantized value. Then `abs(a-c)` measures the displacement from clipping, and `abs(c-q)` measures rounding. Only the latter is bounded by 0.5 intensity units (or 0.5/255 on a common normalized scale). This bound does not describe the overall PNG/NPY displacement of a mapping encoder with a colormap. A plain `astype(np.uint8)` may wrap or truncate values and must not be used as if it were the same quantization policy. We will examine general scaling policies and clipping diagnostics in Tutorial 16.

### 6.1. Three channels are not always three colours of the same scalar

`Clusters(algorithm="mixMethod", ensamMethod=["kmeans", "gaussianMix"], ...)` assigns the first strategy to R and the second to G. Each strategy is fitted on TRAIN and its intensity scaling is learned separately. The output is RGB, with unused B zero-filled. One to three distinct compatible strategies may be supplied. The float64 native array retains all three planes, including the zero plane. Even though a colormap-rendered RGBA and a mixMethod RGB raster can both be shown as colour images, the underlying channels have different semantics. The latent grid can contain padding when its number of units is not a perfect square; padding and empty channels are structural zeros, whereas a valid latent coordinate can also take a numerical value of zero. We deliberately use a fixed K=4, giving a 2 x 2 grid without spatial padding in the two occupied channels.

![Encoding precision, storage dtype and latent channels](/images/Blog/2026-12-11-14-precision-dtype-contract.png)

*(Figure 2. Conceptual distinctions between IEEE-754 width, Clusters quantization and mixMethod channel assignment. Bit strips are schematic, not complete encodings.)*

## 7. A reproducible numerical inspection notebook

Install the latest compatible stable release in a clean environment. The companion notebook records actual package versions and warns when the installed version differs from the documented baseline. If the package has already been imported in a notebook kernel, restart after upgrading.

```bash
python -m pip install --upgrade TINTOlib
python -m pip install jupyter matplotlib pillow packaging
```

In Jupyter or Colab, use `%pip install --upgrade TINTOlib` before importing the library. See the [latest official documentation](https://tintolib.readthedocs.io/en/latest/) for the current signatures. For historical reproducibility, record the exact installed release and dependencies used for a particular execution. A successful demonstration under one version does not certify future releases.

The executed notebook independently reconstructed the teaching dataset of the previous tutorials: 64 observations, six nonconstant finite numerical features, seed 42, stratified TRAIN (48) and VALIDATION (16) partitions. The source identifier and targets were kept outside the features. Shared preprocessing and encoder state were fitted on TRAIN. The paired file manifests and problem CSVs were checked against the original input rows for all 432 encoder-observation pairs (seven configurations on TRAIN and six on VALIDATION); no pairing by directory order was required. The recorded environment was Python 3.11.18, TINTOlib 1.4.1, NumPy 1.26.4, pandas 2.2.3, scikit-learn 1.6.1, Matplotlib 3.9.4 and Pillow 10.3.0. No historical dataset, neural training, HPO or reserved TEST was used.

There is one deliberate restriction: the historical IGTD native rasterization uses the extrema of the entire cohort supplied to `transform`. Although its feature mapping is fitted on TRAIN, the native intensity calculation is cohort-dependent. We therefore export IGTD on TRAIN only in this tutorial, not on the held-out cohort. This avoids presenting a transductive intensity normalization as an inductive validation pipeline. The other examples export both partitions using the fitted state. The same fixed TRAIN observation is used for cross-method illustrations; the Clusters quantization figure inspects a fixed VALIDATION observation.

### 7.1. Two scalar mapping examples

```python
from TINTOlib.tinto import TINTO
from TINTOlib.igtd import IGTD

# The notebook's helper fits on TRAIN and audits paired exports.
tinto_encoder = TINTO(problem="classification", pixels=20,
                      blur=False, zoom=1, cmap="binary",
                      random_seed=42, format="both")
igtd_encoder = IGTD(problem="classification", scale=[3, 3],
                    max_step=40, val_step=10, zoom=1,
                    cmap="gray", random_seed=42, format="both")
```

TINTO uses its default PCA mapping, and IGTD uses a small fixed layout optimization budget (not a search). The execution confirmed native HW shapes of `(20, 20)` and `(3, 3)` and decoded RGBA PNGs with opaque alpha. For the selected TRAIN observation (source ID 1280), the actual PNG matched Matplotlib's rendering of the stored scalar array using the method's own colormap exactly, in both encoders. We then applied `viridis` to that *same* native array as an explicitly labelled display control and computed its luma. This is not a REFINED experiment and no separate fit was needed for the display control. Figure 3 shows native intensity, actual rendered image, controlled chromatic image and derived luma.

Across the entire TRAIN cohort, the observed native range was 0-1 for TINTO and 0-255 for IGTD. TINTO VALIDATION ranged from 0 to approximately 0.824568. These are observed ranges under the teaching recipe, not universal bounds on future data. The selected IGTD native array ranged from approximately 95.016676 to 255. Per-image display scaling therefore remains distinct from the cohort-dependent native intensity calculation. The comparison illustrates how the same native array can have different displayed colours and luma without any change to its stored scalar values.

```python
import matplotlib as mpl
import numpy as np

# a is the selected native HW array loaded from the manifest.
norm = mpl.colors.Normalize(vmin=float(a.min()), vmax=float(a.max()))
rgba = mpl.colormaps["viridis"](norm(a), bytes=True)
luma = rgba[..., :3].astype(np.float64) @ np.array([0.2989, 0.5870, 0.1140])
```

{% assign t14_f03 = site.static_files | where: "path", "/images/Blog/2026-12-11-14-scalar-chromatic-views.png" | first %}
{% if t14_f03 %}
![Native scalar, actual PNG, controlled viridis and derived luma for TINTO and IGTD](/images/Blog/2026-12-11-14-scalar-chromatic-views.png)

*(Figure 3. Same fixed TRAIN observation under two mapping encoders. The controlled viridis and luma are derived display views of the actual native arrays. Output generated by the executed notebook.)*
{% else %}
*Figure 3 was generated by the executed notebook. If the image is not displayed, consult the corresponding output in the companion notebook.*
{% endif %}

### 7.2. BIE 32 versus 64 bits

```python
from TINTOlib.bie import BIE

bie_models = {
    p: BIE(problem="classification", precision=p, correlated=False,
           zoom=1, format="both")
    for p in (32, 64)
}
```

The two independently created classic BIE encoders were fitted on identical training rows. For both TRAIN and VALIDATION, all native NPY arrays were binary uint8, and every decoded PNG RGB plane matched its corresponding native raster exactly (alpha was 255). Figure 4 shows the same TRAIN observation, source ID 1280, at both bit widths. The native payload increased from 192 to 384 bytes, whereas the complete NPY file increased from 320 to 512 bytes. Both arrays stored one byte per cell. The comparison verifies the binary image contract, not equality between the 32- and 64-bit bit patterns. There is no prediction score in this demonstration.

{% assign t14_f04 = site.static_files | where: "path", "/images/Blog/2026-12-11-14-bie-precision-payload.png" | first %}
{% if t14_f04 %}
![Actual 32-bit and 64-bit BIE native rasters of the same observation](/images/Blog/2026-12-11-14-bie-precision-payload.png)

*(Figure 4. Same fixed TRAIN observation, different IEEE-754 bit widths, both uint8. Actual array payload and NPY file size are labelled. Output generated by the executed notebook.)*
{% else %}
*Figure 4 was generated by the executed notebook. If the image is not displayed, consult the corresponding output in the companion notebook.*
{% endif %}

### 7.3. Monochrome and RGB Clusters examples

```python
from TINTOlib.clusters import Clusters

mono = Clusters(problem="unsupervised", algorithm="kmeans",
                n_clusters=4, random_seed=42, n_init=10, format="both")
mono_float = Clusters(problem="unsupervised", algorithm="kmeans",
                      n_clusters=4, random_seed=42, n_init=10,
                      format="both", npy_dtype="float64")
mix_float = Clusters(problem="unsupervised", algorithm="mixMethod",
                     ensamMethod=["kmeans", "gaussianMix"], n_clusters=4,
                     random_seed=42, n_init=1, format="both", npy_dtype="float64")
```

The three configurations were fitted independently on X-only TRAIN. We do not assume that separately fitted models have identical latent states. Across both splits, the uint8 configuration matched its own decoded PNG exactly, and both float64 configurations reproduced their own decoded PNG exactly after the documented clipping and rounding. The mixMethod arrays and decoded PNGs had shape `(2, 2, 3)` per sample, and every value in the unused B plane was zero. The following comparison uses the actual paired arrays from a manifest entry:

```python
# native_float and decoded_png belong to the same paired export.
clipped = np.clip(native_float, 0, 255)
quantized = np.rint(clipped).astype(np.uint8)
np.testing.assert_array_equal(quantized, decoded_png)
clip_displacement = np.abs(native_float - clipped)
round_displacement = np.abs(clipped - quantized.astype(np.float64))
assert round_displacement.max() <= 0.5 + 1e-12
```

The notebook recorded the minimum and maximum and counts of values outside the nominal range for both splits, including structural zeros. Figure 5 annotates the fixed VALIDATION observation (source ID 1266) and the separate channel planes of the RGB array. Its raw float panels use nominal display limits but annotate actual values. The rounding and clipping diagnostics for the complete cohorts were as follows:

| Float64 configuration | Split | Values above 255 / cells | Max. clipping displacement | Max. rounding displacement |
| :--- | :--- | ---: | ---: | ---: |
| Clusters K-means | TRAIN | 1 / 192 | 2.84e-14 | 0.499065 |
| Clusters K-means | VALIDATION | 0 / 64 | 0 | 0.497470 |
| mixMethod | TRAIN | 0 / 576 | 0 | 0.499221 |
| mixMethod | VALIDATION | 1 / 192 | 1.88e-6 | 0.491849 |

No cell was below zero. All rounding displacements were at most 0.5 intensity units. The two positive excursions above 255 were numerically very small; their clipping displacements do not demonstrate substantial saturation in this fixture. The separate analytical example in the notebook (including -20 and 270) illustrates how clipping can be much larger than rounding. Counts include unused channel cells and must not be interpreted as counts of original features. These diagnostics describe the observed numerical behavior, not predictive performance or a general guarantee for holdout data.

{% assign t14_f05 = site.static_files | where: "path", "/images/Blog/2026-12-11-14-clusters-precision-channels.png" | first %}
{% if t14_f05 %}
![Actual Clusters pre-quantization values, rounding and mixMethod RGB channels](/images/Blog/2026-12-11-14-clusters-precision-channels.png)

*(Figure 5. Fixed VALIDATION observation, monochrome and mixMethod float64 configurations. Raw values, clipped values, decoded pixels and rounding displacement are distinct. The R/G latent channels and zero-filled B plane are shown separately. Output generated by the executed notebook.)*
{% else %}
*Figure 5 was generated by the executed notebook. If the image is not displayed, consult the corresponding output in the companion notebook.*
{% endif %}

## 8. Inspecting the file and array contracts

The executed notebook produced `pixel_contracts.csv` with actual array shapes, dtypes, min/max values, decoded PNG modes, native array payloads and on-disk logical file sizes. The row at index zero was chosen in advance in each split. The following table reports the actual measurements for the same selected TRAIN observation (source ID 1280), as printed by the notebook. All seven native shapes and payloads matched the analytical expectations.

| Example | Native shape / dtype | Payload (B) | NPY file (B) | PNG mode | PNG file (B) |
| :--- | :--- | ---: | ---: | :--- | ---: |
| TINTO | `(20,20)` / float64 | 3,200 | 3,328 | RGBA | 218 |
| IGTD (TRAIN only) | `(3,3)` / float64 | 72 | 200 | RGBA | 187 |
| BIE 32 | `(6,32)` / uint8 | 192 | 320 | RGBA | 261 |
| BIE 64 | `(6,64)` / uint8 | 384 | 512 | RGBA | 329 |
| Clusters K=4 uint8 | `(2,2)` / uint8 | 4 | 132 | L | 71 |
| Clusters K=4 float64 | `(2,2)` / float64 | 32 | 160 | L | 71 |
| mixMethod K=4 float64 | `(2,2,3)` / float64 | 96 | 224 | RGB | 79 |

In these individual files the NPY container added 128 bytes to each native payload. This observed overhead is not a universal NPY header size. The compressed PNG sizes varied with the rendered content. Although each selected PNG file was smaller than its paired NPY, this small teaching example is not a dataset-wide storage benchmark and does not establish a general compression or performance advantage.

A 4-byte raster does not imply a 4-byte NPY file. Nor does a 96-byte RGB float payload imply three independent observations. Actual file sizes are obtained from the filesystem (`Path.stat().st_size`), while `a.nbytes` reports the uncompressed native array payload. `b.nbytes` describes the decoded PNG array, not the compressed file. The notebook verified these representations, but did not benchmark I/O, memory allocation or training. Do not rank encoders using the payload table: the methods represent different quantities and use different geometries.

## 9. Structural support, background and padding

A background intensity is not a definition of unoccupied space. In a mapping encoder the feature-position CSV records assigned grid positions before zoom; several features can share a coordinate. A zero at an assigned location can be a valid encoded value. An unassigned location can become nonzero in rendered RGB, as illustrated by a low-end viridis colour. A model may also add external padding after loading, producing another type of support. Clusters has latent positions rather than a feature-coordinate CSV; its unused channel is a structural property of the specified mixMethod recipe. Without explicit masks or mapping information, counting zero-valued cells conflates these cases.

This matters when computing statistics over the raster. A mean over all pixels depends on the proportion of background and padding. Spatial autocorrelation depends on the values, the spatial domain and the neighbour graph. Two representations with the same assigned positions need not have the same descriptor values after changing intensity encoding or channel semantics. We do not compute these research descriptors in the tutorial; the appropriate domain and adjacency must be specified for a separate morphological analysis.

## 10. Choosing an appropriate numerical contract

| Research objective | Suggested starting point | Check before using |
| :--- | :--- | :--- |
| Inspect or reproduce an existing visual pipeline | Native PNG | Correct colormap, polarity, alpha and scaling |
| Investigate the native scalar raster | MappingMethod NPY | Geometry, actual range and fitted preprocessing |
| Analyze binary bit patterns | BIE NPY | Bit width, row order and binary intensity levels |
| Reproduce quantized Clusters pixels | Clusters `npy_dtype="uint8"` | Within-pair identity with decoded PNG |
| Investigate pre-quantization latent values | Clusters `npy_dtype="float64"` | Out-of-range values and a defined downstream scale |
| Compare latent views | `mixMethod` RGB HWC | Channel order, separate scaling and unused channels |

None of these choices is universally optimal. Use a float representation when the relevant distinctions would be lost by quantization and the downstream model is designed to consume them. Use a quantized representation when digital equality, legacy compatibility or the intended numerical contract requires it. Record the loader's eventual dtype and normalization as a separate step. A model trained on rendered pixels may receive materially different inputs if a user substitutes native floats at inference, even if the array has the expected dimensions.

## 11. Reproducibility checklist

- Record the actual software versions and encoder configuration, including `precision`, `cmap`, `zoom`, `format`, `npy_dtype` and `ensamMethod` where applicable.
- Split observations before fitting preprocessing and encoder state. Document any method-specific cohort-dependent normalization separately; do not treat it as TRAIN-fitted scaling.
- Pair by observation identity and preserve the original feature schema; audit manifests before inspecting values.
- Check array shape, dtype, channel mode, finite values, min/max and actual range. Do not infer the meaning of a pixel from a filename or colour.
- Compare pre-clipping, clipped and quantized arrays under a common scale; measure numerical displacement separately from rendering.
- Keep native and converted NPY distinct. Do not silently substitute representations in a trained model.
- Define structural support and adjacency independently of intensity for morphology; measure storage, I/O and prediction separately if relevant.

## 12. Research-informed findings: numerical meaning and morphology

Our ongoing work on spatial morphology in tabular-to-image learning (*Spatial Morphology in Tabular-to-Image Learning: Cross-Method Experiments with CNNs and ViTs*, working manuscript, not yet published) studies the consequences of encoding and rendering contracts. The following qualitative findings originate in that separate research, not in this teaching notebook. They are conditional on the studied datasets, frozen representations and experimental protocols. No unpublished numerical performance estimates are reproduced here.

**Finding 1 - A scalar proxy and the rendered chromatic image need not have the same morphology.** The SUP-G1-CHROMA analysis used matched REFINED ORIGINAL TRAIN images, comparing the red, green and blue planes, a BT.601-derived luma and a quantized relative-intensity proxy recovered from the frozen viridis LUT. The latter was not the original continuous pre-rendering array. The study found high rank agreement between luma and the scalar proxy for Moran and Geary spatial autocorrelation descriptors, but absolute agreement was not exact. Individual channel profiles were more heterogeneous; even the direction of a near-zero domain contrast could change. The spatial domain and neighbour graph were held common between views. These results do not establish that all RGB channels are interchangeable, that luma recovers the original features, or that morphology is a causal explanation of predictions.

*Practical implication:* when the research question concerns the numerical scalar raster, prefer native scalar export. If only a chromatic image is available, document the scalar proxy, its limitations and the LUT. For questions about the rendered RGB image, inspect the channels explicitly and use a declared support domain. The controlled viridis example in this tutorial demonstrates the distinction without reproducing the historical REFINED campaign.

**Finding 2 - Channel polarity and support semantics matter.** The historical numerical-representation study (FINAL-R03) observed particularly large tensor displacements for TINTO and REFINED native PNG versus NPY routes compared with several other mapping routes. Those displacements reflected the rendering polarity and colour lookup, not just 8-bit rounding. Background and padding had their own numerical meaning. SUP-G1-CHROMA also documented non-black viridis background: a rendered low-end colour should not be mistaken for a valid feature or for model padding.

*Practical implication:* define the support and range in native coordinates, preserve masks where needed, and document the loader. Do not count black pixels or nonzero pixels as occupied features without method-specific evidence.

**Finding 3 - More stored precision does not establish more predictive utility.** FINAL-R03 found exact digital-value and tensor identity for controlled common-contract 8-bit representations. The historical Clusters float control stored values after common clipping but before rounding; it did not provide a uniform predictive advantage over quantized inputs. This differs from the stock 1.4.1 float64 exporter, which stores values before both clipping and rounding. Storage precision cannot restore information already discarded through clipping or upstream feature aggregation. The study's historical predictive endpoints were descriptive; they are not an independent confirmation or a certification of the latest release.

*Practical implication:* distinguish the information retained by an encoder from the precision of its storage. Before changing dtype or channel construction in a neural pipeline, compare the actual consumed tensors and validate the new input contract. These methodological recommendations extend Tutorial 13, without asserting a universal ranking of formats, encoders or architectures.

## 13. Conclusions

Native NPY is valuable because it exposes the encoder-specific numerical array directly. MappingMethod scalar float64 arrays, BIE binary uint8 arrays and Clusters latent HW/HWC rasters are different representation contracts. IEEE-754 bit width, storage dtype and channel count are distinct controls. Quantization must distinguish clipping from rounding; scalar-to-colour rendering must distinguish channel semantics from native intensity. The executed companion notebook verified these contracts and generated Figures 3-5 from a small independent teaching dataset using TINTOlib 1.4.1. It confirmed the selected scalar-to-PNG rendering contracts, exact BIE and quantized Clusters within-pair equality, the mixMethod channel layout and the rounding bound, while distinguishing actual file sizes from array payloads. It did not measure predictive superiority. The ongoing morphology study reinforces why numerical representation, structural support and model-input consistency matter. The next article will focus on explicit conversion rather than native raster generation.

## 14. Exercises

1. Calculate the uncompressed payload of a `(32,32)` scalar float64 array and a `(32,32,4)` RGBA uint8 array. Explain why the two file sizes cannot be predicted from those payloads alone.
2. Explain why BIE's `precision=64` does not mean that each output pixel is stored as float64. Derive the shape and payload for six features with zoom two.
3. Suppose a Clusters raw intensity is 280.3. Separate its clipping displacement and rounding displacement under the documented quantization rule.
4. Compare a native RGB mixMethod raster with the RGBA rendering of a scalar array. Which interpretation of channels is appropriate for each?
5. Why does high rank correlation between luma and a recovered quantized scalar not establish exact numerical equivalence? Describe a controlled comparison that would answer the numerical question without training a neural network.

## 15. References and resources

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

- **Additional versioned references:** [IGTD intensity and layout](https://github.com/oeg-upm/TINTOlib/blob/d6283cd7f15946183f5ab7edc8b547aa39a5fbc4/TINTOlib/igtd.py) and [mixMethod guide](https://github.com/oeg-upm/TINTOlib-Documentation/blob/a83e7b916accf666fd3fe40d35dc2fac06ff4efe/docs/source/clusters_mixmethod.rst).

---

## Where to go next

The next article, **From PNG to NumPy and Back: Image Conversion in TINTOlib**, will explain single and batch conversion of stored raster files, including preservation of decoded digital values and the limits of conversion.

{% include blog-footer.html %}
