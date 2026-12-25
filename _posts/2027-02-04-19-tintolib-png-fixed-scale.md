---
layout: single
published: true
mathjax: true
title: "Comparable PNG Images in TINTOlib: Fixed Scales with png_clip and clip_bars"
date: 2027-02-04
last_modified_at: 2027-02-04
permalink: /blog/2027/02/19-tintolib-png-fixed-scale/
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
  - "Reproducibility"
tags:
  - "png_clip"
  - "clip_bars"
  - "Fixed scale"
  - "Clipping"
  - "PNG comparability"
  - "Bar encoders"
description: "Learn when two synthetic PNG images are comparable in TINTOlib, how png_clip and clip_bars fix the scale and what information clipping removes."
excerpt: "The same gray can mean two different values. Learn to fix the scale of PNG images and to count what clipping removes."
image: /images/Blog/2027-02-04-19-tintolib-png-fixed-scale.jpeg
header:
  teaser: /images/Blog/2027-02-04-19-tintolib-png-fixed-scale.jpeg
post_number: 19
short_title: "Comparable PNG images with fixed scales"
series: files
topics:
  - "PNG, NPY and scales"
  - "Data leakage and reproducibility"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · PNG Scale · Reproducibility</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Comparable PNG Images</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Understand when two PNG files can be compared, fix the gray scale and know what clipping removes.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">png_clip</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">clip_bars</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">IGTD</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">NPY</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-02-04-19-tintolib-png-fixed-scale.jpeg" alt="Conceptual illustration of two samples with different values drawn with a per-image scale and with a fixed scale" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need basic Python and to know how a synthetic image is built from a table.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-02-04-19-tintolib-png-fixed-scale.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2 and 4 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 14](/blog/2026/12/14-tintolib-pixel-values-precision/) looked at pixel values and precision, and [Tutorial 18](/blog/2027/01/18-tintolib-train-only-fitting/) at what each encoder learns on TRAIN. Here we ask when two PNG files can be compared.

## Video overview

{% assign t19_video = site.static_files | where: "path", "/video/Blog/2027-02-04-19-tintolib-png-fixed-scale.mp4" | first %}
{% if t19_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-02-04-19-tintolib-png-fixed-scale.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-02-04-19-tintolib-png-fixed-scale.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-02-04-19-tintolib-png-fixed-scale.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to say when the gray levels of two PNG files mean the same, fix the scale with `png_clip`, predict the default of each encoder, count the values that clipping removes and use `clip_bars` in the bar encoders.

## 1. A PNG stores colors, not values

An encoder first builds a matrix of numbers. An NPY file stores those numbers. A PNG file stores colors with eight bits per channel, so something must decide which number becomes white and which becomes black.

TINTO, REFINED, DeepInsight and Fotomics use, by default, the minimum and the maximum of **each image**. This gives good contrast, but the rule changes from one image to the next.

## 2. The same gray, two different values

Take a TINTO image with some empty pixels, which hold 0. In sample A every feature is at 40% of its TRAIN range. In sample B every feature is at 80%. With the default rule, the largest value of each image is drawn in black, so both samples give **exactly the same pixels**.

{% assign t19_fig1 = site.static_files | where: "path", "/images/Blog/2027-02-04-19-same-gray.jpeg" | first %}
{% if t19_fig1 %}
![Two samples with different values give the same image with a per-image scale](/images/Blog/2027-02-04-19-same-gray.jpeg)

*(Figure 1. Conceptual illustration. With a scale per image, 0.4 and 0.8 are both black. With a fixed scale, they are two different grays.)*
{% endif %}

A precise point: this is not a batch effect. The image of one row is the same when the row is exported alone or with others, because the rule only looks at that image. The notebook checks it. What fails is the comparison **between** images.

## 3. Fixing the scale with `png_clip`

`png_clip` sets the two limits that every image will use:

```python
from TINTOlib.tinto import TINTO

encoder = TINTO(problem="regression", png_clip="auto")     # nominal limits of the transformer
encoder = TINTO(problem="regression", png_clip=(0.0, 1.0))  # explicit limits
```

With `"auto"`, the limits are the nominal range of the method. They do not come from your data:

| Case | Limits of `"auto"` |
| :--- | :--- |
| Transformer is `MinMaxScaler` | Its `feature_range`, `(0, 1)` by default |
| Transformer is `LogScaler` | `(0, 1)` |
| IGTD | `(0, 255)` |
| Any other transformer | `ValueError`: give `(lo, hi)` yourself |

A value below `lo` is drawn as `lo`, and a value above `hi` as `hi`. That is the clipping.

{% assign t19_fig2 = site.static_files | where: "path", "/images/Blog/2027-02-04-19-shared-scale.png" | first %}
{% if t19_fig2 %}
![NPY arrays and PNG files of two samples with and without a fixed scale](/images/Blog/2027-02-04-19-shared-scale.png)

*(Figure 2. Output of the companion notebook. Sample A (top) and sample B (bottom). The NPY arrays differ, the default PNG files are identical and the fixed-scale PNG files differ.)*
{% endif %}

## 4. Defaults by encoder

| Encoder | Default of `png_clip` | PNG scale with the default |
| :--- | :--- | :--- |
| TINTO, REFINED, DeepInsight, Fotomics | `None` | Minimum and maximum of each image |
| IGTD, `format="png"` or `"both"` | `"auto"` | Fixed, 0 to 255 |
| IGTD, `format="npy"` | `None` | There is no PNG |

For IGTD, `png_clip=None` asks for the per-image drawing. It does not change the values of the NPY files, and it does not bring back the intensity scaling per batch of old versions.

Two rules apply to all of them:

- `png_clip` never changes the NPY file.
- With `format="npy"`, an active `png_clip` is rejected, because no PNG is written.

Other encoders, such as BIE, BarGraph or FeatureWrap, have no `png_clip`: their pixel levels do not depend on a per-image minimum and maximum. The red and blue channels of Combination are normalized with each sample by design, so they are not comparable in absolute value.

## 5. Choosing explicit limits

With a transformer without a nominal range, such as `StandardScaler`, you must choose the limits:

```python
from sklearn.preprocessing import StandardScaler

encoder = TINTO(problem="regression", transformer=StandardScaler(), png_clip=(-3.0, 3.0))
```

Two points deserve attention:

- **Empty pixels hold 0.** With limits `(-3, 3)`, 0 is in the middle, so the background is gray and not white.
- **Limits are part of the design.** Decide them before the experiment, from the meaning of the data or from TRAIN only. Never choose them after looking at TEST.

## 6. What clipping removes

{% assign t19_fig3 = site.static_files | where: "path", "/images/Blog/2027-02-04-19-clipping-loss.jpeg" | first %}
{% if t19_fig3 %}
![Values beyond the limits become the same color in the PNG and remain different in the NPY](/images/Blog/2027-02-04-19-clipping-loss.jpeg)

*(Figure 3. Conceptual illustration. Three different values above the upper limit are drawn in the same black. The NPY file keeps them.)*
{% endif %}

The notebook counts how many values leave the range. In its VALIDATION split none of the 96 does, which is a property of that split and not a guarantee. It then builds an artificial frame by adding half of the TRAIN range to every feature. Now 42 of the 96 values exceed 1, and the fixed scale draws all of them in black: their differences are no longer visible in the PNG.

With the default rule those differences remain visible, but the image no longer tells that the whole row is high. The documentation of the parameter puts it this way:

> `None` and `"auto"` gave similar accuracy in our tests. Use `"auto"` when absolute intensity matters or isolated outliers are expected. Consider `None` when all features may drift together.

Count the clipped values in your own data. With the NPY files it is one line:

```python
outside = ((raster < lo) | (raster > hi)).sum()
```

## 7. Bar encoders: `clip_bars`

BarGraph and Combination draw one bar per feature. Its height is the scaled value times the maximum height, so a value outside [0, 1] has no correct height. The default behavior, kept from earlier versions, can be surprising:

- A value far **below** the TRAIN minimum can light almost the whole column, because of how a negative end index works in NumPy.
- A value **above** the maximum can grow into the bottom padding.

`clip_bars=True` limits the fraction to [0, 1] before drawing:

```python
from TINTOlib.combination import Combination

encoder = Combination(problem="regression", clip_bars=True)
```

In Combination it affects the green channel only, which holds the bars. The red and blue channels do not change. The default is `False`, so that earlier images can be reproduced.

{% assign t19_fig4 = site.static_files | where: "path", "/images/Blog/2027-02-04-19-bar-clipping.png" | first %}
{% if t19_fig4 %}
![Green channel of Combination with and without clip_bars for values outside the TRAIN range](/images/Blog/2027-02-04-19-bar-clipping.png)

*(Figure 4. Output of the companion notebook. An artificial row with fractions of the TRAIN range below 0 and above 1. Without clipping, the first column has four pixels, the height of a value at the top of the TRAIN range, although its value is the lowest of all.)*
{% endif %}

## 8. Which files should the model read?

| Need | Option |
| :--- | :--- |
| Exact values | NPY files |
| Images to look at or to publish | PNG files with `png_clip`, and state the limits |
| A model that reads PNG files | A fixed scale, unless relative patterns are what you want |

Whatever you choose, use the same configuration for TRAIN, VALIDATION, TEST and production, and write it in the methods section of your work.

## 9. Common mistakes

1. Comparing the grays of two PNG files drawn with a per-image scale.
2. Expecting `png_clip` to change the NPY values.
3. Choosing limits after looking at TEST.
4. Using explicit limits with standardized data and expecting a white background.
5. Mixing images made with and without `png_clip` in one dataset.

## 10. Conclusions

A PNG file needs a rule to turn numbers into colors. With one rule per image, contrast is high but grays are not comparable. With fixed limits, they are comparable, and the values beyond the limits are lost in the PNG. The NPY file keeps the numbers in both cases. None of these options is a promise of better accuracy: it is a decision about what the image must keep.

## 11. Exercises

1. A feature row has scaled values 0.1 and 0.5 and the image has empty pixels. Which grays does the default TINTO rule give? And with `png_clip=(0.0, 1.0)`?
2. Why is `png_clip="auto"` rejected with `StandardScaler`?
3. With `png_clip=(-2.0, 2.0)`, what is the gray of an empty pixel?
4. Six features give a maximum bar height of 4. What does `clip_bars=True` draw for the fractions −0.5, 0.6 and 1.8?
5. Write a function that reports, for a folder of NPY files, the share of values outside your limits.

## 12. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [mapping encoders](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/mappingMethod.py), [TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/tinto.py), [IGTD](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/igtd.py), [Combination](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/combination.py) and [image export guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/image_io.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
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

The next article moves between PNG files and NumPy arrays, and shows which conversions are exact.

{% include blog-footer.html %}
