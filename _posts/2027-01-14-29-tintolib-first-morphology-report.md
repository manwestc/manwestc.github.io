---
layout: single
published: true
mathjax: true
title: "Your First Morphology Report: What Is Inside a Synthetic Image"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/29-tintolib-first-morphology-report/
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
  - "analyze_morphology"
  - "Diagnosis"
  - "HTML report"
  - "PDF report"
  - "Data inspection"
description: "Generate the morphology report of a fitted TINTOlib encoder, save it as HTML, Markdown or PDF and read its main figures."
excerpt: "One function call describes what your features do in the synthetic image and what each pixel holds."
image: /images/Blog/2027-01-14-29-tintolib-first-morphology-report.jpeg
header:
  teaser: /images/Blog/2027-01-14-29-tintolib-first-morphology-report.jpeg
post_number: 29
short_title: "Your first morphology report"
series: morphology
topics:
  - "Morphology diagnosis"
  - "Explainability"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.5.0 · TINTOlib.morphology · Diagnosis</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Your First Morphology Report</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Find out whether every feature reaches the synthetic image, which pixels hold information and what to check before training.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">analyze_morphology</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">report.save</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">HTML</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">PDF</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-29-tintolib-first-morphology-report.jpeg" alt="Conceptual illustration of a report that describes the pixels of a synthetic image" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-29-tintolib-first-morphology-report.ipynb).

> **Evidence status.** The cover and Figures 1 and 2 are conceptual illustrations. Figures 3, 4 and 5 are outputs of the companion notebook, which uses the wine data set of scikit-learn with seed 42. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance. Printed values were obtained on macOS (Apple silicon) and can differ with other versions of the libraries.

---

> **Series note.** This article opens the series on morphology diagnosis, a module that arrived with [version 1.5.0](/blog/2027/01/27-tintolib-1-5-0-whats-new/). It uses `transform_to_arrays`, explained in [Tutorial 28](/blog/2027/01/28-tintolib-arrays-single-channel-png/). The two following articles explain how to read the report and how to act on it.

## Video overview

{% assign t29_video = site.static_files | where: "path", "/video/Blog/2027-01-14-29-tintolib-first-morphology-report.mp4" | first %}
{% if t29_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-29-tintolib-first-morphology-report.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-29-tintolib-first-morphology-report.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-29-tintolib-first-morphology-report.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to generate the morphology report of a fitted encoder, save it in the format that you need, choose between the full and the basic version and read its first figures.

## 1. A question that the training loss does not answer

A network trains on synthetic images whether or not they contain your data. If two features fall on the same pixel and one overwrites the other, the images look normal and the loss goes down. The morphology report answers questions that come before training:

1. Do all the features reach the synthetic image?
2. Which pixels hold information?
3. Does a pixel mix several features?
4. Does the exported PNG keep the meaning of the values?

It is a diagnostic tool. **It does not score or rank methods and it does not predict the performance of a model.**

{% assign t29_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-29-report-workflow.jpeg" | first %}
{% if t29_fig1 %}
![From a fitted encoder and the TRAIN features to a report](/images/Blog/2027-01-14-29-report-workflow.jpeg)

*(Figure 1. Conceptual illustration. The report is computed from the fitted encoder and the TRAIN features, without labels.)*
{% endif %}

## 2. One function

```python
from TINTOlib.morphology import analyze_morphology
from TINTOlib.tinto import TINTO

encoder = TINTO(problem="classification", target="cultivar")
encoder.fit(train)                       # prints the summary

X_train = train.drop(columns="cultivar")
report = analyze_morphology(encoder, X_train)
```

```python
analyze_morphology(encoder, X_train, *, max_rows=1000, random_state=0, max_seconds=120)
```

Displaying the object gives a one-line identification of what was analyzed:

```text
MorphologyReport(method='TINTO', variant='no_blur_relocated', n_features=13, image_size=(20, 20), probe='complete', rows='complete')
```

`probe='complete'` and `rows='complete'` mean that neither stage was skipped for time or memory.

| Argument | Meaning |
| :--- | :--- |
| `encoder` | A fitted encoder |
| `X_train` | The TRAIN features only, without the target |
| `max_rows` | Rows drawn to find which pixels vary; `None` uses all |
| `random_state` | Seed of that sample |
| `max_seconds` | Limit of the estimated time of each of the four stages |

The function cannot verify that `X_train` holds the rows of `fit`. If you pass other rows, the constant features and the pixels that vary are not those of your training data.

The four stages are a probe that changes the features one at a time, the same probe on the exported PNG, the drawing of the TRAIN rows and a check of whether an image depends on the other rows of the batch. The images are drawn in memory: nothing is written to disk and the encoder does not change.

## 3. Save the report

```python
report.save("wine.html")                         # one file, figures inside
report.save("wine.md")                           # figures in wine_files/
report.save("wine.pdf")                          # A4 pages
report.save("wine_basic.pdf", detail="basic")    # the essentials
```

You can add up to eight synthetic images:

```python
report.save("wine.html", images=encoder.transform_to_arrays(X_train.head(4)))
```

| | Full (`detail="full"`, default) | Basic (`detail="basic"`) |
| :--- | :--- | :--- |
| Purpose | Understand the images in depth | Check quickly or share the result |
| Figures | All | What each pixel holds |
| Problems | What happens, why, how to fix it and what has been published | What happens and what to do |
| Length in this example | 9 pages | 3 pages |

{% assign t29_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-29-full-vs-basic.jpeg" | first %}
{% if t29_fig2 %}
![A long report and a short report side by side](/images/Blog/2027-01-14-29-full-vs-basic.jpeg)

*(Figure 2. Conceptual illustration. Both versions come from the same analysis.)*
{% endif %}

This is the full HTML report of the example, exactly as `report.save` writes it, with four synthetic images added. Scroll inside the frame to read it.

<iframe src="/assets/reports/morphology/TINTO.html" title="Full morphology report of TINTO on the wine data" loading="lazy" style="width: 100%; height: 640px; border: 1px solid #dbe3ee; border-radius: 12px; background: #fff;"></iframe>

[Open the report in a new tab](/assets/reports/morphology/TINTO.html) · [Full report (PDF)](/assets/reports/morphology/TINTO-full.pdf) · [Basic report (PDF)](/assets/reports/morphology/TINTO-basic.pdf)

The report is written in English. It keeps no rows and no synthetic images, but it does keep averages and the smallest and largest native values. Without a transformer, these can be values of your data: **check this before sharing a report of sensitive data.**

## 4. What each pixel holds

```python
report.plot_pixels()
```

{% assign t29_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-29-pixel-map.png" | first %}
{% if t29_fig3 %}
![Map of the pixels used by the 13 features of the wine data](/images/Blog/2027-01-14-29-pixel-map.png)

*(Figure 3. Output of the companion notebook. Each occupied pixel and the feature that it holds, with TINTO and the default options.)*
{% endif %}

**Reading the figure.** The map is cropped to the occupied region (rows 1 to 17, columns 3 to 16, counted from 0), and the numbers are the positions of the features in the order of `fit`. No two occupied pixels share a side; this is why the summary says that it cannot measure whether neighboring pixels are alike.

`report.pixel_map()` gives the same content as a DataFrame, to draw it with any library.

## 5. Which pixels change

```python
report.plot_average()
```

{% assign t29_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-14-29-average.png" | first %}
{% if t29_fig4 %}
![Average synthetic image of TRAIN and standard deviation of each pixel](/images/Blog/2027-01-14-29-average.png)

*(Figure 4. Output of the companion notebook. On the left, the average image; on the right, the standard deviation. A pixel that hardly changes carries little information to separate rows.)*
{% endif %}

**Reading the figure.** A bright pixel in the average is not necessarily the one that changes most. The pixel of `ash` (row 11, column 6) has the highest average, about 0.54, and the smallest standard deviation, about 0.14. The pixel of `flavanoids` (row 2, column 9) has a similar average and the largest deviation, about 0.28. These are spreads of scaled values between TRAIN rows: they do not say which feature separates the classes.

## 6. Domains, features per pixel and states

```python
report.plot()
```

{% assign t29_fig5 = site.static_files | where: "path", "/images/Blog/2027-01-14-29-domains.png" | first %}
{% if t29_fig5 %}
![Panels with the pixel domains, the number of features per pixel and the state of each feature](/images/Blog/2027-01-14-29-domains.png)

*(Figure 5. Output of the companion notebook. The three panels of `plot()`. The next article explains each one.)*
{% endif %}

With the default options, the 13 features reach the image, each on its own pixel, and they use 13 of the 400 pixels.

The legend of the first panel gives the same in percentages: 3.2% of the pixels change between rows and 96.8% are background. No pixel is changed by more than one feature.

## 7. The notes

```python
report.good_practices()[["section", "title"]]
```

Each note appears only if its condition holds in your report. The section says how to treat it: `problem` should be looked at before training, `worth_knowing` is information and `always` applies to every project. The notes of this example are:

| Id | Section | Title |
| :--- | :--- | :--- |
| BP2 | `problem` | The PNG changes the meaning of the gray levels |
| BP4 | `worth_knowing` | The features are spread out in separate groups |
| BP5 | `worth_knowing` | Most of the synthetic image is empty |
| BP6 | `worth_knowing` | The layout can change between fits |
| BP11 | `worth_knowing` | Flips and rotations move the features |
| BP10 | `always` | Keep TRAIN, validation and TEST apart |

There is one problem: the gray levels of the PNG files are scaled image by image. The absence of BP1 means that no feature was found lost or sharing a pixel.

## 8. Image sizes that are worth comparing

```python
report.canvas_sizes()
```

It counts pixels only: the current size, the smallest square, the most compact rectangle and, in some methods, a square with room to spare. It fits nothing and changes no default.

| `canvas` | `image_size` | Pixels | Items | Spare pixels |
| :--- | :--- | ---: | ---: | ---: |
| current | (20, 20) | 400 | 13 | 387 |
| square | (4, 4) | 16 | 13 | 3 |
| compact | (3, 5) | 15 | 13 | 2 |
| room | (6, 6) | 36 | 13 | 23 |

These are candidates to compare, not recommendations: a size that holds 13 features says nothing about which one a model will learn best from.

## 9. How to use it in a project

1. Fit on TRAIN and read the summary.
2. Generate the basic report of the configuration that you will train.
3. Resolve every `problem`, or write down why you accept it.
4. Keep the full report with the encoder and the model.

## 10. Conclusions

`analyze_morphology` describes what a fitted encoder does with each feature and each pixel. It takes one line, and it can show a lost feature before any training. Its statements refer to the synthetic images: the comparison between configurations still needs validation data.

## 11. Exercises

1. Why does `analyze_morphology` not need the labels?
2. Your report was computed with `X_train`, but the encoder was fitted on another split. Which parts of the report would you no longer trust?
3. You must share a report of clinical data. Which parts would you check first?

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

The next article, **How to Read the Morphology Report**, explains each measure and its limits.

{% include blog-footer.html %}
