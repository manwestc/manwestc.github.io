---
layout: single
published: true
mathjax: true
title: "Where Did Each Feature Go? Coordinates and Fitted State in TINTOlib"
date: 2027-03-04
last_modified_at: 2027-03-04
permalink: /blog/2027/03/23-tintolib-coordinates-fitted-state/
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
  - "Explainable AI"
tags:
  - "Feature coordinates"
  - "Pixel collisions"
  - "Fitted state"
  - "Persistence"
  - "IGTD"
  - "DeepInsight"
description: "Audit a fitted TINTOlib encoder: feature coordinates, pixel queries, collisions, intensity bounds, fitted state and persistence."
excerpt: "Learn to ask a fitted encoder where each feature is, which features share a pixel and what it keeps when it is saved."
image: /images/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.jpeg
header:
  teaser: /images/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.jpeg
post_number: 23
short_title: "Where did each feature go?"
series: models
topics:
  - "Explainability"
  - "Image size and layout"
  - "Data leakage and reproducibility"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Layout Audit · Reproducibility</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Coordinates and Fitted State</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Read where every feature was placed, detect shared pixels and check that a saved encoder keeps what it learned.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">coordinates_</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">get_pixel_features</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">fitted_state_</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">zoom</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.jpeg" alt="Conceptual illustration of table columns linked to their pixels in an image" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate to advanced. You need to know how a tabular row becomes an image and basic NumPy and pandas.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-03-04-23-tintolib-coordinates-fitted-state.ipynb).

> **Evidence status.** The cover and Figures 1 and 4 are conceptual illustrations. Figures 2 and 3 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 17](/blog/2027/01/17-tintolib-feature-relocation/) explained why features are relocated and [Tutorial 22](/blog/2027/02/22-tintolib-loading-images/) loaded the images for training. Here we ask the fitted encoder where each feature ended up.

## Video overview

{% assign t23_video = site.static_files | where: "path", "/video/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.mp4" | first %}
{% if t23_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-03-04-23-tintolib-coordinates-fitted-state.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to read the coordinates and layout statistics of a fitted encoder, query logical and exported pixels, detect shared pixels, inspect the fitted state and check that it survives saving and loading.

## 1. Why audit a layout

A synthetic image is only interpretable if you know which pixel holds which feature. Before reading a heatmap, comparing two runs or debugging a network, answer four questions:

1. Where is each feature?
2. Do two features share a pixel?
3. What did the encoder learn from TRAIN?
4. Is that still true after saving and loading it?

## 2. Which encoders have coordinates

`coordinates_` belongs to the methods that place each feature on one anchor pixel: **TINTO, IGTD, REFINED, DeepInsight and Fotomics**. The other encoders draw bars, blocks, text or distance matrices, so a single pixel per feature does not describe them; they expose their own `fitted_state_`.

## 3. The coordinate table

```python
encoder = TINTO(problem="unsupervised", image_size=(4, 4), zoom=2, format="npy")
encoder.fit(train)

encoder.coordinates_          # one row per feature, a copy
encoder.layout_statistics_    # occupancy and collisions
encoder.spatial_metadata_     # shapes, zoom, collision rule, blur
```

| Column of `coordinates_` | Meaning |
| :--- | :--- |
| `feature`, `feature_index` | Name and position among the TRAIN columns |
| `row`, `column` | Anchor in the **logical** grid |
| `row_start`, `row_end`, `col_start`, `col_end` | Block in the **exported** image |
| `collision_group_size` | Number of features on that pixel |
| `anchor_semantics` | How to read the value of the pixel |

Before `fit` there is no layout and the property raises `RuntimeError`.

## 4. Logical and exported pixels

With `zoom = z`, the logical pixel $(r, c)$ occupies rows $[rz, (r+1)z)$ and columns $[cz, (c+1)z)$ of the file. Mixing both spaces is the most common error when a heatmap computed on the exported image is read with logical indexes.

{% assign t23_fig1 = site.static_files | where: "path", "/images/Blog/2027-03-04-23-two-spaces.jpeg" | first %}
{% if t23_fig1 %}
![One logical pixel corresponds to a block of exported pixels when zoom is larger than one](/images/Blog/2027-03-04-23-two-spaces.jpeg)

*(Figure 1. Conceptual illustration. With zoom 2, one logical pixel is a block of four exported pixels. Both describe the same feature.)*
{% endif %}

```python
encoder.get_feature_coordinates("signal")                  # one-row DataFrame
encoder.get_pixel_features(1, 2)                           # logical
encoder.get_pixel_features(3, 5, space="exported")         # exported
```

A pixel without anchors returns an empty table. The indexes must be integers inside the grid.

## 5. The layout depends on the method

The notebook fits TINTO, IGTD and DeepInsight on the same TRAIN table. The layouts differ because the methods optimize different things. **A position has a meaning only inside one fitted encoder.** It should not be compared across methods, or across folds, without checking the coordinates of each one.

{% assign t23_fig2 = site.static_files | where: "path", "/images/Blog/2027-03-04-23-layouts.png" | first %}
{% if t23_fig2 %}
![Feature positions learned by TINTO, IGTD and DeepInsight from the same training table](/images/Blog/2027-03-04-23-layouts.png)

*(Figure 2. Output of the companion notebook. The same TRAIN table, three encoders and their logical grids.)*
{% endif %}

## 6. Collisions

`layout_statistics_` reports them:

```python
stats = encoder.layout_statistics_
stats["n_collisions"], stats["n_collision_groups"], stats["max_multiplicity"]
```

`n_collisions` is the number of features minus the number of occupied pixels. What the shared pixel holds depends on the method; in the original TINTO (`relocate=None`, no blur) the last column written sets the value, and the metadata says `last_write_wins`. The notebook forces a collision with two identical columns, `signal` and `signal_copy`. In this table `proxy`, which is strongly correlated with `signal`, falls on the same pixel too: three features, one value. Under `last_write_wins` that value is the one of `signal_copy`, so **the value of `proxy` is not in the image at all**. The default relocation gives each of them its own pixel.

{% assign t23_fig3 = site.static_files | where: "path", "/images/Blog/2027-03-04-23-collision.png" | first %}
{% if t23_fig3 %}
![Three features share one pixel with relocate None and have separate pixels by default](/images/Blog/2027-03-04-23-collision.png)

*(Figure 3. Output of the companion notebook. Left, the original method puts `signal`, its copy and `proxy` on one pixel. Right, the default relocation gives each one its own pixel.)*
{% endif %}

A shared pixel means that the image cannot tell those features apart. This is a property of the representation, not a failure of the network trained on it.

## 7. From a raster to a table

`get_image_mapping` relates an image that **you** supply to the anchors:

```python
answer = encoder.get_image_mapping(
    raster, representation="native_scalar", space="exported", max_rows=200,
    sample=row, effective_sample=scaled_row,
)
answer["pixels"]     # value, anchors and correspondence of each pixel
answer["features"]   # observed and scaled value of each feature
```

It renders nothing and cannot verify that the image belongs to that row, and the metadata says so: `image_sample_correspondence` is `"unverified"`. `max_rows` is an explicit budget for the size of the answer.

## 8. The fitted state

`fitted_state_` is a copy of what the encoder keeps: method, transformer type, feature names, coordinates, grid and statistics. Some keys are specific:

- **TINTO** adds `relocate_fit_mode`: the relocation really applied, which matters because the omitted argument is resolved at `fit`.
- **IGTD** adds the selected permutation and the value of its objective, and it is the one with `intensity_bounds_`: the limits learned on TRAIN for its gray conversion.

## 9. Save, load and compare

```python
encoder.saveHyperparameters("model/tinto.pkl")

loaded = TINTO(problem="unsupervised")
loaded.loadHyperparameters("model/tinto.pkl")
```

Then compare: coordinates, metadata and images of the same rows. In 1.4.3, `transform` also rejects columns with other names or order than those of `fit`.

{% assign t23_fig4 = site.static_files | where: "path", "/images/Blog/2027-03-04-23-save-load.jpeg" | first %}
{% if t23_fig4 %}
![An encoder is saved and loaded and the two layouts are compared](/images/Blog/2027-03-04-23-save-load.jpeg)

*(Figure 4. Conceptual illustration. The check is a comparison: the loaded encoder must give the same coordinates and the same images.)*
{% endif %}

The file is a Python pickle: **load it only if you trust its origin.**

## 10. Common mistakes

1. Reading exported pixel indexes as logical ones when `zoom > 1`.
2. Assuming that the same feature has the same position in every fold.
3. Ignoring `n_collisions` before interpreting a heatmap.
4. Taking a position as evidence that a feature is important. The layout describes similarity between columns, not their effect on the target.
5. Keeping the weights of a model and not the fitted encoder.

## 11. Conclusions

The layout is a learned state that can be queried, checked and stored. Auditing it takes a few lines and should precede any spatial interpretation. It says where a feature is; it says nothing about why a model uses it.

## 12. Exercises

1. With `zoom=3`, which exported block corresponds to the logical pixel (2, 1)?
2. A layout has 10 features and 8 occupied pixels. What is `n_collisions`? Can you know the size of the largest group?
3. Fit the same encoder on two halves of TRAIN and compare the coordinates. What does a difference mean?
4. Why is `intensity_bounds_` `None` for TINTO?

## 13. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [mapping encoders](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/mappingMethod.py), [coordinates](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/coordinates.py), [TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/tinto.py) and [IGTD](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/igtd.py).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Zhu, Y., Brettin, T., Xia, F., Partin, A., Shukla, M., Yoo, H., Evrard, Y. A., Doroshow, J. H., & Stevens, R. L. (2021). Converting tabular data into images for deep learning with convolutional neural networks. *Scientific Reports, 11*, 11325. [DOI: 10.1038/s41598-021-90923-y](https://doi.org/10.1038/s41598-021-90923-y).
- Sharma, A., Vans, E., Shigemizu, D., Boroevich, K. A., & Tsunoda, T. (2019). DeepInsight: A methodology to transform a non-image data to an image for convolution neural network architecture. *Scientific Reports, 9*, 11399. [DOI: 10.1038/s41598-019-47765-6](https://doi.org/10.1038/s41598-019-47765-6).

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

The next article uses these coordinates to bring an attribution map computed on the image back to the features.

{% include blog-footer.html %}
