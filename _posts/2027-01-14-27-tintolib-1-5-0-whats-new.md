---
layout: single
published: true
mathjax: true
title: "What's New in TINTOlib 1.5.0: Morphology Reports, a Target Parameter and Images in Memory"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/27-tintolib-1-5-0-whats-new/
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
  - "TINTOlib 1.5.0"
  - "Release notes"
  - "target"
  - "Morphology report"
  - "Backward compatibility"
  - "Warnings"
description: "What changes in TINTOlib 1.5.0: a summary after fit, the target parameter, images in memory, single-channel PNG and the morphology module."
excerpt: "An overview of TINTOlib 1.5.0 and a short upgrade guide from 1.4.3."
image: /images/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.jpeg
header:
  teaser: /images/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.jpeg
post_number: 27
short_title: "What's new in 1.5.0"
series: releases
topics:
  - "API and migration"
  - "Morphology diagnosis"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.5.0 · Release Notes · Upgrade Guide</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">What's New in TINTOlib 1.5.0</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">See what your synthetic images hold, choose the column to predict and get the images without writing files.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">morphology</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">target</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">transform_to_arrays</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">png_channels</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.jpeg" alt="Conceptual illustration of the new features of TINTOlib 1.5.0" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
  </div>
</div>

---

## Tutorial metadata

- **Author:** Manuel Castillo-Cara, PhD
- **Affiliation:** Dpt. of Artificial Intelligence, Universidad Nacional de Educación a Distancia (UNED), Spain
- **Role:** Researcher, Professor, and TINTOlib Python Library Developer
- **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) unless otherwise stated. The TINTOlib package has its own license.
- **Software:** [TINTOlib](https://pypi.org/project/TINTOlib/), version 1.5.0 or later. The notebook records the installed version.
- **Official documentation:** [English (latest)](https://tintolib.readthedocs.io/en/latest/) · [Spanish (latest)](https://tintolib.readthedocs.io/es/latest/).
- **Level:** Intermediate. You need basic Python and some experience with TINTOlib.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-27-tintolib-1-5-0-whats-new.ipynb).

> **Evidence status.** The cover and Figures 1 and 2 are conceptual illustrations. Figure 3 is an output of the companion notebook, which uses the wine data set of scikit-learn with seed 42. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance. Printed values were obtained on macOS (Apple silicon) and can differ with other versions of the libraries.

---

> **Series note.** This article gives the overview of version 1.5.0 and the upgrade from 1.4.3. [Images in memory](/blog/2027/01/28-tintolib-arrays-single-channel-png/) and the [morphology report](/blog/2027/01/29-tintolib-first-morphology-report/) have their own articles.

## Video overview

{% assign t27_video = site.static_files | where: "path", "/video/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.mp4" | first %}
{% if t27_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-27-tintolib-1-5-0-whats-new.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to list what is new in TINTOlib 1.5.0, predict what changes in an existing project after upgrading, control the summary that `fit` prints, and choose the column to predict with `target`.

## 1. The release at a glance

| Novelty | What it does | Where to read more |
| :--- | :--- | :--- |
| Summary after `fit` | Prints what the synthetic images of the TRAIN features hold | Section 3 |
| `target` | Selects the column to predict by position or name | Section 4 |
| `transform_to_arrays` | Returns the synthetic images in one array, without files | Tutorial 28 |
| `png_channels`, `gray_from_rgba` | Writes and reads single-channel PNG files | Tutorial 28 |
| `TINTOlib.morphology` | Describes what each feature does in the image and what each pixel holds | Tutorials 29 to 31 |
| New warning | Tells you when the features do not fit in the image size | Section 6 |
| `mds_init` | Sets where the scaling of `REFINED` starts. **Its default changes the layouts** | Section 2 |

{% assign t27_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-27-release-map.jpeg" | first %}
{% if t27_fig1 %}
![Map of the new features of TINTOlib 1.5.0 around the encoder](/images/Blog/2027-01-14-27-release-map.jpeg)

*(Figure 1. Conceptual illustration. The new tools work on a fitted encoder and its TRAIN features.)*
{% endif %}

## 2. Upgrade, and what stays the same

```bash
python -m pip install --upgrade "TINTOlib>=1.5.0"
python -m pip show TINTOlib
```

Restart the kernel if the notebook had already imported TINTOlib.

With the same arguments, the files on disk are identical to those of version 1.4.3 in eleven of the twelve encoders. The exception is `REFINED`, whose default changes, as explained below. The other change in behavior by default is the printed summary. Images of the other eleven encoders do not need to be generated again because of this upgrade. Record the version anyway: the exact values also depend on NumPy, SciPy and scikit-learn.

### `REFINED` now starts from classical scaling

`REFINED` places the features with multidimensional scaling (MDS) followed by hill climbing. The new keyword argument `mds_init` sets where that scaling starts:

| `mds_init` | Start of the scaling | Effect of `random_seed` on the layout |
| :--- | :--- | :--- |
| `"classical"` (new default) | Classical (Torgerson) scaling of the distances between features, which uses no random numbers | None |
| `"random"` | The start of 1.4.3 | Different seeds can give different layouts |

**A new fit of `REFINED` gives different images from 1.4.3** unless you pass `mds_init="random"`, which reproduces them with the same scikit-learn version and the same environment:

```python
from TINTOlib.refined import REFINED

encoder = REFINED(problem="classification", mds_init="random")  # start of 1.4.3
```

**Migration.** Until 1.4.3 the scaling started at random; since 1.5.0 the default is `"classical"`. Keep `mds_init="random"` in an experiment that must reproduce its earlier images, or generate them again and record the new setting. Models saved by earlier versions keep their layout and load with `"random"`.

The default was chosen for the stability of the layout. With the same TRAIN rows, the classical start uses no random numbers: in checks on four scikit-learn data sets (breast cancer, wine, diabetes and digits), the layout did not change with the order of the columns (ten permutations per data set), the random seed or the number of MPI processes. This does not refer to stability under changes of the data, and the default was not chosen for predictive performance.

The classical layout still changes with the training data and may differ between scikit-learn versions. It can depend on the order of the columns when features are identical or several solutions are equally good, and `fit` warns when the classical solution is not unique. The companion notebook does not run `REFINED`, which needs MPI.

Two ambiguous inputs now raise a clear `ValueError`: a target column whose name is repeated in the data, and data that hold only the target column (see section 5).

## 3. The summary after `fit`

```python
from TINTOlib.tinto import TINTO

encoder = TINTO(problem="classification", target="cultivar")
encoder.fit(train)
```

With the wine data of the notebook (13 features, 133 TRAIN rows), the summary begins like this:

```text
MORPHOLOGY REPORT: what your synthetic images hold
==================================================
TINTO (no blur, relocated): 13 features, synthetic images of 20x20 pixels, 133 training
rows.

YOUR FEATURES
  All 13 features change the synthetic image, and no two of them share a pixel.
  In this check, no feature was lost.

YOUR PIXELS
  The features change 13 of the 400 pixels (3.2%). The other 387 do not hold any
  feature. ...
```

It then says what to look at before training and how to get the complete report.

**Reading the output.** The first block answers whether each feature reaches the synthetic image: here the 13 do, each on its own pixel. The second one shows how little of the canvas is used: 13 of 400 pixels. That is expected for a method that writes one pixel per feature without blur; it is a description of the representation, not a fault. In the same run, the section `LOOK AT THIS BEFORE YOU TRAIN` has one item, the gray levels of the PNG files, which are scaled image by image. The summary proposes `png_clip="auto"` or `format="npy"`.

Things to know about it:

- It describes the synthetic images. It does not predict the performance of a model.
- It uses up to 200 rows of TRAIN, and the fit takes somewhat longer. It has a limit of about 30 seconds; a step that has started is not cut short.
- It does not change the files or the fitted encoder, and an error inside the summary does not stop the fit.
- `transform` and `transform_to_arrays` print nothing.

```python
encoder.fit(train, report=False)          # hide it in this call
```

```bash
export TINTOLIB_REPORT=0                  # hide it in every fit
```

In a cross-validation or a hyperparameter search, hide it: you would get one summary per fold and pay its time in each one.

## 4. Choose the column to predict with `target`

Until 1.4.3 the column to predict had to be the last one. All twelve encoders now accept `target`, a keyword-only parameter:

| Value | Meaning |
| :--- | :--- |
| `-1` (default) | The last column, as before |
| An integer | A position, with Python indexing. It is a position even if the column names are integers |
| A string | The exact name of the column |

```python
by_name = TINTO(problem="classification", target="cultivar")
by_position = TINTO(problem="classification", target=0)
```

The notebook puts the target in the first column and checks that both encoders, and the default one on the usual order, give the same synthetic images.

```text
Features: 13 - the target is not one of them
```

{% assign t27_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-27-target-column.jpeg" | first %}
{% if t27_fig2 %}
![Data whose target is the first column, selected with the target parameter](/images/Blog/2027-01-14-27-target-column.jpeg)

*(Figure 2. Conceptual illustration. The target is separated before the encoder sees the features.)*
{% endif %}

Three rules:

1. `target` is not used with `problem="unsupervised"`.
2. New data may have the target under another position, if `target` still selects it. The feature columns must keep their names and order.
3. If you change `target` after `fit`, `transform` raises `RuntimeError`. Fit again.

`target` is saved with the model. Encoders saved by earlier versions load with `-1`. Load pickle files only from sources that you trust.

## 5. Errors that are now explicit

| Situation | Result |
| :--- | :--- |
| `target="grape"`, which is not a column | `ValueError` |
| `target=20` with 14 columns | `ValueError` |
| Two columns with the name of the target | `ValueError` |
| `target` changed after `fit` | `RuntimeError` in `transform` |

The messages name the problem and, where there is one, the column involved:

```text
ValueError: target='grape' is not a column of the data.
ValueError: target=20 is out of range: the data has 14 columns.
ValueError: The name of the target column, 'cultivar', is repeated in the data; give the target column a unique name.
RuntimeError: TINTO was fitted with target='cultivar' (column 'cultivar'), but target is now 'alcohol'. Fit again before transforming.
```

The repeated name deserves a note. Until 1.4.3, when the name of the last column was repeated, the feature with the same name was also removed, and in a regression this could finish without any error. If your data have repeated names, review earlier results obtained with them.

## 6. A warning when the image size is too small

`TINTO`, `DeepInsight` and `Fotomics` move features that share a pixel when there are enough pixels. When there are more features than pixels they cannot, and until 1.4.3 this happened in silence. Now `fit` emits a `UserWarning` when `relocate` is omitted and the size is the only reason:

```python
TINTO(problem="unsupervised", image_size=(3, 3)).fit(X_train, report=False)
# UserWarning: TINTO: 13 features do not fit in 9 pixels (image_size=(3, 3)), ...
```

Use a larger `image_size`, or `relocate=None` if you want that layout on purpose. The images do not change.

{% assign t27_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-27-small-canvas.png" | first %}
{% if t27_fig3 %}
![Number of features in each pixel of a 3 by 3 and a 4 by 4 image](/images/Blog/2027-01-14-27-small-canvas.png)

*(Figure 3. Output of the companion notebook. With 3 × 3 pixels some features must share one; with 4 × 4 and relocation each feature has its own.)*
{% endif %}

**Reading the figure.** With 3 × 3 pixels the collisions are far from evenly spread: one pixel receives 7 of the 13 features, another receives 2 and three pixels stay empty. Only six pixels hold features, and without blur each pixel shows a single value, so at most six of the 13 values can be read in each image. With 4 × 4 pixels no pixel receives more than one feature. The pigeonhole bound (13 features in 9 pixels) guarantees some collision; how severe it is depends on the layout.

## 7. Two corrections in the documentation

- In `TINTO`, `cmap=None` uses the default color map of Matplotlib, which is in color. It does not write single-channel images. Use `png_channels=1` for that.
- The comparisons that motivate the default relocation used PCA for TINTO and DeepInsight, not for Fotomics.

## 8. Upgrade checklist

1. Record the version of your current environment and keep it until you finish.
2. Upgrade and restart the kernel.
3. Add `report=False`, or set `TINTOLIB_REPORT=0`, in loops and batch jobs that parse the output.
4. Check that the name of the target column is not repeated in your data.
5. Read the new warnings: a small image size may be hiding features.
6. Run the morphology report on the configuration that you use most.
7. If you use `REFINED`, pass `mds_init="random"` to keep the layouts of 1.4.3, or generate the images again and record the new setting.

## 9. Conclusions

TINTOlib 1.5.0 keeps the images of 1.4.3 in eleven encoders, changes the default layouts of `REFINED` and adds ways to look inside the images. The practical changes in a working project are few: the new start of `REFINED`, a summary that you can switch off, a more flexible choice of the target and two new errors for ambiguous data. The main novelty is the morphology module, which the next articles explain.

## 10. Exercises

1. A script reads the standard output of a training job. Which change of 1.5.0 can affect it, and how do you avoid it?
2. Your data have integer column names `0` to `13` and the target is the column named `0`, in the last position. What does `target=0` select? How do you select the last column?
3. Why can the report of the TRAIN features be computed without the labels?

## References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.5.0 sources:** [changelog](https://github.com/oeg-upm/TINTOlib/blob/v1.5.0/CHANGELOG.md), [morphology module](https://github.com/oeg-upm/TINTOlib/tree/v1.5.0/TINTOlib/morphology) and [example notebooks](https://github.com/oeg-upm/TINTOlib/tree/v1.5.0/examples/v1.5.0).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### TINTOlib research line

- **Scientific Articles** (TINTOlib research line):  
    - Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **A comprehensive benchmark of spatial encoding methods for tabular data with deep neural networks**. *Information Fusion, 130*, 104088. DOI: [10.1016/j.inffus.2025.104088](https://doi.org/10.1016/j.inffus.2025.104088).
    - Liu, J., González-Fernández, D., Castillo-Cara, M., & García-Castro, R. (2025). **TINTOlib: A Python library for transforming tabular data into synthetic images for deep neural networks**. *SoftwareX, 32*, 102444. DOI: [10.1016/j.softx.2025.102444](https://doi.org/10.1016/j.softx.2025.102444).
    - Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). **TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks**. *SoftwareX, 22*, 101391. DOI: [10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
    - Castillo-Cara, M., Martínez-Gómez, J., Ballesteros-Jerez, J., García-Varea, I., García-Castro, R., & Orozco-Barbosa, L. (2025). **MIMO-Based Indoor Localisation With Hybrid Neural Networks: Leveraging Synthetic Images From Tidy Data for Enhanced Deep Learning**. *IEEE Journal of Selected Topics in Signal Processing, 19*(3), 559–571. DOI: [10.1109/JSTSP.2025.3555067](https://doi.org/10.1109/JSTSP.2025.3555067).
    - Escalera-González, F., Castillo-Cara, M., Rincón-Zamorano, M., & Orozco-Barbosa, L. (2026). **PermGrad: Interpretable Hybrid Neural Networks with synthetic images for tabular data**. *Knowledge-Based Systems, 350*, 116507. DOI: [10.1016/j.knosys.2026.116507](https://doi.org/10.1016/j.knosys.2026.116507).
    - Mondragon-Ruiz, G., Liu, J., Castillo-Cara, M., & García-Castro, R. (2026). **Interpretable CNN–KAN hybrid architectures for tabular data with synthetic image encoding**. *Information Processing & Management, 63*(8), 104954. DOI: [10.1016/j.ipm.2026.104954](https://doi.org/10.1016/j.ipm.2026.104954).
    - Martínez-Moreno, S., Liu, J., Castillo-Cara, M., Suni-Lopez, F., & García-Castro, R. (2026). **CLUSTERS: Instance-Centric Synthetic Images for Tabular Learning and Functional Analysis of Hybrid Fusion**. *HAL Open Science* (preprint). [HAL: hal-05755301](https://hal.science/hal-05755301/).

---

## Where to go next

Continue with [Synthetic Images in Memory and Single-Channel PNG](/blog/2027/01/28-tintolib-arrays-single-channel-png/), or visit the [Morphology page](/tintolib-morphology/) to see what the new report finds.

{% include blog-footer.html %}
