---
layout: single
published: true
mathjax: true
title: "Fit on TRAIN, Transform Everything: Leakage-Free Synthetic Images with TINTOlib"
date: 2027-01-28
last_modified_at: 2027-01-28
permalink: /blog/2027/01/18-tintolib-train-only-fitting/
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
  - "Data leakage"
  - "fit and transform"
  - "Cross-validation"
  - "Group split"
  - "IGTD"
  - "Persistence"
description: "Build synthetic images without data leakage in TINTOlib: fit on TRAIN, check that images do not depend on the batch and use a new encoder in every fold."
excerpt: "Learn what a TINTOlib encoder learns in fit, how to verify that transform does not depend on the batch and how to encode each cross-validation fold."
image: /images/Blog/2027-01-28-18-tintolib-train-only-fitting.jpeg
header:
  teaser: /images/Blog/2027-01-28-18-tintolib-train-only-fitting.jpeg
post_number: 18
short_title: "Fit on TRAIN, transform everything"
series: canvas
topics:
  - "Data leakage and reproducibility"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Data Leakage · Experimental Design</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Fit on TRAIN, Transform Everything</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Learn the scale, the layout and the encoding on TRAIN, then apply them unchanged to every other split.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">fit / transform</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">IGTD</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">FeatureWrap</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Cross-validation</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-28-18-tintolib-train-only-fitting.jpeg" alt="Conceptual illustration of an encoder fitted on TRAIN and applied unchanged to VALIDATION and TEST" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need to know the difference between training, validation and test data.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-28-18-tintolib-train-only-fitting.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2 and 4 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 16](/blog/2027/01/16-tintolib-image-size/) covered the canvas and [Tutorial 17](/blog/2027/01/17-tintolib-feature-relocation/) the position of the features. Both are learned from data, so we now look at which data an encoder may use.

## Video overview

{% assign t18_video = site.static_files | where: "path", "/video/Blog/2027-01-28-18-tintolib-train-only-fitting.mp4" | first %}
{% if t18_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-28-18-tintolib-train-only-fitting.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-28-18-tintolib-train-only-fitting.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-28-18-tintolib-train-only-fitting.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to say what each TINTOlib encoder learns in `fit`, use `transform` without leaking information between splits, test that an image does not depend on its batch, interpret values outside the TRAIN range, and encode the folds of a cross-validation correctly.

## 1. An encoder is part of the model

It is easy to see an encoder as a file converter: a table goes in and images come out. But most encoders learn from the data. They learn a scale, the similarity between features, their positions or the limits of the intensity. The encoder is therefore the first part of the model, and the rule is the same as for a network: **it can only learn from TRAIN**.

If the encoder sees VALIDATION or TEST before the evaluation, there is **data leakage**. The result can look better than it will be with new data. There is no error message, because the images look normal.

{% assign t18_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-28-18-train-only-workflow.jpeg" | first %}
{% if t18_fig1 %}
![The encoder learns on TRAIN and is applied to VALIDATION and TEST](/images/Blog/2027-01-28-18-train-only-workflow.jpeg)

*(Figure 1. Conceptual workflow. fit learns the state on TRAIN. transform applies the same state to every split.)*
{% endif %}

## 2. What each encoder learns

| Encoder | Learned in `fit` |
| :--- | :--- |
| All, with their default transformer | Scale of each feature |
| TINTO, DeepInsight, Fotomics | Position of each feature, with relocation when it is applied |
| IGTD | Position of each feature and the two limits of the intensity |
| REFINED | Position of each feature |
| Correlated BIE | Order of the features, from their correlation with the target |
| SuperTML with variable font | Importance of each feature, with a random forest trained on the target |
| Clusters | Scale, clusters and output limits |
| FeatureWrap | Intervals or categories of each column |
| BIE, BarGraph, DistanceMatrix, Combination | Only the scale of the transformer |

Correlated BIE and SuperTML with variable font deserve special care, because they use the **target**. Fitting them on all the rows would pass the labels of TEST to the images.

## 3. The correct pattern

```python
from sklearn.model_selection import train_test_split
from TINTOlib.igtd import IGTD

train, rest = train_test_split(data, test_size=0.4, random_state=42)
validation, test = train_test_split(rest, test_size=0.5, random_state=42)

encoder = IGTD(problem="regression", random_seed=42)
encoder.fit(train)

encoder.transform(train, "images/train")
encoder.transform(validation, "images/validation")
encoder.transform(test, "images/test")
```

There is one `fit` and three calls to `transform`. The last column of each frame is the target. `transform` needs it to write the class folders and the CSV file, and does not use it to draw the image.

These are the most common mistakes:

| Code | Problem |
| :--- | :--- |
| `encoder.fit(data)` before the split | The scale and the layout know every row |
| `encoder.fit_transform(validation, ...)` | VALIDATION has its own scale and layout |
| `MinMaxScaler().fit_transform(data)` before the split | The leakage happens before TINTOlib |
| A new encoder for each split | The same feature can be on a different pixel |

`fit_transform` is correct for TRAIN, where learning and drawing use the same rows.

## 4. The second fit: a mistake that is easy to miss

When `fit_transform` is applied to VALIDATION, the images are valid files with the right size, but they do not follow the same rules as those of TRAIN. The minimum and maximum of each feature change, and the positions can change too. A pixel that meant `signal` in TRAIN can mean `mixed` in VALIDATION.

A network trained on the first images would receive another representation. The evaluation then measures a mixture of the model and the mistake, and its result can be too high or too low.

{% assign t18_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-28-18-refit-error.png" | first %}
{% if t18_fig2 %}
![The same row encoded with the TRAIN state and after a second fit on VALIDATION](/images/Blog/2027-01-28-18-refit-error.png)

*(Figure 2. Output of the companion notebook. The same validation row. On the left, the encoder fitted on TRAIN. On the right, an encoder fitted on VALIDATION.)*
{% endif %}

## 5. An image must not depend on its neighbors

There is a second and less obvious form of leakage. If `transform` calculates something from the rows it receives, such as a minimum, the image of a sample changes with the batch. It would also mean that a prediction in production, where samples arrive one by one, uses different images from those of the experiment.

A simple test detects it. Transform the complete split, transform one row alone and compare:

```python
encoder.transform(validation, "check/all")
encoder.transform(validation.iloc[[0]], "check/one")
```

The first image of both folders must be the same. The notebook runs this test with TINTO, IGTD, DeepInsight, BIE and FeatureWrap on four rows.

Earlier versions did not always pass it. These cases were corrected:

| Encoder | Before | Now |
| :--- | :--- | :--- |
| IGTD | Intensity limits calculated in each `transform` | Learned in `fit`, since 1.4.2 |
| FeatureWrap | Intervals calculated in each `transform` | Learned in `fit`, since 1.4.3 |
| TINTO with `submatrix=False` and blur | Images started from a canvas drawn with the whole batch | Each image starts empty, since 1.4.3 |

The old behavior of TINTO is still available with `train_m=True`, only to reproduce earlier experiments. It is deprecated and emits a warning. The notebook measures the difference between both modes.

{% assign t18_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-28-18-batch-independence.jpeg" | first %}
{% if t18_fig3 %}
![A sample gives the same image alone and in a batch](/images/Blog/2027-01-28-18-batch-independence.jpeg)

*(Figure 3. Conceptual test. With a state learned on TRAIN, the image of a row does not change with the other rows.)*
{% endif %}

## 6. Values outside the TRAIN range

If the limits come from TRAIN, new data can exceed them. This is correct: the model must see that the value is unusual. What happens next depends on the encoder and the format.

**IGTD** learns two numbers, `lo` and `hi`, from the transformed TRAIN data. Every raster uses them:

$$
r(x) = 255 - 255 \, \frac{x - lo}{hi - lo} .
$$

```python
encoder.fit(train)
print(encoder.intensity_bounds_)     # (lo, hi), learned on TRAIN
```

A value above `hi` gives a negative number and a value below `lo` gives more than 255. The NPY file keeps them. The PNG file limits them to 0 and 255, because it stores eight bits per channel. The notebook builds an artificial row with every feature one complete range above the TRAIN maximum: the NPY contains −255 and the PNG contains 0.

**FeatureWrap** assigns such a value to the first or last interval, so its image is the same as that of the TRAIN limit. The excess is lost by design.

**TINTO, DeepInsight, Fotomics and REFINED** keep the value in the NPY file. In PNG, their default is to scale the colors of each image separately, so the same color can mean different values in two images. The parameter `png_clip` fixes the scale, and a later tutorial will explain it.

{% assign t18_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-28-18-fixed-scale.png" | first %}
{% if t18_fig4 %}
![IGTD arrays of a usual row and of a row outside the TRAIN range, in NPY and PNG](/images/Blog/2027-01-28-18-fixed-scale.png)

*(Figure 4. Output of the companion notebook. The NPY keeps values outside 0–255 and the PNG limits them. Differences of one unit between NPY and PNG come from the conversion to 8-bit integers.)*
{% endif %}

Do not solve this by fitting the encoder again with the new data. Count how many values are outside the range and decide whether the data have changed too much for the model.

## 7. The columns must be the same

A position belongs to a column. If the columns arrive in another order, the values go to the wrong pixels. Since version 1.4.3, `transform` compares the number, names and order of the columns with those of `fit`. If they differ, it raises `ValueError` before it writes any file.

If you know that the names are correct and only the order changed, reorder the frame:

```python
validation = validation[train.columns]
encoder.transform(validation, "images/validation")
```

A typical cause is a table with integer names that comes back from a CSV file with text names: `0` and `"0"` are different names. There is one exception: correlated BIE without a transformer accepts any order, because it orders the features by name.

## 8. Cross-validation

In cross-validation each fold has its own TRAIN, so each fold needs its own encoder:

```python
from sklearn.model_selection import KFold

for fold, (fit_rows, held_rows) in enumerate(KFold(5, shuffle=True, random_state=42).split(train)):
    encoder = IGTD(problem="regression", random_seed=42)      # new in every fold
    encoder.fit(train.iloc[fit_rows])
    encoder.transform(train.iloc[fit_rows], f"cv/{fold}/fit")
    encoder.transform(train.iloc[held_rows], f"cv/{fold}/held")
    # train and evaluate the model with these two folders
```

Generating the images once for all the folds is faster and is a frequent mistake: every encoder would have seen the held-out rows of its fold. If the cost is too high, reduce the number of folds or use a single validation split. Do not reuse the images.

The same applies to nested cross-validation and to hyperparameter search. When you change `image_size` or `relocate`, the encoder is fitted again on the TRAIN rows of that trial.

## 9. Groups and time

A random split is not always correct, and no encoder can repair it:

- **Groups.** If a patient, machine or place has several rows, put all of them in the same split, for example with `GroupKFold`.
- **Time series.** TRAIN must be earlier than VALIDATION, and VALIDATION earlier than TEST. Fit the encoder on the oldest block only.
- **Duplicates.** Look for repeated rows before the split.

## 10. Keep the encoder with the model

To classify a new sample you need the network and the fitted encoder:

```python
encoder.saveHyperparameters("model/igtd_train.pkl")

encoder = IGTD(problem="regression")
encoder.loadHyperparameters("model/igtd_train.pkl")
encoder.transform(new_samples, "images/new_samples")
```

The restored encoder gives the same images without another `fit`. Load pickle files only from sources you trust. FeatureWrap encoders saved with version 1.4.2 or earlier do not contain the TRAIN intervals and must be fitted again.

## 11. Checklist

1. Split the data before any scaling, selection or encoding.
2. Fit one encoder on TRAIN.
3. Use `transform` for all the splits, with the same columns.
4. Run the test of section 5 with the exact configuration of your study.
5. Count the values outside the TRAIN range.
6. Fit a new encoder in each fold and in each trial of the search.
7. Use TEST once, at the end.
8. Save the encoder with the model and record the version of TINTOlib.

TINTOlib checks the columns and fixes the state in `fit`. It cannot know which rows you gave it: points 1, 2, 6 and 7 depend on you.

## 12. Conclusions

A synthetic image contains information learned from data, so its encoder must follow the same rules as the rest of the model. One `fit` on TRAIN and one `transform` for each split are enough in most cases. Since version 1.4.3, with the default options, `transform` applies the learned state without using the other rows of the batch and rejects a table with different columns. The rest is experimental design: correct splits, one encoder per fold and a single use of TEST.

## 13. Exercises

1. Which encoders in the table of section 2 can leak the labels, and not only the features, if they are fitted on all the data?
2. A colleague scales the complete table with `StandardScaler` and then splits it. The encoder is fitted only on TRAIN with `transformer=None`. Is there leakage?
3. Calculate the IGTD value of a feature exactly in the middle of the TRAIN range, and that of another one half a range above the maximum. What does the PNG store in each case?
4. Write a test for your project that transforms a row alone and in a batch, and stops if the images differ.
5. You have data from 30 patients with 20 rows each. Design a five-fold cross-validation with TINTO images and a CNN. When is the encoder fitted, and with which rows?

## 14. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [common life cycle](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/abstractImageMethod.py), [IGTD](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/igtd.py), [FeatureWrap](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/featureWrap.py) and [migration guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/MIGRATION_1.4.3.md).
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

The next article will look at the scale of PNG files: what the default scaling of each encoder means and how `png_clip` and `clip_bars` give all the images the same scale.

{% include blog-footer.html %}
