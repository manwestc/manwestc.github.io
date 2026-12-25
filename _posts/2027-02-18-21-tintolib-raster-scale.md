---
layout: single
published: true
mathjax: true
title: "Scaling Rasters with RasterScale: Fit on TRAIN and Keep the Scale with the Model"
date: 2027-02-18
last_modified_at: 2027-02-18
permalink: /blog/2027/02/21-tintolib-raster-scale/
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
  - "RasterScale"
  - "Normalization"
  - "Data leakage"
  - "Cross-validation"
  - "Quantization"
description: "Scale synthetic rasters with RasterScale in TINTOlib: fit on TRAIN only, compare representations, avoid leakage and save the scale with the model."
excerpt: "Learn to scale numerical rasters with limits taken from TRAIN only and to keep those limits with your model."
image: /images/Blog/2027-02-18-21-tintolib-raster-scale.jpeg
header:
  teaser: /images/Blog/2027-02-18-21-tintolib-raster-scale.jpeg
post_number: 21
short_title: "Scaling rasters with RasterScale"
series: files
topics:
  - "PNG, NPY and scales"
  - "Data leakage and reproducibility"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · RasterScale · Data Leakage</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Scaling Rasters with RasterScale</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Learn one intensity scale from the TRAIN rasters, choose a representation and store the scale with the experiment.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">RasterScale</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">fit_files</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">quantized</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">to_dict</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-02-18-21-tintolib-raster-scale.jpeg" alt="Conceptual illustration of a scale learned on TRAIN and applied to other data" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need to know the difference between TRAIN and VALIDATION and basic NumPy.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-02-18-21-tintolib-raster-scale.ipynb).

> **Evidence status.** The cover and Figures 1 and 4 are conceptual illustrations. Figures 2 and 3 are outputs of the companion notebook, which uses seed 42 and a small synthetic table with a split chosen to show the effect. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 18](/blog/2027/01/18-tintolib-train-only-fitting/) fitted the encoder on TRAIN, and [Tutorial 20](/blog/2027/02/20-tintolib-png-npy-conversion/) converted rasters with limits given by hand. Here the limits are learned, and only from TRAIN.

## Video overview

{% assign t21_video = site.static_files | where: "path", "/video/Blog/2027-02-18-21-tintolib-raster-scale.mp4" | first %}
{% if t21_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-02-18-21-tintolib-raster-scale.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-02-18-21-tintolib-raster-scale.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-02-18-21-tintolib-raster-scale.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to fit a `RasterScale` on TRAIN rasters, choose among its representations, read its diagnostics, show why fitting it on all the data is leakage and store the scale with the model.

## 1. Two different scalings

A tabular pipeline can scale twice, at different moments:

| | Transformer of the encoder | `RasterScale` |
| :--- | :--- | :--- |
| Acts on | Columns of the table | Values of the images |
| When | Before the image is built | After the image exists |
| Learns | One rule per feature | One pair of limits for all pixels |
| Changes the layout | It can, because the layout sees scaled data | No |

`RasterScale` is **optional**. With the default transformer of TINTO or DeepInsight (`MinMaxScaler`) or of Fotomics (`LogScaler`), TRAIN rasters are already between 0 and 1. It is useful when the raster has no natural range, or when you need pixels of 8 bits with a documented rule.

{% assign t21_fig1 = site.static_files | where: "path", "/images/Blog/2027-02-18-21-two-scalings.jpeg" | first %}
{% if t21_fig1 %}
![The transformer acts on the table before the image and RasterScale acts on the image](/images/Blog/2027-02-18-21-two-scalings.jpeg)

*(Figure 1. Conceptual pipeline. The column scaler, which is the encoder's `transformer`, scales the table. RasterScale scales the pixels of the finished raster. Both learn on TRAIN.)*
{% endif %}

## 2. Fitting on TRAIN

```python
from TINTOlib.utils.image_io import RasterScale

scale = RasterScale().fit(train_rasters, layout="NHW")   # array (N, H, W)
print(scale.bounds)                                       # (a, b)
```

If the rasters do not fit in memory, `fit_files` reads NPY files one by one:

```python
scale = RasterScale().fit_files(train_npy_paths)
```

The limits are the minimum and the maximum of all the pixels, **including the empty ones**. If you already know the limits, declare them with `RasterScale.from_bounds((0.0, 1.0))`.

## 3. Applying the scale

`transform` never fits again. With limits $(a, b)$ it computes $u = (x-a)/(b-a)$:

| `representation` | Result | Type |
| :--- | :--- | :--- |
| `"raw"` | $x$, unchanged | Input type |
| `"normalized"` | $u$, which can be below 0 or above 1 | `float32` |
| `"clipped"` | $u$ limited to [0, 1] | `float32` |
| `"quantized"` | $\mathrm{round}(255\,u)$ after clipping | `uint8` |

```python
values, report = scale.transform(
    validation_rasters, layout="NHW", representation="clipped", return_diagnostics=True,
)
print(report["above_one"], report["clipped_fraction"])
```

For a single image use `layout="HW"`, which is the default.

{% assign t21_fig2 = site.static_files | where: "path", "/images/Blog/2027-02-18-21-representations.png" | first %}
{% if t21_fig2 %}
![One validation raster as raw, normalized, clipped and quantized values](/images/Blog/2027-02-18-21-representations.png)

*(Figure 2. Output of the companion notebook. The same validation raster in the four representations, with one color scale. Here the TRAIN limits are (0, 1), so normalized equals raw. Clipping brings the values outside them to the limit, and quantization also maps the result to integers from 0 to 255.)*
{% endif %}

## 4. Why fitting on all the data is leakage

The notebook uses a split in which VALIDATION holds the 16 rows with the largest `signal`. It imitates data that arrive later with higher values. Then it fits two scales: one on the TRAIN rasters and another on all the rasters.

The second one takes both limits from VALIDATION rows: its upper limit is larger and its lower limit is below 0. As a consequence, **the TRAIN images change**, empty pixels included: the model is trained with information about the range of the data on which it will be evaluated. Nothing fails and no warning appears.

{% assign t21_fig3 = site.static_files | where: "path", "/images/Blog/2027-02-18-21-leaked-scale.png" | first %}
{% if t21_fig3 %}
![A TRAIN raster scaled with limits from TRAIN and with limits from all the data](/images/Blog/2027-02-18-21-leaked-scale.png)

*(Figure 3. Output of the companion notebook. The same TRAIN raster. On the right, the limits come from all the rows, and every pixel changes, including the empty ones, because the lower limit also moves.)*
{% endif %}

This split is designed to make the effect visible. With a random split the difference can be small or even zero, but the procedure is wrong in both cases.

## 5. Values beyond the TRAIN limits are information

With a correct scale, VALIDATION can fall below 0 or exceed 1. Do not fit again. Read the diagnostics and decide:

- `"normalized"` keeps the excess.
- `"clipped"` and `"quantized"` remove it.

{% assign t21_fig4 = site.static_files | where: "path", "/images/Blog/2027-02-18-21-beyond-limits.jpeg" | first %}
{% if t21_fig4 %}
![A later value above the TRAIN limit is kept by one representation and clipped by another](/images/Blog/2027-02-18-21-beyond-limits.jpeg)

*(Figure 4. Conceptual illustration. The limits stay where TRAIN put them. The new value is kept or clipped according to the representation.)*
{% endif %}

## 6. Going back

```python
original = scale.inverse_transform(values, layout="NHW", representation="normalized")
```

The inverse of `"normalized"` recovers the raster, up to rounding. The inverse of `"quantized"` has an error of at most $(b-a)/510$ for values that were inside the limits. Clipped values do not come back.

## 7. The scale is part of the model

Without its limits, a new image cannot be prepared in the same way. Save them next to the fitted encoder and the weights:

```python
import json
from pathlib import Path

Path("model/raster_scale.json").write_text(json.dumps(scale.to_dict()))
scale = RasterScale.from_dict(json.loads(Path("model/raster_scale.json").read_text()))
```

The state is a small dictionary with a version, a kind and the two limits.

To write scaled files, `save_raster` accepts the scale and can record it next to the image:

```python
from TINTOlib.utils.image_io import save_raster

save_raster(raster, "scaled.png", representation="quantized", scale=scale, metadata=True)
```

## 8. `RasterScale` or `png_clip`?

| | `png_clip` | `RasterScale` |
| :--- | :--- | :--- |
| Where | Argument of five encoders | Separate object |
| Affects | Only the PNG of the encoder | Any array you pass |
| Limits | Nominal or typed by you | Typed by you or learned on TRAIN |
| NPY of the encoder | Unchanged | Unchanged |

## 9. In cross-validation

Each fold has its own TRAIN, so it needs its own encoder **and** its own `RasterScale`, fitted in that order.

## 10. Common mistakes

1. Fitting the scale on all the rasters.
2. Fitting it again on VALIDATION or TEST.
3. Saving the model without the limits.
4. Using `"clipped"` without looking at how many values were clipped.
5. Forgetting that empty pixels take part in the minimum.

## 11. Conclusions

`RasterScale` is a small and explicit state: two numbers learned from TRAIN. Its value is that the rule is written down, can be checked and travels with the model. Whether a representation helps a network is an empirical question that this tutorial does not address.

## 12. Exercises

1. TRAIN limits are (0, 2). Give the four representations of the value 2.5.
2. Why does a scale fitted on all the data change TRAIN images and not only VALIDATION images?
3. With standardized data, what is the value of an empty pixel after `"normalized"`?
4. Add the two lines that save and restore the scale in your own training script.

## 13. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [RasterScale](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/image_io.py) and [image export guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/image_io.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).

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

The next article loads the files of an encoder into batches for a network, and keeps each image with its label.

{% include blog-footer.html %}
