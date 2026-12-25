---
layout: single
published: true
mathjax: true
title: "When Two Features Share a Pixel: Feature Relocation in TINTOlib"
date: 2027-01-21
last_modified_at: 2027-01-21
permalink: /blog/2027/01/17-tintolib-feature-relocation/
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
  - "Spatial Encoding"
tags:
  - "Pixel collisions"
  - "Feature relocation"
  - "Assignment problem"
  - "TINTO"
  - "DeepInsight"
  - "Fotomics"
description: "Understand pixel collisions in TINTO, DeepInsight and Fotomics, and use relocate and relocate_metric in TINTOlib to give each feature its own pixel."
excerpt: "Learn to detect features that share a pixel, measure the information they hide and relocate them with an assignment solver."
image: /images/Blog/2027-01-21-17-tintolib-feature-relocation.jpeg
header:
  teaser: /images/Blog/2027-01-21-17-tintolib-feature-relocation.jpeg
post_number: 17
short_title: "When two features share a pixel"
series: canvas
topics:
  - "Image size and layout"
  - "Spatial encoding"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Feature Relocation · Spatial Layout</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">When Two Features Share a Pixel</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Detect pixel collisions, measure what they hide and give every feature its own pixel.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">TINTO</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">DeepInsight</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Fotomics</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">relocate</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-21-17-tintolib-feature-relocation.jpeg" alt="Conceptual illustration of two features sharing a pixel and then occupying separate pixels" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate / Advanced. Basic knowledge of PCA helps.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-21-17-tintolib-feature-relocation.ipynb).

> **Evidence status.** The cover and Figures 1–2 are conceptual illustrations. Figures 3–4 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 15](/blog/2027/01/15-tintolib-1-4-3-migration/) introduced relocation as one of the new defaults of version 1.4.3, and [Tutorial 16](/blog/2027/01/16-tintolib-image-size/) explained how to choose the canvas. Here we study what happens when the canvas has space but two features fall on the same pixel.

## Video overview

{% assign t17_video = site.static_files | where: "path", "/video/Blog/2027-01-21-17-tintolib-feature-relocation.mp4" | first %}
{% if t17_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-21-17-tintolib-feature-relocation.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-21-17-tintolib-feature-relocation.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-21-17-tintolib-feature-relocation.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to detect pixel collisions in a fitted encoder, explain what each method writes in a shared pixel, relocate features with `relocate`, choose a displacement cost with `relocate_metric`, and recognize the configurations where relocation is not possible.

## 1. How two features reach the same pixel

TINTO, DeepInsight and Fotomics build the layout in two steps. First they represent each feature as a point in two dimensions: TINTO and DeepInsight reduce the dimensionality of the transposed TRAIN table, usually with PCA, and Fotomics uses the Fourier transform. Then they convert the points into rows and columns of the canvas.

The second step rounds. Two points that are close but different can end on the same pixel. This is a **collision**. It is common, because the purpose of the projection is to put similar features close to each other.

A larger canvas reduces collisions but does not exclude them. Two columns with the same content, such as a temperature stored in two units after scaling, give the same point on a canvas of any size.

{% assign t17_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-21-17-collision-concept.jpeg" | first %}
{% if t17_fig1 %}
![Two features on one pixel and the same features on separate pixels](/images/Blog/2027-01-21-17-collision-concept.jpeg)

*(Figure 1. Conceptual illustration. Rounding places two close points on one pixel; relocation assigns them different pixels.)*
{% endif %}

## 2. What a shared pixel contains

A pixel has one value, so each method needs a rule:

| Encoder | Value of a shared pixel | What you can recover |
| :--- | :--- | :--- |
| TINTO without blur | The last feature written, in column order | Only that feature |
| DeepInsight, Fotomics with `group_method="avg"` (default) | The mean of the features | Only the mean |
| DeepInsight, Fotomics with `group_method="rev"` | A mean weighted by relevance | Only the weighted mean |

In TINTO without blur, the hidden features have no effect on the image: a network could not learn from them, whatever its size. In the other two methods they have a combined effect.

IGTD and REFINED do not have this problem, because their layouts give one pixel to each feature by construction.

## 3. Detect collisions

A fitted encoder describes its layout. `layout_statistics_` gives the totals and `coordinates_` the position of each feature:

```python
encoder = TINTO(problem="unsupervised", image_size=(20, 20), relocate=None,
                format="npy", random_seed=42)
encoder.fit(train)

statistics = encoder.layout_statistics_
print(statistics["n_features"], statistics["n_anchor_pixels"], statistics["n_collisions"])

groups = encoder.coordinates_.groupby(["row", "column"])["feature"].apply(list)
print(groups[groups.apply(len) > 1])
```

`n_collisions` is the number of features minus the number of occupied pixels. Three features on one pixel are two collisions. To ask about one pixel, use `encoder.get_pixel_features(row, column)`.

The teaching table of this series has a real example. In the published run of [Tutorial 13](/blog/2026/12/13-tintolib-native-image-export/), with a 20 × 20 canvas and TINTOlib 1.4.1, `proxy` and `signal` shared the pixel in row 15 and column 12. Six features used five pixels.

## 4. Measure what is hidden

Counting collisions is useful, but a direct test is clearer. For each feature, read the raster at its pixel and compare it with the scaled value that the encoder received:

```python
places = encoder.coordinates_[["row", "column"]].astype(int).to_numpy()
observed = rasters[:, places[:, 0], places[:, 1]]
expected = encoder.transformer.transform(validation)
error = abs(observed - expected)
```

In TINTO without blur, the error is zero for the features that remain visible and different from zero for the hidden ones. The notebook runs this check on the 16 validation rows. The number of hidden features equals `n_collisions`.

The test needs the native NPY raster. A PNG adds a colormap and 8-bit rounding, so its values cannot be compared directly.

## 5. Relocate the features

`relocate="lsa"` gives each feature its own pixel. TINTOlib writes the problem as an assignment: *F* features, *P* pixels and a cost *C* for placing each feature on each pixel. It looks for the assignment with the minimum total cost:

$$
\min_{\pi} \; \sum_{i=1}^{F} C_{i,\,\pi(i)}
\qquad \text{with } \pi(i) \neq \pi(j) \text{ if } i \neq j .
$$

{% assign t17_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-21-17-assignment-steps.jpeg" | first %}
{% if t17_fig2 %}
![Steps from the projection to the final assignment](/images/Blog/2027-01-21-17-assignment-steps.jpeg)

*(Figure 2. Conceptual workflow. Projection, cost of each feature and pixel, assignment and layout without collisions. Everything is learned on TRAIN.)*
{% endif %}

SciPy solves this problem exactly with `linear_sum_assignment`. The cost grows with the distance between the projected position and the pixel, so features stay close to where the projection placed them.

```python
encoder = TINTO(problem="unsupervised", image_size=(20, 20), relocate="lsa",
                format="npy", random_seed=42)
encoder.fit(train)
print(encoder.layout_statistics_["n_collisions"])    # 0
```

After relocation, the read-back test gives zero error for the six features in all the validation images.

{% assign t17_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-21-17-collision-relocation.png" | first %}
{% if t17_fig3 %}
![TINTO image without relocation and with relocation](/images/Blog/2027-01-21-17-collision-relocation.png)

*(Figure 3. Output of the companion notebook. The same validation row. On the left, the features in red share a pixel. On the right, each feature has its own.)*
{% endif %}

## 6. TINTO and DeepInsight do not move the same features

The parameter is the same, but the methods use it in different ways:

| | TINTO | DeepInsight and Fotomics |
| :--- | :--- | :--- |
| Features assigned | All, at the same time | Only those that share a pixel |
| Who keeps the pixel | The solution with the lowest total cost decides | The most relevant feature of the group |
| Can a feature without collision move? | Yes | No |
| Default cost | Squared Euclidean distance | Manhattan distance × relevance of the feature |
| If there are no collisions | The assignment is still solved | Nothing changes |

The relevance of DeepInsight and Fotomics comes from the projection of TRAIN. It is not the importance of the feature for your target. You can read it in `feature_relevance_`.

In DeepInsight, the number of features that move equals the number of collisions. The notebook checks this and draws both cases.

{% assign t17_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-21-17-displacement.png" | first %}
{% if t17_fig4 %}
![Features that change pixel in TINTO and in DeepInsight](/images/Blog/2027-01-21-17-displacement.png)

*(Figure 4. Output of the companion notebook. Arrows go from the pixel without relocation to the final pixel. In this table each method moves one feature, so the figure does not show TINTO moving a feature that had no collision.)*
{% endif %}

## 7. Choose the displacement cost

`relocate_metric` changes how distance is measured:

| Value | Effect |
| :--- | :--- |
| `None` | Default of each method |
| `"manhattan"` | Rows plus columns |
| `"euclidean"` | Straight-line distance |
| `"sqeuclidean"` | Penalizes long moves more |
| `"chebyshev"` | The larger of rows and columns |
| `("minkowski", p)` | General case, with `1 <= p <= 64` |

The choice matters when there are many collisions and little space. With few, different options can give the same layout. Total costs of different metrics have different units, so they cannot be compared. A lower cost means that features moved less; it does not mean a better model.

## 8. The default in version 1.4.3

You usually do not need to write `relocate`. If you omit it, TINTOlib decides in `fit`:

- If the configuration and the data allow it, it applies `"lsa"`.
- If not, it fits as in earlier versions, without an error or a warning.

After `fit`, `encoder.relocate` contains the value that was applied. Read it when you document an experiment.

Relocation is **not** applied by default in these cases:

| Encoder | Case |
| :--- | :--- |
| TINTO | Algorithm other than PCA, `submatrix=False`, repeated column names or a canvas side below 2 |
| DeepInsight | Projection other than PCA |
| DeepInsight, Fotomics | A call with the deprecated `algorithm_opt` |
| All three | More features than pixels |
| TINTO | Fewer than two features or rows, or values that are not finite |

If you write `relocate="lsa"` in one of them, you get an error that explains the reason. With more features than pixels, the message starts with `CAPACITY_EXCEEDED`. If you want to be sure that there are no collisions, write the value explicitly.

## 9. The greedy solver

`relocate="greedy"` uses another solver, inspired by the heuristic of Brown et al. It starts with a simple assignment and improves it with swaps and moves while the cost goes down. It also avoids collisions, but does not guarantee the minimum cost. It needs an extra dependency:

```bash
python -m pip install "TINTOlib[greedy]"
```

Set `random_seed` if you need the same result in every run. For most tables `"lsa"` is the simple choice, because its result is optimal for the chosen cost.

## 10. Memory and time

In TINTO the cost table has one row per feature and one column per pixel. It needs about 8 bytes × features × pixels:

| Features | Canvas | Approximate table |
| ---: | :---: | ---: |
| 50 | 20 × 20 | 0.16 MB |
| 500 | 64 × 64 | 16 MB |
| 2000 | 224 × 224 | 800 MB |

DeepInsight and Fotomics need less, because the table contains only the features in conflict and the free pixels. If the table is too large, use a smaller canvas with `zoom`, as [Tutorial 16](/blog/2027/01/16-tintolib-image-size/) explains, or `relocate=None`.

## 11. Should you always relocate?

Relocation has a price: some features move away from the position that the projection gave them. Whether that is better depends on the data and the model.

> Relocation improved development-set performance in most of our comparisons (97 of 132), but not in every dataset or architecture. The comparisons used 20x20, PCA and no blur; Fotomics was evaluated with MinMax scaling and `outliers_treatment='max/min'`, not with its defaults (LogScaler and `'zero'`).

Some cases where `relocate=None` is reasonable:

- You need to reproduce an experiment or the original method.
- The colliding features are copies, and one visible value is enough.
- Relocation is one of the factors of your ablation study.

If you compare both options, use validation data and keep the rest of the configuration fixed.

## 12. Interpretation

Collisions also affect explanations. If two features share a pixel, an attribution map gives one value for both, and it is not possible to separate them. `project_attributions` reports that part as ambiguous. With relocation, each feature has its own pixel and the correspondence is unique, as long as the image has no blur.

This makes the explanation easier to assign to a column. It does not make the model causal or the attribution method more reliable.

## 13. Conclusions

A collision is a consequence of rounding, not an error in the data. In TINTO it can remove a feature from the image completely; in DeepInsight and Fotomics it mixes it with others. `layout_statistics_` detects the problem and a read-back test measures it. `relocate="lsa"`, the default when possible since version 1.4.3, gives each feature its own pixel with the smallest total displacement for the chosen cost. Record the applied value and compare it with `relocate=None` if the decision is relevant for your study.

## 14. Exercises

1. Nine features occupy six pixels. How many collisions are there? Can you know how many pixels are shared?
2. Add to the teaching table a copy of `signal` in other units, `1.8 * signal + 32`. Predict what happens with `relocate=None` on a 50 × 50 canvas, and check it.
3. In TINTO without blur, change the order of `proxy` and `signal` in the table. Which one is visible now? Is the information lost the same?
4. Explain why a feature without collision can move in TINTO but not in DeepInsight.
5. Design an ablation study of `relocate` for a CNN. Which parameters must stay fixed, how many seeds would you use and with which data would you decide?

## 15. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [relocation in TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/relocate.py), [assigners](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/assigner.py), [TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/tinto.py) and [DeepInsight](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/deepInsight.py).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Sharma, A., Vans, E., Shigemizu, D., Boroevich, K. A., & Tsunoda, T. (2019). DeepInsight: A methodology to transform a non-image data to an image for convolution neural network architecture. *Scientific Reports, 9*, 11399. [DOI: 10.1038/s41598-019-47765-6](https://doi.org/10.1038/s41598-019-47765-6).
- Brown, P., Yang, Y., Zhou, Y., & Pullan, W. (2017). A heuristic for the time constrained asymmetric linear sum assignment problem. *Journal of Combinatorial Optimization, 33*(2), 551–566. [DOI: 10.1007/s10878-015-9979-2](https://doi.org/10.1007/s10878-015-9979-2).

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

The next article, **Fit on TRAIN, Transform Everything**, explains what an encoder learns in `fit`, how to verify that `transform` does not use information from other samples and how to encode cross-validation folds without leakage.

{% include blog-footer.html %}
