---
layout: single
published: true
mathjax: true
title: "Migrating to TINTOlib 1.4.3: New Defaults, Deprecated Parameters and Reproducible Images"
date: 2027-01-07
last_modified_at: 2027-01-07
permalink: /blog/2027/01/15-tintolib-1-4-3-migration/
author_profile: true
read_time: true
share: true
related: true
classes: wide-blog-post
category: "TINTOlib"
categories:
  - "TINTOlib"
  - "Synthetic Images"
  - "Tabular-to-Image"
  - "APIs"
tags:
  - "Migration"
  - "TINTOlib 1.4.3"
  - "Default values"
  - "Deprecated parameters"
  - "Backward compatibility"
  - "Saved encoders"
description: "Upgrade to TINTOlib 1.4.3: new defaults, deprecated parameters, exact replacements and the settings that reproduce the images of TINTOlib 1.4.2."
excerpt: "A practical guide to the new defaults and deprecated parameters of TINTOlib 1.4.3, with the exact settings that recover earlier images."
image: /images/Blog/2027-01-07-15-tintolib-1-4-3-migration.jpeg
header:
  teaser: /images/Blog/2027-01-07-15-tintolib-1-4-3-migration.jpeg
post_number: 15
short_title: "Migrating to TINTOlib 1.4.3"
series: releases
topics:
  - "API and migration"
  - "Data leakage and reproducibility"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Migration · Reproducibility</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Migrating to TINTOlib 1.4.3</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">See what changes when you upgrade, update the deprecated parameters and recover the images of earlier versions.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">New defaults</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">image_size</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">relocate</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">FutureWarning</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-07-15-tintolib-1-4-3-migration.jpeg" alt="Conceptual illustration of old TINTOlib parameters replaced by the current ones" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
  </div>
</div>

---

## Tutorial metadata

- **Author:** Manuel Castillo-Cara, PhD
- **Affiliation:** Dpt. of Artificial Intelligence, Universidad Nacional de Educación a Distancia (UNED), Spain
- **Role:** Researcher, Professor, and TINTOlib Python Library Developer
- **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) unless otherwise stated. The TINTOlib package has its own license.
- **Software:** [TINTOlib](https://pypi.org/project/TINTOlib/), version 1.4.3 or later. The notebook records the installed version.
- **Official documentation:** [English (latest)](https://tintolib.readthedocs.io/en/latest/) · [Spanish (latest)](https://tintolib.readthedocs.io/es/latest/).
- **Level:** Intermediate. You need basic Python and some experience with TINTOlib.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-07-15-tintolib-1-4-3-migration.ipynb).

> **Evidence status.** The cover and Figures 1–2 are conceptual illustrations. Figure 3 is an output of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 12](/blog/2026/12/12-tintolib-bie-cbie/) covered binary encoding, [Tutorial 13](/blog/2026/12/13-tintolib-native-image-export/) native export and [Tutorial 14](/blog/2026/12/14-tintolib-pixel-values-precision/) pixel values. Version 1.4.3 changed several defaults, so the series pauses here to explain the migration. Image conversion, raster scaling and the complete workflow, announced in those tutorials as numbers 15, 16 and 18, will come later in the series.

## Video overview

{% assign t15_video = site.static_files | where: "path", "/video/Blog/2027-01-07-15-tintolib-1-4-3-migration.mp4" | first %}
{% if t15_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-07-15-tintolib-1-4-3-migration.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-07-15-tintolib-1-4-3-migration.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-07-15-tintolib-1-4-3-migration.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to list the images that change when you upgrade to TINTOlib 1.4.3, replace the deprecated parameters without changing your results, recover the images of version 1.4.2 when an experiment needs them, and find the calls to review in an existing project.

## 1. Why an upgrade can change your images

A synthetic image depends on the data and on every parameter of the encoder, including the ones you did not write. If a default changes, the same line of code can give a different image. For a finished experiment this matters: a model trained on one kind of image should not receive another.

TINTOlib 1.4.3 changes some defaults because the new values are a better starting point. It also renames the size parameters so that all the encoders use the same name. These are two different situations:

- **A changed default** gives a different image without any warning, because your call is still valid.
- **A deprecated parameter** gives the same image as before and emits a `FutureWarning` that tells you what to write instead.

{% assign t15_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-07-15-migration-decision.jpeg" | first %}
{% if t15_fig1 %}
![Decision diagram for upgrading to TINTOlib 1.4.3](/images/Blog/2027-01-07-15-migration-decision.jpeg)

*(Figure 1. Conceptual guide. New projects can use the new defaults. Projects that must reproduce earlier images need explicit settings.)*
{% endif %}

## 2. Install or upgrade

```bash
python -m pip install --upgrade TINTOlib
python -m pip show TINTOlib
```

If you upgrade from a notebook that has already imported TINTOlib, restart the kernel. Python keeps the code that it loaded first, so the new parameters would fail with `unexpected keyword argument 'image_size'` even though `pip` shows version 1.4.3.

Record the version together with your results. If a published experiment used an earlier version, keep an environment with that version as well. The settings in this tutorial reproduce its images, but the exact environment also fixes NumPy, SciPy and scikit-learn.

## 3. What changes if you change nothing

| Encoder | With the same code, 1.4.3 does this | To obtain the 1.4.2 images |
| :--- | :--- | :--- |
| TINTO | Gives each feature its own pixel when the configuration allows it | `relocate=None` |
| DeepInsight, Fotomics | Moves the features that share a pixel when the configuration allows it | `relocate=None` |
| IGTD | Uses a square canvas with side `ceil(sqrt(F))` for `F` features, instead of 6 × 6 | `image_size=(6, 6)` |
| TINTO with `submatrix=False` and `blur=True` | Draws each image without using the other samples | `train_m=True` and `relocate=None` |
| SuperTML with variable font (`feature_importance=True`) | Shuffles the training samples with `random_seed` | See section 7 |
| FeatureWrap | Learns its intervals on TRAIN only | Same images with `fit_transform`; see section 7 |
| BIE, BarGraph, DistanceMatrix, Combination | Same images | Nothing |
| REFINED, Clusters | Same images, with one exception in Clusters described in the [migration guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/MIGRATION_1.4.3.md) | Nothing |

The new defaults have a reason. Two features on the same pixel cannot both be seen, so relocation gives them separate pixels. A fixed 6 × 6 canvas in IGTD was too small for more than 36 features and left many empty pixels with few.

> Relocation improved development-set performance in most of our comparisons (97 of 132), but not in every dataset or architecture. The comparisons used 20x20, PCA and no blur; Fotomics was evaluated with MinMax scaling and `outliers_treatment='max/min'`, not with its defaults (LogScaler and `'zero'`).

The new default is therefore a reasonable start, not a guarantee. If the choice matters for your problem, compare both options on your validation data.

## 4. Deprecated parameters

These parameters still work. Each valid use emits one `FutureWarning`. They will be removed in a future version, without a date yet.

| Encoder | Deprecated | Write instead |
| :--- | :--- | :--- |
| TINTO, SuperTML | `pixels=n` | `image_size=(n, n)` |
| IGTD | `scale=[h, w]` | `image_size=(h, w)` |
| DeepInsight, Fotomics | `image_dim=n`, also as first positional argument | `image_size=(n, n)` |
| FeatureWrap | `size=(h, w)` | `image_size=(h, w)` |
| TINTO | `train_m` | Omit it |
| DeepInsight, Fotomics | `relocate=True` or `False` | `relocate="lsa"` or `relocate=None` |
| DeepInsight, Fotomics | `algorithm_opt` | `relocate="lsa"` or `relocate="greedy"` |
| Clusters | `normalize` | Omit it; it has no effect |

For example, `TINTO(pixels=20)` shows this message:

```text
`pixels` is deprecated and will be removed in a future version; use `image_size=(20, 20)` instead.
```

Three details avoid mistakes:

1. `image_size` is always `(height, width)`. A single number such as `image_size=20` raises `TypeError`.
2. A deprecated size and `image_size` cannot be used in the same call.
3. `algorithm_opt="greedy"` **without** relocation selects another step of the method, the initial assignment. It has no exact replacement, so keep it in that case. Changing it to `relocate="greedy"` would also move features.

The notebook creates ten old calls and their replacements. It checks that every old call warns once and that no replacement does. It then fits both versions of TINTO, IGTD, DeepInsight and FeatureWrap and checks that the 16 validation rasters are identical.

## 5. Two ways to migrate

**For a new project**, update the names and keep the new defaults:

```python
# Before
encoder = TINTO(problem="regression", pixels=20, blur=False)

# TINTOlib 1.4.3
encoder = TINTO(problem="regression", image_size=(20, 20), blur=False)
```

**For a project that must keep its images**, update the names and write the earlier values:

```python
tinto = TINTO(problem="regression", image_size=(20, 20), blur=False, relocate=None)
deep = DeepInsight(problem="regression", image_size=(20, 20), relocate=None)
igtd = IGTD(problem="regression", image_size=(6, 6))
```

In both cases it is good practice to write the parameters that define the image even if they match the default. The code then says what the experiment used, and a later change of default does not affect it.

{% assign t15_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-07-15-old-new-parameters.jpeg" | first %}
{% if t15_fig2 %}
![Old size parameters and the single image_size parameter](/images/Blog/2027-01-07-15-old-new-parameters.jpeg)

*(Figure 2. Conceptual summary. Four parameter names from six encoders become image_size, always as height and width.)*
{% endif %}

## 6. See the difference

The notebook uses the teaching table of Tutorials 12 to 14: 64 rows, six features, 48 TRAIN and 16 VALIDATION rows. It fits TINTO, DeepInsight and IGTD with the new defaults and with the 1.4.2 settings, and prints a table with the canvas and the number of collisions.

A collision is a feature that has no pixel of its own. With the 1.4.3 defaults, TINTO and DeepInsight have none here; with the 1.4.2 settings, each of them has one, so only five rings are visible. With six features, the IGTD canvas goes from 6 × 6, with 30 empty pixels, to 3 × 3, with three.

```python
encoder = TINTO(problem="unsupervised", format="npy", random_seed=42)
encoder.fit(train)
print(encoder.relocate)                          # "lsa": the value applied in fit
print(encoder.layout_statistics_["n_collisions"])
print(encoder.spatial_metadata_["logical_shape"])
```

{% assign t15_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-07-15-defaults-comparison.png" | first %}
{% if t15_fig3 %}
![Images of the same row with 1.4.3 defaults and with 1.4.2 settings](/images/Blog/2027-01-07-15-defaults-comparison.png)

*(Figure 3. Output of the companion notebook. The same validation row encoded by TINTO, DeepInsight and IGTD. Rings mark the pixel of each feature; the bright area in the IGTD panels is made of empty pixels.)*
{% endif %}

## 7. Changes that you cannot undo with a parameter

Some corrections do not have a compatibility option:

- **FeatureWrap** used to calculate its intervals again in each `transform`, so an image depended on the rest of the batch. It now learns them in `fit`. The images of `fit_transform` on the same data do not change; those of `transform` on new data can. A FeatureWrap encoder saved with 1.4.2 or earlier must be fitted again.
- **`transform` requires the columns of `fit`**, with the same names and order. Before, a different order could give wrong images without an error.
- **SuperTML with variable font** now takes its order from `random_seed`. If you called `np.random.seed(s)` before fitting in 1.4.2, `random_seed=s` gives the same order. Runs without a seed cannot be repeated.

If you come from 1.4.1 or earlier, two changes of version 1.4.2 also matter. IGTD learns its intensity limits on TRAIN and draws PNG files with a fixed 0–255 scale. And the relocation cost of DeepInsight and Fotomics was corrected, so fitting again with relocation can give another layout. [Tutorial 13](/blog/2026/12/13-tintolib-native-image-export/) described native NPY export in seven encoders; since 1.4.2 all twelve support it.

## 8. Saved encoders

A saved encoder keeps its canvas, layout and relocation. When you load it, TINTOlib does not fit it again and does not show warnings:

```python
encoder = TINTO(problem="regression")
encoder.loadHyperparameters("tinto_project.pkl")
encoder.transform(new_data, "images/new_data")
```

This is the safest way to add images to an existing experiment. There are two limits: FeatureWrap encoders from earlier versions must be fitted again, and encoders saved with 1.4.3 are not supported by earlier versions. Load pickle files only from sources you trust, because opening one can run code.

## 9. Find the calls to review

A `FutureWarning` appears only when the line runs, and a changed default gives no warning at all. For a large project it is easier to read the code first. The notebook includes `scan_path`, a short function that reads `.py` files and notebooks without running them:

```python
from pathlib import Path

for file in Path("my_project").rglob("*.py"):
    for finding in scan_path(file):
        print(finding)
```

It reports deprecated parameters, Boolean values of `relocate`, calls to TINTO, DeepInsight and Fotomics that do not set `relocate`, and calls to IGTD that do not set the size. It cannot see arguments passed as `**options`, so review those by hand.

To make sure that no deprecated call remains, turn the warnings into errors in your tests:

```bash
python -W error::FutureWarning my_script.py
```

Other libraries can also emit `FutureWarning`, so read the message before you assume that it comes from TINTOlib.

## 10. Migration checklist

1. Write down the current version and keep that environment until you finish.
2. Upgrade and run the scanner on your project.
3. Replace the deprecated parameters.
4. Decide, encoder by encoder, between the new defaults and the earlier images.
5. Write that decision in the code: `relocate`, `image_size` and `random_seed`.
6. If the images change, generate all the splits again and train the model again. Do not mix images from two configurations.
7. Save the fitted encoder with the model.

## 11. Conclusions

Upgrading to TINTOlib 1.4.3 needs two separate decisions. The first is mechanical: the size parameters are now `image_size=(height, width)`, and the old names give the same images while they exist. The second is methodological: TINTO, DeepInsight and Fotomics avoid collisions by default and IGTD adapts its canvas to the number of features. New projects can use those defaults. Finished experiments can keep their images with `relocate=None` and `image_size=(6, 6)`. In both cases, explicit parameters make the result easier to reproduce.

## 12. Exercises

1. Classify these calls as "same image, warning", "different image, no warning" or "no change": `TINTO(pixels=20, relocate=None)`, `IGTD()` with 30 features, `IGTD()` with 12 features and `DeepInsight(image_size=(20, 20))`.
2. Rewrite `DeepInsight(20, "regression", relocate=True)` for TINTOlib 1.4.3. Which argument is easy to miss?
3. Explain why `algorithm_opt="greedy"` without relocation should not be replaced by `relocate="greedy"`.
4. A colleague trained a CNN with TINTO images from 1.4.2 and wants to classify new samples after upgrading. Describe two correct ways to generate the new images.
5. Run the scanner on one of your projects. Are there calls it cannot analyze? How would you review them?

## 13. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [migration guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/MIGRATION_1.4.3.md) and [changelog](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/CHANGELOG.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Sharma, A., Vans, E., Shigemizu, D., Boroevich, K. A., & Tsunoda, T. (2019). DeepInsight: A methodology to transform a non-image data to an image for convolution neural network architecture. *Scientific Reports, 9*, 11399. [DOI: 10.1038/s41598-019-47765-6](https://doi.org/10.1038/s41598-019-47765-6).
- Zhu, Y., Brettin, T., Xia, F., Partin, A., Shukla, M., Yoo, H., Evrard, Y. A., Doroshow, J. H., & Stevens, R. L. (2021). Converting tabular data into images for deep learning with convolutional neural networks. *Scientific Reports, 11*, 11325. [DOI: 10.1038/s41598-021-90923-y](https://doi.org/10.1038/s41598-021-90923-y).

### TINTOlib research line

- **Scientific Articles** (TINTOlib research line):  
    - Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **A comprehensive benchmark of spatial encoding methods for tabular data with deep neural networks**. *Information Fusion, 130*, 104088. DOI: [10.1016/j.inffus.2025.104088](https://doi.org/10.1016/j.inffus.2025.104088).
    - Liu, J., González-Fernández, D., Castillo-Cara, M., & García-Castro, R. (2025). **TINTOlib: A Python library for transforming tabular data into synthetic images for deep neural networks**. *SoftwareX, 32*, 102444. DOI: [10.1016/j.softx.2025.102444](https://doi.org/10.1016/j.softx.2025.102444).
    - Castillo-Cara, M., Martínez-Gómez, J., Ballesteros-Jerez, J., García-Varea, I., García-Castro, R., & Orozco-Barbosa, L. (2025). **MIMO-Based Indoor Localisation With Hybrid Neural Networks: Leveraging Synthetic Images From Tidy Data for Enhanced Deep Learning**. *IEEE Journal of Selected Topics in Signal Processing, 19*(3), 559–571. DOI: [10.1109/JSTSP.2025.3555067](https://doi.org/10.1109/JSTSP.2025.3555067).
    - Escalera-González, F., Castillo-Cara, M., Rincón-Zamorano, M., & Orozco-Barbosa, L. (2026). **PermGrad: Interpretable Hybrid Neural Networks with synthetic images for tabular data**. *Knowledge-Based Systems, 350*, 116507. DOI: [10.1016/j.knosys.2026.116507](https://doi.org/10.1016/j.knosys.2026.116507).
    - Mondragon-Ruiz, G., Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **Interpretable CNN–KAN hybrid architectures for tabular data with synthetic image encoding**. *Information Processing & Management, 63*(8), 104954. DOI: [10.1016/j.ipm.2026.104954](https://doi.org/10.1016/j.ipm.2026.104954).
    - Martínez-Moreno, S., Liu, J., Castillo-Cara, M., Suni-Lopez, F., & García-Castro, R. (2026). **CLUSTERS: Instance-Centric Synthetic Images for Tabular Learning and Functional Analysis of Hybrid Fusion**. *HAL Open Science* (preprint). [HAL: hal-05755301](https://hal.science/hal-05755301/).

---

## Where to go next

The next article, **Choosing the Image Size in TINTOlib**, explains the new `image_size` parameter in detail: square and compact canvases, rectangles, empty pixels and inputs for CNNs and Vision Transformers.

{% include blog-footer.html %}
