---
layout: single
published: true
mathjax: true
title: "A Complete, Reproducible Tabular-to-Image Workflow with TINTOlib"
date: 2027-03-18
last_modified_at: 2027-03-18
permalink: /blog/2027/03/25-tintolib-complete-workflow/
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
  - "Deep Learning"
tags:
  - "Experimental design"
  - "Baselines"
  - "Random seeds"
  - "Bootstrap intervals"
  - "PyTorch"
  - "Model selection"
description: "An end-to-end TINTOlib experiment with TRAIN-only fitting, tabular baselines, several seeds, selection on VALIDATION and a single TEST evaluation."
excerpt: "Put the previous tutorials together in one experiment that can be repeated and audited."
image: /images/Blog/2027-03-18-25-tintolib-complete-workflow.jpeg
header:
  teaser: /images/Blog/2027-03-18-25-tintolib-complete-workflow.jpeg
post_number: 25
short_title: "A complete, reproducible workflow"
series: workflow
topics:
  - "Data leakage and reproducibility"
  - "Deep and hybrid models"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Experimental Design · PyTorch</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">A Complete Workflow</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Split, fit on TRAIN, export, load, train with several seeds, select on VALIDATION and open TEST once.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">TINTO</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">RasterScale</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">PyTorch</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Baselines</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-03-18-25-tintolib-complete-workflow.jpeg" alt="Conceptual illustration of a workflow from a table to a single final evaluation" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Advanced. You need PyTorch, scikit-learn and the earlier tutorials on fitting and loading.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-03-18-25-tintolib-complete-workflow.ipynb).

> **Evidence status.** The cover and Figures 1 and 4 are conceptual illustrations. Figures 2 and 3 are outputs of the companion notebook, which uses seed 42 and a synthetic table of 600 rows. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It trains small models on one synthetic data set; its results illustrate a protocol and are not evidence about tabular-to-image methods in general.

---

> **Series note.** This article continues the TINTOlib 1.4 series and puts together [Tutorial 18](/blog/2027/01/18-tintolib-train-only-fitting/) (TRAIN-only fitting), [Tutorial 21](/blog/2027/02/21-tintolib-raster-scale/) (raster scaling) and [Tutorial 22](/blog/2027/02/22-tintolib-loading-images/) (loading).

## Video overview

{% assign t25_video = site.static_files | where: "path", "/video/Blog/2027-03-18-25-tintolib-complete-workflow.mp4" | first %}
{% if t25_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-03-18-25-tintolib-complete-workflow.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-03-18-25-tintolib-complete-workflow.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-03-18-25-tintolib-complete-workflow.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to order the steps of a tabular-to-image experiment without leakage, give baselines the same budget as the proposed model, separate two sources of variability and save a record that allows others to repeat the run.

## 1. The protocol, before the code

| Step | Learns from | Uses |
| :--- | :--- | :--- |
| Split | Nothing | All rows, once, stratified |
| Fit encoder and scaler | TRAIN | TRAIN |
| Fit models | TRAIN | TRAIN |
| Select configuration | VALIDATION | VALIDATION |
| Final evaluation | Nothing | TEST, once |

{% assign t25_fig1 = site.static_files | where: "path", "/images/Blog/2027-03-18-25-protocol.jpeg" | first %}
{% if t25_fig1 %}
![The split, the fitting on TRAIN, the selection on VALIDATION and one evaluation on TEST](/images/Blog/2027-03-18-25-protocol.jpeg)

*(Figure 1. Conceptual illustration. TEST stays closed until every decision has been made.)*
{% endif %}

Decide before running: the candidates, the selection criterion, the seeds and the metrics. Changing any of them after seeing TEST turns TEST into validation data.

## 2. Data

The notebook generates 12 features from four latent factors. The target depends on an interaction between two factors plus a third one; the fourth is irrelevant. Knowing the structure helps to reason about the results, and at the same time limits what can be concluded from them.

## 3. Encoder and labels

```python
encoder = TINTO(problem="classification", format="npy", image_size=(8, 8), random_seed=42)
encoder.fit(train)                      # train includes the target as last column
encoder.transform(validation, "validation")
```

Image paths and labels come from `classification.csv`, never from a listing of the folders. A `classification` encoder expects the target column also in `transform`; for unlabeled production data, plan this before (for example, with a placeholder column, or an `unsupervised` encoder).

## 4. Baselines with the same budget

A CNN on images is only informative next to strong tabular models that had the same opportunities:

| Family | Input | Configurations |
| :--- | :--- | :--- |
| Logistic regression | Scaled table | 4 values of `C` |
| Random forest | Scaled table | 4 values of `min_samples_leaf` |
| MLP | Scaled table | 2 widths × 2 lengths of training |
| CNN | TINTO images | 2 widths × 2 lengths of training |

The three tabular models receive the column scaling of the encoder. The MLP is the closest control: the same optimizer, loss and seeds, without the image. It is not matched with the CNN in number of parameters. Tree ensembles are included because they are a demanding reference on typical tabular data.

## 5. Selection with several seeds

For each configuration the notebook reports the mean and standard deviation of the VALIDATION log-loss over five seeds (the logistic regression is deterministic and is fitted once). The lowest mean wins.

{% assign t25_fig2 = site.static_files | where: "path", "/images/Blog/2027-03-18-25-selection.png" | first %}
{% if t25_fig2 %}
![Validation log-loss of the four configurations of each model family](/images/Blog/2027-03-18-25-selection.png)

*(Figure 2. Output of the companion notebook. VALIDATION log-loss of every candidate; the circle marks the selected configuration of each family.)*
{% endif %}

## 6. TEST, once

The evaluation function refuses a second call. This protects against accidents, not against running the notebook again: the discipline is yours. For a publication, record the date of the final run and do not modify the candidates afterwards.

{% assign t25_fig3 = site.static_files | where: "path", "/images/Blog/2027-03-18-25-test-results.png" | first %}
{% if t25_fig3 %}
![Test accuracy of each model family with two kinds of uncertainty](/images/Blog/2027-03-18-25-test-results.png)

*(Figure 3. Output of the companion notebook. TEST accuracy of the selected configuration of each family, with a bootstrap interval over rows and the standard deviation over seeds.)*
{% endif %}

## 7. Two different uncertainties

| | Standard deviation over seeds | Bootstrap over TEST rows |
| :--- | :--- | :--- |
| Varies | Initialization, batch order, bootstrap of the forest | Which rows are evaluated |
| Fixed | Data and split | The trained models |
| Does not capture | Sampling of the data | Variability of TRAIN |

{% assign t25_fig4 = site.static_files | where: "path", "/images/Blog/2027-03-18-25-two-uncertainties.jpeg" | first %}
{% if t25_fig4 %}
![Variation between seeds and variation between test samples are different quantities](/images/Blog/2027-03-18-25-two-uncertainties.jpeg)

*(Figure 4. Conceptual illustration. A small variation between seeds does not imply that the difference between two models would hold on other rows.)*
{% endif %}

Compare models **on the same rows**: the notebook gives the interval of the paired difference of accuracy between the CNN and each baseline. If it contains 0, this experiment does not separate them, and failing to separate them is not evidence that they are equal. With three comparisons and no correction, treat isolated findings with caution.

Neither quantity measures what happens with another split or another TRAIN set. For a claim about methods you need repeated or nested cross-validation, several data sets and a statistical procedure defined in advance.

### Results of this run

| Family | Selected configuration | VALIDATION log-loss | TEST log-loss | TEST accuracy (95% bootstrap) |
| :--- | :--- | :--- | :--- | :--- |
| Logistic regression | `C=1` | 0.570 | 0.569 | 0.700 (0.617 to 0.783) |
| Random forest | `min_samples_leaf=1` | 0.495 | 0.411 | 0.825 (0.755 to 0.890) |
| MLP | width 32, 60 epochs | 0.542 | 0.420 | 0.798 (0.735 to 0.855) |
| CNN | width 16, 60 epochs | 0.513 | 0.384 | 0.850 (0.797 to 0.897) |

| Paired difference of accuracy | Estimate | 95% interval |
| :--- | :--- | :--- |
| CNN − logistic regression | 0.150 | 0.075 to 0.222 |
| CNN − random forest | 0.025 | −0.025 to 0.077 |
| CNN − MLP | 0.052 | 0.013 to 0.093 |

**What the run shows.** The three non-linear models have better point estimates than the logistic regression, in line with the interaction in the target, although a paired interval was computed only for CNN − logistic regression. The CNN and the random forest are **not** separated: their order on VALIDATION (the forest first) is reversed on TEST.

**What it does not show.** The interval of CNN − MLP excludes 0, but this difference cannot be attributed to the image representation:

- both networks were selected at the largest width and the longest training of their grids, so the search is probably too short for both, and the forest was selected at the edge of its grid too (`min_samples_leaf=1`);
- the selected CNN has 2737 parameters and the selected MLP 1505;
- there is one split, one data set and three comparisons without correction.

Widening the grids now and evaluating again on the same TEST would turn it into validation data. A new comparison needs new rows, which synthetic data can provide, and candidates fixed beforehand.

These values come from one run (Python 3.11, macOS arm64). Other hardware or versions can give other digits.

## 8. Determinism and record

With fixed seeds, one thread and deterministic algorithms, the notebook checks that training the selected CNN again gives the same outputs on the same machine. It does not promise it across hardware or versions.

The record contains:

- row indexes of the three partitions and feature names;
- candidates, seeds, criterion and selection table;
- TEST metrics and paired differences;
- versions of Python and libraries;
- the fitted encoder, the raster limits and the weights.

The notebook reloads the last three and checks that they give the same outputs.

## 9. Common mistakes

1. Fitting the encoder or a scaler before the split.
2. Tuning the CNN extensively and leaving the baselines at their defaults.
3. Reporting the best seed.
4. Selecting the epoch or the architecture with TEST.
5. Presenting the result of one data set as evidence for a method.

## 10. Conclusions

The value of this workflow is not the number that it produces but that each number can be traced: which rows, which configuration, which seed and which rule. Whether the image representation helps has to be answered for each problem, against baselines that were given a fair chance.

## 11. Exercises

1. Replace the single split by 5 × 2 cross-validation. What must be refitted in each fold?
2. Add a fifth family (gradient boosting) with four configurations, before looking at TEST again with new data.
3. Repeat with `relocate=None` as a preregistered ablation and report both.
4. Explain why the bootstrap interval of a difference must be paired.

## 12. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/tinto.py), [image input and output](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/image_io.py) and [image export guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/image_io.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Grinsztajn, L., Oyallon, E., & Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? *NeurIPS Datasets and Benchmarks*. [arXiv: 2207.08815](https://arxiv.org/abs/2207.08815).
- Demšar, J. (2006). Statistical Comparisons of Classifiers over Multiple Data Sets. *Journal of Machine Learning Research, 7*, 1–30. [Article](https://www.jmlr.org/papers/v7/demsar06a.html).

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

The last article of this group writes a new encoder on the base classes of TINTOlib and tests it.

{% include blog-footer.html %}
