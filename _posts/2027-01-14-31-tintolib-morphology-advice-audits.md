---
layout: single
published: true
mathjax: true
title: "From Diagnosis to Decision: Advice and Audits in TINTOlib"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/31-tintolib-morphology-advice-audits/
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
  - "Good practices"
  - "Reproducibility"
  - "order_audit"
  - "seed_audit"
  - "Semivariogram"
  - "Relocation"
description: "Use good_practices, order_audit, seed_audit and the semivariogram of TINTOlib to fix problems and check the stability of a layout."
excerpt: "A method to go from a note of the report to a verified change, without touching TEST."
image: /images/Blog/2027-01-14-31-tintolib-morphology-advice-audits.jpeg
header:
  teaser: /images/Blog/2027-01-14-31-tintolib-morphology-advice-audits.jpeg
post_number: 31
short_title: "Advice and audits"
series: morphology
topics:
  - "Morphology diagnosis"
  - "Data leakage and reproducibility"
  - "Image size and layout"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.5.0 · Good Practices · Audits · Semivariogram</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">From Diagnosis to Decision</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Apply the advice of the report, verify its effect, audit the dependence on column order and seed, and compare ten methods.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">good_practices</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">order_audit</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">seed_audit</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">semivariogram</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-31-tintolib-morphology-advice-audits.jpeg" alt="Conceptual illustration of a cycle of diagnosis, change and verification" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Advanced. You need the two previous articles.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-31-tintolib-morphology-advice-audits.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2, 4 and 5 are outputs of the companion notebook, which uses the wine data set of scikit-learn with seed 42. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance. Printed values were obtained on macOS (Apple silicon) and can differ with other versions of the libraries.

---

> **Series note.** This article closes the series on morphology diagnosis. [Tutorial 29](/blog/2027/01/29-tintolib-first-morphology-report/) generated the report and [Tutorial 30](/blog/2027/01/30-tintolib-reading-morphology-report/) explained it.

## Video overview

{% assign t31_video = site.static_files | where: "path", "/video/Blog/2027-01-14-31-tintolib-morphology-advice-audits.mp4" | first %}
{% if t31_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-31-tintolib-morphology-advice-audits.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-31-tintolib-morphology-advice-audits.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-31-tintolib-morphology-advice-audits.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to apply a note of the report and verify its effect, decide what requires validation data, and audit how much a layout depends on the column order and the random seed.

## 1. The method

{% assign t31_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-31-advice-loop.jpeg" | first %}
{% if t31_fig1 %}
![A cycle of reading the note, changing the encoder, checking the report and comparing on validation](/images/Blog/2027-01-14-31-advice-loop.jpeg)

*(Figure 1. Conceptual illustration. One change at a time, checked first on the report and then on validation data.)*
{% endif %}

1. Read the note: what happens, why it matters, what to do.
2. Change **one** thing.
3. Fit again on TRAIN and generate the report again.
4. Train and compare with **validation** data.
5. Keep TEST closed until every decision is made.

The report can confirm step 3. It cannot replace step 4.

## 2. The notes

`report.good_practices()` returns a DataFrame. Besides the title, each note has `problem`, `how_it_happens`, `why_it_matters`, `what_to_do`, `why_it_helps`, `code`, `how_to_check`, `published`, `references`, `evidence` and `limits`.

| Note | Subject |
| :--- | :--- |
| BP1 | Features that are lost or share a pixel |
| BP2 | The PNG changes the meaning of the values or clips them |
| BP3 | Blur is active |
| BP4 | Features spread out in separate groups |
| BP5 | Image size |
| BP6 | The layout can change between fits |
| BP7 | Images depend on the rows transformed together |
| BP8 | A pixel is a cluster or a latent factor |
| BP9 | A pixel is not always one feature |
| BP10 | Keep TRAIN, validation and TEST apart |
| BP11 | Flips and rotations move the features |
| BP12 | The PNG shows one number as a color |

The `evidence` column separates what follows from the code of the method from what comes from experiments or published work, and `limits` says how far the advice goes.

## 3. A complete case

```python
encoder = TINTO(problem="classification", target="cultivar", image_size=(4, 4), relocate=None)
encoder.fit(train, report=False)
before = analyze_morphology(encoder, X_train)

advice = before.good_practices().iloc[0]
print(advice["what_to_do"])
print(advice["code"])
```

The first note is BP1. Its `problem` field is written with the numbers of your own report:

```text
6 of 13 features never reach the synthetic image: alcohol, ash, magnesium, total_phenols, flavanoids and 1 more. 11 of 13 features share their pixel with others.
```

It proposes relocation. We follow it and keep the image size:

```python
encoder = TINTO(problem="classification", target="cultivar", image_size=(4, 4), relocate="lsa")
```

{% assign t31_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-31-before-after.png" | first %}
{% if t31_fig2 %}
![The same image before and after relocation](/images/Blog/2027-01-14-31-before-after.png)

*(Figure 2. Output of the companion notebook. Before, several features share pixels; after, each of the 13 has its own.)*
{% endif %}

**Reading the figure.** Before, the 13 features occupy seven pixels; after, they occupy 13 and three pixels stay empty. Relocation trades part of the projected position of some features for keeping all of them in the image. Whether that trade helps a model is what the validation data must decide.

The note also states its limit: relocation gave better results in most of our comparisons on development data, but not in every dataset or architecture. Compare both options with validation data.

The second problem, the per-image PNG scale, is fixed with `png_clip="auto"`. The next report has neither of the two problems; what remains is information and the permanent reminder:

```text
['Other image sizes are possible', 'The layout can change between fits', 'Flips and rotations move the features', 'Keep TRAIN, validation and TEST apart']
```

Alternatively to a fixed PNG scale, use NPY files or the native arrays.

## 4. Column order

```python
from TINTOlib.morphology import order_audit, seed_audit

order_audit(lambda: TINTO(problem="unsupervised"), X_train)
```

The function receives a constructor, not an encoder, because it fits several new ones: a reference, a repetition and one per permutation of the columns (three by default). The encoders must be `unsupervised`, since `X_train` has no target.

| `result` | Meaning |
| :--- | :--- |
| `identical` | Same synthetic images |
| `rounding_differences` | No pixel changes by more than about a millionth of its value |
| `different` | The images change |
| `shape_changed` | The image size changes |

If the `repeat` row already differs, the method is not deterministic with that configuration, and the other differences cannot be attributed to the order. With the wine data, the `repeat` row and the three permutations are `identical` on the 50 rows compared, with no feature moved. This is evidence for these data, this configuration and three permutations; a few permutations may not detect a dependence that exists.

{% assign t31_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-31-audits.jpeg" | first %}
{% if t31_fig3 %}
![The same features in two column orders and two seeds, compared pixel by pixel](/images/Blog/2027-01-14-31-audits.jpeg)

*(Figure 3. Conceptual illustration. Schematic of two possible outcomes: with either factor, an audit can find the same layout or a different one.)*
{% endif %}

## 5. Random seed

```python
seed_audit(lambda seed: IGTD(problem="unsupervised", random_seed=seed), X_train)
```

| `run` | Seed | `result` | Identical rows | Mean absolute difference | Maximum | Features moved |
| :--- | ---: | :--- | ---: | ---: | ---: | ---: |
| repeat | 1 | `identical` | 50 of 50 | 0 | 0 | 0 |
| seed | 2 | `different` | 0 of 50 | 57.7 | 228.2 | 13 |
| seed | 3 | `identical` | 50 of 50 | 0 | 0 | 0 |

The differences are in native values, which `IGTD` writes between 0 and 255. Seed 2 moves all 13 features, while seed 3 reproduces the layout of the reference. Had the audit used only seeds 1 and 3, it would have shown no dependence: a few identical results do not establish that a layout is stable.

A different result with another seed is not an error. It means that several layouts are possible. Then:

- save the fitted encoder with the model;
- repeat the experiment with several seeds and report the dispersion, not only the best one;
- never choose the seed with TEST.

## 6. The semivariogram

It describes how different two pixels are as a function of their Manhattan distance $h$. For each image,

$$
\gamma(h) = \frac{1}{2\,N(h)} \sum_{(i,j):\, d(i,j) = h} (x_i - x_j)^2,
$$

averaged over the images, where $N(h)$ is the number of pairs of the mask at distance $h$. The normalized value divides by the same quantity over all the pairs: below 1, pixels at that distance are more alike than two taken at random.

```python
from TINTOlib.morphology import semivariogram

images = encoder.transform_to_arrays(X_train)
semivariogram(images, np.array(report.supports["masks"]["S"]))
```

{% assign t31_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-14-31-semivariogram.png" | first %}
{% if t31_fig4 %}
![Normalized semivariogram of the 4 by 4 layout](/images/Blog/2027-01-14-31-semivariogram.png)

*(Figure 4. Output of the companion notebook. Read it together with the number of pairs at each distance: with few pairs it is only a hint.)*
{% endif %}

**Reading the figure.** The normalized value grows with distance, from 0.68 at $h=1$ (17 pairs) to values above 1 from $h=3$: close pixels are more alike, and distant ones less, than two pixels taken at random. The last two points rest on three pairs and one pair. The value at $h=1$ is close to the Geary's C of 0.685 of the previous article. They need not be equal, because the semivariogram averages over the images before normalizing, while the report computes one $C$ per image and then averages.

Always read `pairs`. On the default 20 × 20 image of the example there is no pair at distance 1, and each distance from 2 to 6 has at most 8 pairs:

| $h$ | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pairs | 0 | 3 | 4 | 2 | 8 | 3 |
| Normalized $\gamma$ | not evaluable | 0.61 | 0.60 | 0.54 | 0.62 | 0.64 |

With so few pairs, this curve should not be interpreted.

## 7. Ten methods, one loop

The report works with the twelve methods of TINTOlib. The notebook builds it for ten; `REFINED` needs MPI and `SuperTML` needs the Arial font.

```python
for method in [TINTO, IGTD, DeepInsight, Fotomics, Clusters, BarGraph,
               DistanceMatrix, Combination, BIE, FeatureWrap]:
    encoder = method(problem="classification", target="cultivar")
    encoder.fit(train, report=False)
    analyze_morphology(encoder, X_train).save(f"reports/{method.__name__}.html")
```

| Method | Image size | Represented features | Items not checked |
| :--- | :--- | ---: | ---: |
| `TINTO` | (20, 20) | 13 | 0 |
| `IGTD` | (4, 4) | 13 | 0 |
| `DeepInsight` | (20, 20) | 13 | 0 |
| `Fotomics` | (20, 20) | 13 | 0 |
| `Clusters` | (4, 4) | 13 | 1 |
| `BarGraph` | (13, 13) | 13 | 2 |
| `DistanceMatrix` | (13, 13) | 13 | 2 |
| `Combination` | (13, 13) | 13 | 2 |
| `BIE` | (13, 32) | 13 | 2 |
| `FeatureWrap` | (8, 8) | 13 | 2 |

All ten represent the 13 features of these data with their default options. The items not checked are not failures: they are measures that do not apply, such as whether similar features sit together in a method that does not place them by similarity, or the semivariogram where each feature takes several pixels. The table does not rank the methods.

You can read the reports of the ten methods as they are: [TINTO](/assets/reports/morphology/TINTO.html) · [IGTD](/assets/reports/morphology/IGTD.html) · [DeepInsight](/assets/reports/morphology/DeepInsight.html) · [Fotomics](/assets/reports/morphology/Fotomics.html) · [Clusters](/assets/reports/morphology/Clusters.html) · [BarGraph](/assets/reports/morphology/BarGraph.html) · [DistanceMatrix](/assets/reports/morphology/DistanceMatrix.html) · [Combination](/assets/reports/morphology/Combination.html) · [BIE](/assets/reports/morphology/BIE.html) · [FeatureWrap](/assets/reports/morphology/FeatureWrap.html). The [Morphology page](/tintolib-morphology/) shows them side by side in one viewer.

A pixel does not mean the same in all of them: a feature in `IGTD`, a group of similar rows in `Clusters` and a pair of features in `DistanceMatrix`.

{% assign t31_fig5 = site.static_files | where: "path", "/images/Blog/2027-01-14-31-methods.png" | first %}
{% if t31_fig5 %}
![What a pixel holds in IGTD, Clusters and DistanceMatrix](/images/Blog/2027-01-14-31-methods.png)

*(Figure 5. Output of the companion notebook. The same data, three meanings of a pixel.)*
{% endif %}

For this reason, a single spatial statistic is not a fair criterion to rank methods.

## 8. A checklist before training

1. Every feature is `represented`, or you know why not.
2. The export has a documented scale, or you use native arrays.
3. You know whether a pixel is one feature, several or a group.
4. You have measured the effect of order and seed.
5. The encoder is saved with the model.
6. Geometric augmentation is off unless validation data support it.

## 9. Conclusions

The advice of the report turns a diagnosis into a concrete change, and the audits show how stable a layout is. Both work before and independently of any model. The final decision between configurations belongs to the validation data, with several seeds, and TEST is used once.

## 10. Exercises

1. Which notes of the table can be resolved by changing only the export, without changing the layout?
2. Design an experiment to decide between `relocate=None` with `blur=True` and `relocate="lsa"` without blur. What must stay fixed?
3. An order audit reports `different` for `repeat`. What can you conclude about the permutations?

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

To put these checks inside a complete experiment, see [A Complete, Reproducible Tabular-to-Image Workflow](/blog/2027/03/25-tintolib-complete-workflow/).

{% include blog-footer.html %}
