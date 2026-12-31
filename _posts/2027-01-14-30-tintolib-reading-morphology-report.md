---
layout: single
published: true
mathjax: true
title: "How to Read the Morphology Report of TINTOlib"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/30-tintolib-reading-morphology-report/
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
  - "Explainability"
tags:
  - "Morphology report"
  - "Moran's I"
  - "Geary's C"
  - "Pixel domains"
  - "Blur"
  - "PNG scaling"
description: "Interpret the morphology report of TINTOlib: feature states, pixel domains, Moran's I, Geary's C, blur, PNG scaling and what was not checked."
excerpt: "What each measure of the report means, how it is computed and what it does not say."
image: /images/Blog/2027-01-14-30-tintolib-reading-morphology-report.jpeg
header:
  teaser: /images/Blog/2027-01-14-30-tintolib-reading-morphology-report.jpeg
post_number: 30
short_title: "Reading the report"
series: morphology
topics:
  - "Morphology diagnosis"
  - "Explainability"
  - "PNG, NPY and scales"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.5.0 · Feature States · Domains · Moran and Geary</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">How to Read the Report</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Understand the state of each feature, the pixel domains, the spatial statistics and the effect of the PNG scale.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">features.state</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">domains G J S</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Moran's I</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Geary's C</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-30-tintolib-reading-morphology-report.jpeg" alt="Conceptual illustration of the pixel domains of a synthetic image" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Advanced. You need the previous article and basic statistics.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-30-tintolib-reading-morphology-report.ipynb).

> **Evidence status.** The cover and Figures 2 and 3 are conceptual illustrations. Figures 1 and 4 are outputs of the companion notebook, which uses the wine data set of scikit-learn with seed 42. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance. Printed values were obtained on macOS (Apple silicon) and can differ with other versions of the libraries.

---

> **Series note.** This article continues the series on morphology diagnosis. [Tutorial 29](/blog/2027/01/29-tintolib-first-morphology-report/) showed how to generate the report.

## Video overview

{% assign t30_video = site.static_files | where: "path", "/video/Blog/2027-01-14-30-tintolib-reading-morphology-report.mp4" | first %}
{% if t30_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-30-tintolib-reading-morphology-report.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-30-tintolib-reading-morphology-report.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-30-tintolib-reading-morphology-report.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to interpret the state of each feature and its quality, distinguish the pixel domains, compute Moran's I and Geary's C by hand, and say what the report cannot tell you.

## 1. Five questions, five places

| Question | Where to look |
| :--- | :--- |
| Do all the features reach the image? | `report.features` |
| How much of the image is used? | `report.supports`, `report.plot()` |
| Are neighboring pixels alike? | `report.spatial` |
| Does a pixel mix several features? | `report.assignment` |
| Does the PNG keep the meaning of the values? | `report.numeric` |

The notebook answers them by changing one option of the encoder at a time.

## 2. The state of each feature

| State | Meaning |
| :--- | :--- |
| `represented` | A change of the feature changed the synthetic image |
| `confirmed_lost` | It cannot reach the image, and the configuration explains why |
| `no_observed_influence` | No effect was seen, which is not a proof that there is none |
| `constant_in_train` | It has one value in TRAIN |
| `not_evaluable` | It could not be checked |

The probe changes one feature at a time. It can miss effects that need two features together. With a transformer that mixes columns, some statements become weaker: a feature can reach the image through another column.

With `image_size=(4, 4)` and `relocate=None`, six of the 13 wine features are lost and 11 share a pixel. `overwritten_by` says which feature stays, by its position in the order of `fit`:

| Lost feature | Pixel (row, column) | `overwritten_by` |
| :--- | :--- | :--- |
| `alcohol` | (1, 2) | 12, `proline` |
| `ash` | (2, 1) | 3, `alcalinity_of_ash` |
| `magnesium` | (2, 2) | 9, `color_intensity` |
| `total_phenols` | (1, 1) | 10, `hue` |
| `flavanoids` | (0, 1) | 11, `od280/od315_of_diluted_wines` |
| `proanthocyanins` | (1, 2) | 12, `proline` |

In every shared pixel the feature that stays is the last one in column order. Which information is lost therefore depends on how the columns of the data happen to be sorted.

{% assign t30_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-30-lost-features.png" | first %}
{% if t30_fig1 %}
![A 4 by 4 image in which several features share pixels](/images/Blog/2027-01-14-30-lost-features.png)

*(Figure 1. Output of the companion notebook. Without relocation on 4 × 4 pixels, several pixels receive more than one feature and only the last one remains.)*
{% endif %}

## 3. Pixel domains

| Domain | Pixels |
| :--- | :--- |
| **G** | The whole image |
| **J** | Those that some feature can change |
| **V** | Those that vary between the TRAIN rows |
| **S** | J and V together: they can change and they do |
| **B** | Background by construction |
| `undetermined` | Neither in J nor known to be background |

{% assign t30_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-30-pixel-domains.jpeg" | first %}
{% if t30_fig2 %}
![Nested pixel domains of a sparse synthetic image](/images/Blog/2027-01-14-30-pixel-domains.jpeg)

*(Figure 2. Conceptual illustration. A statistic on the whole image mixes the information with the empty space.)*
{% endif %}

With the default options, G has 400 pixels and J has 13.

| Domain | Pixels | Share of the image | Pairs of neighbors | Connected components |
| :--- | ---: | ---: | ---: | ---: |
| G | 400 | 100% | 760 | 1 |
| J, V, S | 13 each | 3.25% | 0 | 13 |
| B | 387 | 96.75% | 708 | 1 |

J, V and S coincide: every pixel that a feature can change does vary in TRAIN. J has 13 components and no pair of neighbors, that is, 13 isolated pixels.

Each domain has a `quality`: `exact`, `lower_bound`, `upper_bound` or `sample`. A lower bound means that there are at least those pixels. A value that cannot be evaluated is left empty and has a `reason`; it is never written as zero.

## 4. Moran's I and Geary's C

Both measure whether neighboring pixels are alike. Let $x_i$ be the value of pixel $i$ of a domain with $n$ pixels, $\bar{x}$ their mean and $E$ the set of pairs of neighbors, with rook adjacency (up, down, left, right):

$$
I = \frac{n}{|E|} \, \frac{\sum_{(a,b) \in E} (x_a - \bar{x})(x_b - \bar{x})}{\sum_{i} (x_i - \bar{x})^2},
\qquad
C = \frac{n-1}{2\,|E|} \, \frac{\sum_{(a,b) \in E} (x_a - x_b)^2}{\sum_{i} (x_i - \bar{x})^2}.
$$

Each TRAIN image gives one value of each, and the report shows their mean and standard deviation on G, J and S. Images that are constant on the domain have no value and are only counted.

| Value | Reading |
| :--- | :--- |
| $I > -1/(n-1)$ | Neighbors are more alike than with the values placed at random |
| $C < 1$ | Neighbors are alike |
| $C > 1$ | Neighbors are different |

The notebook computes both from these formulas and obtains the values of the report. | Image | Domain | Pixels | Pairs | Mean $I$ | Mean $C$ |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 4 × 4 | G | 16 | 24 | 0.015 | 0.864 |
| 4 × 4 | J and S | 13 | 17 | 0.205 | 0.685 |
| 20 × 20 | G | 400 | 760 | −0.029 | 1.078 |
| 20 × 20 | J and S | 13 | 0 | not evaluable (`no_edges`) | not evaluable |

With 4 × 4 pixels and relocation, both statistics indicate that occupied neighbors are somewhat alike ($C < 1$), and more clearly on J than on G, where the three empty pixels enter the computation. With 20 × 20 no two occupied pixels touch: J has no pairs, so the report gives no value. The values on G for that image ($C > 1$) describe isolated pixels surrounded by background rather than any relation between features. These are descriptive means over the TRAIN images of one data set, without a significance test.

{% assign t30_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-30-moran-geary.jpeg" | first %}
{% if t30_fig3 %}
![Two small grids, one with similar neighbors and one with very different neighbors](/images/Blog/2027-01-14-30-moran-geary.jpeg)

*(Figure 3. Conceptual illustration. Moran's I is high and Geary's C low when neighbors are alike.)*
{% endif %}

Two cautions:

- Compare on J or S. On G, the background dominates the result.
- A higher Moran's I does **not** mean that a model learns better.

## 5. Features that share pixels, and blur

Without blur, TINTO writes one feature per pixel. With `blur=True` each feature spreads around its center and the spots overlap. In the example, the maximum number of features that change one pixel goes from 1 to 12.

{% assign t30_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-14-30-blur.png" | first %}
{% if t30_fig4 %}
![Panels of the report with blur active](/images/Blog/2027-01-14-30-blur.png)

*(Figure 4. Output of the companion notebook. With blur, one pixel can be changed by up to 12 of the 13 features.)*
{% endif %}

**Reading the figure.** With blur, the pixels that change between rows go from 3.2% to 99.75% of the image, and only one corner pixel remains as background. The pixels with most features are near the center, where the spots overlap. The count includes every feature that changes a pixel, however little: it does not say how much each one contributes.

This matters for attribution methods such as Grad-CAM: a relevant pixel is one feature in the first case and can be several in the second. `pixel_map()` says what each pixel holds; it does not say how to split a score between features.

## 6. The PNG scale

By default, TINTO scales each PNG to its own minimum and maximum. The same value can then be a different gray in two files, and a change in one feature can change the gray of the others. With `png_clip="auto"` all the files share one scale:

| | Default | `png_clip="auto"` |
| :--- | :--- | :--- |
| `numeric["export"]["scaling"]` | `per_image_min_max` | `fixed_limits` |
| Features that change pixels that are not theirs | 13 | 0 |

Both options are valid. The point is to know which one you use. A fixed scale can clip values outside its limits, and the report counts them.

## 7. Does an image depend on the other rows?

`report.batch` draws a few TRAIN rows alone and together and compares them. A difference counts as rounding only if no pixel changes by more than about a millionth of its value. Not seeing a difference is not a proof: the check uses a few rows of TRAIN and can miss a dependence that appears only with other values. `contract["batch_dependent"]` says what follows from the configuration, and it prevails.

In the example, the result is `identical`: the 8 rows compared (`n_identical` = 8) give the same images alone and in a batch, with a maximum absolute difference of 0.

## 8. What was not checked

A stage whose estimated time is above `max_seconds`, or that would need too much memory, is skipped. `report.not_checked()` lists what was left out, why, and how to get it. Read it before you read the absence of a problem as a result.

```python
report.not_checked()
report.summary()      # one row per measure, with domain and quality
report.to_dict()      # JSON types only
```

To see it happen, the notebook analyzes again with a `max_seconds` too small for three of the stages:

```text
the probe of the features | its estimated time (0.00107 s) is above max_seconds
the TRAIN rows | its estimated time (0.0024 s) is above max_seconds
the batch check | its estimated time (0.00751 s) is above max_seconds
```

The times are estimates of this run and will differ on your computer. In `summary()`, note also the column `quality`: the number of represented features is a `lower_bound`, because a probe can show that a feature has an effect but cannot prove that another has none.

## 9. Limits of the report

- It describes synthetic images; it does not predict performance.
- The probe moves one feature at a time.
- It must receive TRAIN.
- It was developed and tested on macOS.

## 10. Conclusions

Read the report in this order: states, then domains, then spatial statistics, then export. Every number has a domain and a quality, and an empty value means "not evaluable". The statistics describe the arrangement of the values; whether that arrangement helps a model is an empirical question for your validation data.

## 11. Exercises

1. Compute by hand $I$ and $C$ for a 2 × 2 image with values 0, 0, 1, 1 (first row 0, 0; second row 1, 1).
2. Why is Moran's I on G close to zero or negative in a very sparse image, whatever the layout?
3. A report shows `no_observed_influence` for one feature. Give two explanations and how to tell them apart.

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

The next article, **From Diagnosis to Decision**, applies the advice of the report and audits the layout.

{% include blog-footer.html %}
