---
layout: single
published: true
mathjax: true
title: "From Image Heatmaps to Feature Attributions with project_attributions"
date: 2027-03-11
last_modified_at: 2027-03-11
permalink: /blog/2027/03/24-tintolib-feature-attributions/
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
  - "project_attributions"
  - "Saliency maps"
  - "Gradient x input"
  - "Feature attribution"
  - "Perturbation"
  - "PyTorch"
description: "Project signed image attributions onto tabular features with TINTOlib: conservation of mass, residuals, shared pixels and the limits of the result."
excerpt: "Learn to turn a heatmap over a synthetic image into a table of attributions per feature, without losing track of any of it."
image: /images/Blog/2027-03-11-24-tintolib-feature-attributions.jpeg
header:
  teaser: /images/Blog/2027-03-11-24-tintolib-feature-attributions.jpeg
post_number: 24
short_title: "From heatmaps to feature attributions"
series: models
topics:
  - "Explainability"
  - "Deep and hybrid models"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Explainable AI · PyTorch</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Attributions per Feature</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Move a signed attribution map from pixels back to the features, keep count of every unit of mass and read the result with care.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">project_attributions</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">residual</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">uniform</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Saliency</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-03-11-24-tintolib-feature-attributions.jpeg" alt="Conceptual illustration of a heatmap over pixels turned into one bar per feature" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Advanced. You need PyTorch, gradients and the coordinate queries of Tutorial 23.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-03-11-24-tintolib-feature-attributions.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2 and 4 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It trains a very small network only to have something to explain, and does not evaluate any explanation method.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 23](/blog/2027/03/23-tintolib-coordinates-fitted-state/) located every feature in the image. Here a map of attributions over the pixels is brought back to the features.

## Video overview

{% assign t24_video = site.static_files | where: "path", "/video/Blog/2027-03-11-24-tintolib-feature-attributions.mp4" | first %}
{% if t24_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-03-11-24-tintolib-feature-attributions.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-03-11-24-tintolib-feature-attributions.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-03-11-24-tintolib-feature-attributions.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to compute a signed attribution map, project it with `project_attributions`, verify that its mass is conserved, interpret the residual, choose a collision policy and state what the result does not show.

## 1. Two steps that must not be confused

1. **Attribution:** a method (yours) assigns a number to each pixel of one input of one model.
2. **Projection:** `project_attributions` moves those numbers to the features through the learned anchors.

TINTOlib does only the second one. It runs no model, computes no gradient and cannot check that your map belongs to that encoder; its metadata records `alignment_verified: False` and `causal_attribution_guaranteed: False`.

## 2. The projection

Let $A \in \mathbb{R}^{h \times w}$ be the map and $G_p$ the set of features anchored at pixel $p$. For a feature $j$ alone on its pixel, $\phi_j = A_p$. The rest goes to two residuals:

$$
\sum_{j} \phi_j \;+\; R_{\text{no anchor}} \;+\; R_{\text{ambiguous}} \;=\; \sum_{p} A_p .
$$

$R_{\text{no anchor}}$ collects the pixels without features and $R_{\text{ambiguous}}$ the shared ones. With `zoom > 1` and `space="exported"`, each anchor is a block of pixels.

{% assign t24_fig1 = site.static_files | where: "path", "/images/Blog/2027-03-11-24-pixel-to-feature.jpeg" | first %}
{% if t24_fig1 %}
![Attributions on anchor pixels go to their feature and the rest goes to the residual](/images/Blog/2027-03-11-24-pixel-to-feature.jpeg)

*(Figure 1. Conceptual illustration. Each anchor pixel sends its attribution to its feature. Empty pixels are not discarded: they are added to the residual.)*
{% endif %}

## 3. Supported encoders

TINTO, IGTD, REFINED, DeepInsight and Fotomics, with anchors without blur. TINTO also needs PCA and `submatrix=True`. Any other encoder raises `NotImplementedError`, including your own subclasses.

## 4. The call

```python
out = encoder.project_attributions(
    heatmap,              # owned NumPy array, float32 or float64, shape (h, w)
    space="logical",      # or "exported"
    max_items=22,         # budget: pixels plus features
)
out["features"]       # signed, positive, negative, absolute per feature
out["residual"]       # no_anchor and ambiguous_anchor
out["diagnostics"]    # totals, coverage and closure error
```

`space` and `max_items` are mandatory. `positive` and `negative` are both reported as magnitudes, `signed` is their difference and `absolute` their sum. They are kept apart because, over a block of pixels or a shared pixel, opposite signs cancel in `signed` and would look like no relevance.

A frequent surprise with PyTorch: `tensor.detach().numpy()` is a view of the tensor and is rejected with `TypeError`. Make a copy:

```python
heatmap = gradient.detach().cpu().numpy().astype(np.float64)
```

## 5. Two maps on the same input

The notebook computes, for the logit of a small CNN, the **gradient** (saliency) and **gradient × input**. They differ in an important way on tabular images:

- The gradient is in general not zero on empty pixels: the convolution sees them, so changing them would change the output. That mass goes to the residual.
- Gradient × input is exactly zero where the pixel is zero. The residual of empty pixels vanishes by construction, **not** because the model ignores those positions.

For the same reason, a feature at its TRAIN minimum, which `MinMaxScaler` maps to 0, receives no gradient × input attribution. In this run, with `proxy` set to its minimum, its projected saliency is 22.1 and its projected gradient × input is exactly 0. For the raster of Figure 2, saliency places 35% of its absolute mass on the ten empty pixels; gradient × input places none there, by construction.

{% assign t24_fig2 = site.static_files | where: "path", "/images/Blog/2027-03-11-24-attribution-map.png" | first %}
{% if t24_fig2 %}
![A raster, its gradient times input map and the attribution of each feature](/images/Blog/2027-03-11-24-attribution-map.png)

*(Figure 2. Output of the companion notebook. One VALIDATION raster, the signed map over its pixels and its projection onto the features.)*
{% endif %}

Neither map satisfies completeness: their sum is not the difference between two model outputs. The projection conserves the mass **of the map**, whatever that map means. Methods such as integrated gradients do satisfy completeness with respect to a baseline, and their maps can be projected in the same way.

## 6. Shared pixels

| `collision` | Mass of a shared pixel | Assumption |
| :--- | :--- | :--- |
| `"residual"` (default) | Goes to `ambiguous_anchor` | None: it cannot be assigned |
| `"uniform"` | Split equally among its features | Equal shares, which the image cannot justify |

{% assign t24_fig3 = site.static_files | where: "path", "/images/Blog/2027-03-11-24-shared-pixel.jpeg" | first %}
{% if t24_fig3 %}
![A shared pixel is sent to the residual or split equally between two features](/images/Blog/2027-03-11-24-shared-pixel.jpeg)

*(Figure 3. Conceptual illustration. The two policies for a pixel that holds two features. Neither one recovers which of them produced the value.)*
{% endif %}

Report the policy and the residual next to any ranking. A table of features with 30% of the mass in the residual does not mean the same as one with 1%.

## 7. Contrast with a perturbation

The notebook replaces each feature by its TRAIN mean, rebuilds the images and measures the change of the logit, over the whole VALIDATION set.

{% assign t24_fig4 = site.static_files | where: "path", "/images/Blog/2027-03-11-24-perturbation.png" | first %}
{% if t24_fig4 %}
![Share of each feature according to saliency, gradient times input and a perturbation of the table](/images/Blog/2027-03-11-24-perturbation.png)

*(Figure 4. Output of the companion notebook. Three shares per feature. They measure different things and are not expected to be identical.)*
{% endif %}

In this run the three measures give `signal` and `proxy` more than 80% of the total, and their Spearman rank correlations are between 0.89 and 0.94. With six features, one data set and one training seed this is an illustration of the comparison, not a validation of the methods.

How to read a disagreement:

- A gradient is local; a replacement is a finite change.
- Gradient × input is relative to the value 0; the perturbation, to the TRAIN mean.
- With correlated features, replacing one of them creates rows that are unlikely in the data.

Agreement does not prove that the explanation is right, and disagreement does not say which of the two is wrong.

## 8. A minimum protocol for reporting

1. State the model output that is explained (logit or probability, and class).
2. State the attribution method and its baseline.
3. State the space, the collision policy and the residual mass.
4. Aggregate over more than one input, and over more than one training seed.
5. Include a sanity check, for example that the map changes when the weights are randomized.
6. Contrast with a perturbation on data that were not used to select the model.
7. Write "associated with the output of the model", not "causes".

## 9. Common mistakes

1. Passing a view of a tensor.
2. Passing a map of a different shape, or computed on an image resized for the network.
3. Normalizing the map to its maximum before comparing different inputs.
4. Dropping the residual and renormalizing the features to 100% without saying so.
5. Reading the ranking of one row as the importance of a feature in the data set.

## 10. Conclusions

`project_attributions` is an exact and auditable change of coordinates: it moves mass from pixels to features and says what it could not move. The scientific weight of the result rests on the attribution method, the model and the validation around them.

## 11. Exercises

1. A pixel with attribution $-0.6$ is shared by three features. Give their values under both policies.
2. Why does gradient × input put no mass on empty pixels, and what would change with standardized data?
3. Project the map of an exported image with `zoom=2` and check that the closure holds.
4. Implement integrated gradients with the TRAIN mean raster as baseline and compare the three rankings.

## 12. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [attribution projection](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/_attribution_projection.py) and [mapping encoders](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/mappingMethod.py).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Simonyan, K., Vedaldi, A., & Zisserman, A. (2014). Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps. *ICLR Workshop*. [arXiv: 1312.6034](https://arxiv.org/abs/1312.6034).
- Shrikumar, A., Greenside, P., & Kundaje, A. (2017). Learning Important Features Through Propagating Activation Differences. *International Conference on Machine Learning*. [arXiv: 1704.02685](https://arxiv.org/abs/1704.02685).
- Sundararajan, M., Taly, A., & Yan, Q. (2017). Axiomatic Attribution for Deep Networks. *International Conference on Machine Learning*. [arXiv: 1703.01365](https://arxiv.org/abs/1703.01365).
- Adebayo, J., Gilmer, J., Muelly, M., Goodfellow, I., Hardt, M., & Kim, B. (2018). Sanity Checks for Saliency Maps. *Advances in Neural Information Processing Systems, 31*. [arXiv: 1810.03292](https://arxiv.org/abs/1810.03292).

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

The next article joins the whole series in one experiment with baselines, several seeds and a single evaluation on TEST.

{% include blog-footer.html %}
