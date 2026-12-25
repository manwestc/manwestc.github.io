---
layout: single
published: true
mathjax: true
title: "Choosing the Image Size in TINTOlib: Fixed, Square and Compact Canvases"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/16-tintolib-image-size/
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
  - "Vision Transformers"
tags:
  - "image_size"
  - "Squared canvas"
  - "zoom"
  - "Empty pixels"
  - "CNN"
  - "Vision Transformer patches"
description: "Learn how image_size, squared, auto and zoom define the canvas of a synthetic image in TINTOlib, and how to prepare it for CNNs and Vision Transformers."
excerpt: "Learn to choose the canvas of a synthetic image, count its empty pixels and align its cells with the patches of a Vision Transformer."
image: /images/Blog/2027-01-14-16-tintolib-image-size.jpeg
header:
  teaser: /images/Blog/2027-01-14-16-tintolib-image-size.jpeg
post_number: 16
short_title: "Choosing the image size"
series: canvas
topics:
  - "Image size and layout"
  - "Deep and hybrid models"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Image Size · Vision Models</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Choosing the Image Size</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Choose the height and width of a synthetic image, reduce empty pixels and match the input of CNNs and Vision Transformers.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">image_size</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">squared</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">auto</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">zoom</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-16-tintolib-image-size.jpeg" alt="Conceptual illustration of the same features on a square and on a compact canvas" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need basic Python and a general idea of convolutional networks.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-16-tintolib-image-size.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2 and 4 are outputs of the companion notebook, which uses seed 42 and small synthetic tables. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 15](/blog/2027/01/15-tintolib-1-4-3-migration/) explained how to migrate to version 1.4.3, where the earlier size parameters became `image_size`. Here we look at how to choose its value.

## Video overview

{% assign t16_video = site.static_files | where: "path", "/video/Blog/2027-01-14-16-tintolib-image-size.mp4" | first %}
{% if t16_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-16-tintolib-image-size.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-16-tintolib-image-size.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-16-tintolib-image-size.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to choose the canvas of a synthetic image, predict the result of `"squared"` and `"auto"`, count the pixels that hold no feature, distinguish `image_size` from `zoom`, and prepare an image whose cells match the patches of a Vision Transformer.

## 1. The size is part of the representation

In a photograph, the size is the resolution of something that already exists. In a synthetic image there is no original picture. The size decides how many positions are available, how far apart two features can be and how many pixels stay empty. A change of size can therefore change the layout, not only the detail.

Three questions help to choose it:

1. How many elements need a pixel? They are features in most encoders and clusters in Clusters.
2. How much empty space do you accept?
3. What input does the vision model expect?

## 2. The `image_size` parameter

Since version 1.4.3 all the encoders with a configurable canvas use the same parameter, `image_size`, always as `(height, width)` before `zoom`:

```python
TINTO(problem="regression", image_size=(20, 20))
IGTD(problem="regression", image_size=(5, 8))
```

| Encoder | Default canvas | `"squared"` and `"auto"` |
| :--- | :--- | :---: |
| TINTO, DeepInsight, Fotomics | 20 × 20 | No |
| IGTD, REFINED | `"squared"`, from the number of features | Yes |
| Clusters | `"squared"`, from the number of clusters | Yes |
| FeatureWrap | 8 × 8 | No |
| SuperTML | 224 × 224 | No |
| BIE, BarGraph, DistanceMatrix, Combination | Set by the data | They do not have `image_size` |

The last row has no parameter because the method fixes the size. A BIE image, for example, has one row per feature and one column per bit. In Clusters with the `kde` algorithm there is one pixel per feature.

## 3. Square or compact

IGTD, REFINED and Clusters put one element in each pixel, so TINTOlib can calculate the canvas from the data.

**`"squared"`** is the smallest square where the elements fit. For *n* elements its side is

$$
s = \lceil \sqrt{n} \rceil .
$$

**`"auto"`** is the canvas with the smallest area among those that satisfy

$$
h \, w \ge n, \qquad h \le w \le 2h .
$$

If two canvases have the same area, the one closest to a square is used. The limit on the width avoids very long images, where most neighbors would be on the same row.

| Elements | `"squared"` | Empty | `"auto"` | Empty |
| ---: | :---: | ---: | :---: | ---: |
| 6 | 3 × 3 | 3 | 2 × 3 | 0 |
| 10 | 4 × 4 | 6 | 3 × 4 | 2 |
| 17 | 5 × 5 | 8 | 3 × 6 | 1 |
| 30 | 6 × 6 | 6 | 5 × 6 | 0 |
| 40 | 7 × 7 | 9 | 5 × 8 | 0 |
| 50 | 8 × 8 | 14 | 5 × 10 | 0 |

Both rules use only geometry. `"auto"` reduces empty pixels, but it does not look for the best layout or the best model. The notebook writes the two rules again from their definition and checks that fitted IGTD encoders with 6, 10, 30 and 40 features give the same canvases.

{% assign t16_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-16-canvas-options.jpeg" | first %}
{% if t16_fig1 %}
![The same features on square, compact and fixed canvases](/images/Blog/2027-01-14-16-canvas-options.jpeg)

*(Figure 1. Conceptual comparison. The number of features does not change; the number of empty pixels does.)*
{% endif %}

## 4. Why empty pixels matter

An empty pixel has a value, and the network receives it. In TINTO an empty pixel is 0 in the native raster, which is also the value of a feature at its TRAIN minimum. In IGTD an empty pixel is 255, which is also the value of a feature at the TRAIN minimum, because IGTD inverts the scale. **The value alone does not tell you whether a pixel is empty.** Use the coordinates:

```python
encoder = IGTD(problem="unsupervised", image_size="squared", format="npy", random_seed=42)
encoder.fit(train)

statistics = encoder.layout_statistics_
print(statistics["n_unanchored_pixels"])      # pixels without a feature
print(encoder.coordinates_[["feature", "row", "column"]])
```

Empty pixels are not always bad. In TINTO, DeepInsight and Fotomics the distance between features is part of the representation, and a canvas without free space would lose it. In IGTD the features fill consecutive cells, so the empty ones are padding at the end.

{% assign t16_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-16-squared-auto.png" | first %}
{% if t16_fig2 %}
![IGTD image of 40 features on a 7 by 7 and on a 5 by 8 canvas](/images/Blog/2027-01-14-16-squared-auto.png)

*(Figure 2. Output of the companion notebook. The same validation row with 40 features. Crosses mark the pixels without a feature.)*
{% endif %}

## 5. Choosing a fixed size

For TINTO, DeepInsight and Fotomics you choose the canvas. Some guidelines:

- **Capacity.** You need at least as many pixels as features if you want each one to have its own. With 500 features, a 20 × 20 canvas is not enough.
- **Separation.** A larger canvas separates close features, but leaves more of the image empty.
- **Cost.** Relocation in TINTO needs a table of about 8 bytes × features × pixels. With 2000 features and 224 × 224 pixels that is about 800 MB. A smaller canvas with `zoom` avoids it.
- **Shape.** Rectangles are valid. The first axis of the projection uses the height and the second one the width.

```python
encoder = TINTO(problem="unsupervised", image_size=(10, 40), format="npy", random_seed=42)
encoder.fit(train)
print(encoder.spatial_metadata_["logical_shape"])    # (10, 40)
print(encoder.pixels)                                # None: the canvas is not square
```

The attribute `pixels` holds the side of a square canvas and `None` in a rectangle. Read the shape from `spatial_metadata_`, which works in both cases.

There is no best size for every dataset. If you compare several, treat the size as a hyperparameter: choose it with validation data and never with TEST.

## 6. `image_size` is not `zoom`

`image_size` sets the number of cells of the layout. `zoom` repeats each cell when the image is written:

| | `image_size` | `zoom` |
| :--- | :--- | :--- |
| Decided in | `fit` | Export |
| Changes the layout | Yes | No |
| Adds positions for features | Yes | No |
| Typical use | Capacity and separation | Input size of the model |

With `image_size="auto"`, 40 features and `zoom=16`, the layout has 5 × 8 cells and the image 80 × 128 pixels. Each cell is a constant block of 16 × 16. The notebook checks that the large image is exactly the small one with every cell repeated.

{% assign t16_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-16-zoom-and-patches.jpeg" | first %}
{% if t16_fig3 %}
![From features to cells, enlarged cells and patches](/images/Blog/2027-01-14-16-zoom-and-patches.jpeg)

*(Figure 3. Conceptual workflow. image_size defines the cells, zoom enlarges them and the patch size of the model should match one cell or a whole number of cells.)*
{% endif %}

Enlarging with `zoom` is better than using the resize function of a deep learning library with its usual interpolation, which mixes the values of neighboring features. If you must resize later, use nearest-neighbor interpolation and a whole factor.

## 7. Inputs for CNNs

A convolutional network with global or adaptive pooling before the classifier accepts images of different sizes, including rectangles. Check two points:

- **Downsampling.** Each pooling layer or stride of 2 halves the image. A 5 × 8 image does not survive five of them. Use fewer reductions, or enlarge the image with `zoom`.
- **Kernel and zoom.** If `zoom=16`, a 3 × 3 kernel in the first layer sees mostly one feature. With `zoom=1` it sees up to nine cells. The two inputs contain the same data but do not suit the same architecture.

## 8. Inputs for Vision Transformers

A Vision Transformer divides the image into patches of a fixed size, usually 16 × 16, and turns each one into a token. If `zoom` equals the patch size, each patch covers exactly one cell:

```python
encoder = IGTD(problem="unsupervised", image_size="auto", zoom=16, format="npy", random_seed=42)
```

With 40 features this gives an 80 × 128 image and 40 patches, one per feature. The correspondence makes the attention maps easier to read, because a token has a name. It does not imply a better model.

{% assign t16_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-14-16-vit-patches.png" | first %}
{% if t16_fig4 %}
![An 80 by 128 IGTD image divided into 40 patches with one feature each](/images/Blog/2027-01-14-16-vit-patches.png)

*(Figure 4. Output of the companion notebook. With zoom equal to the patch size, each patch holds one feature.)*
{% endif %}

Pretrained models often expect 224 × 224 images, which means 14 × 14 patches of 16 pixels. You can reproduce that grid with `image_size=(14, 14)` and `zoom=16`. The 40 features then use 40 of the 196 patches and 156 are empty. The alternatives are a model that accepts other sizes, with interpolated position embeddings, or a smaller patch.

Remember also the channels. NPY files from IGTD or TINTO have shape `(height, width)`, while pretrained models expect three channels. [Tutorial 14](/blog/2026/12/14-tintolib-pixel-values-precision/) explains the difference between repeating a channel and applying a colormap.

## 9. When the size is decided

`"squared"` and `"auto"` are resolved in `fit`, with the number of features of TRAIN. `transform` never changes the canvas. If you fit the same encoder again with another number of features, TINTOlib calculates it again.

This has a practical consequence. If you select features inside each cross-validation fold and the number changes, the canvas can change too. Set an explicit size if the model needs a constant input.

## 10. Common errors

| Call | Result |
| :--- | :--- |
| `IGTD(image_size=8)` | `TypeError`: the size needs height and width; write `(8, 8)` |
| `TINTO(image_size="auto")` | `ValueError`: TINTO needs a fixed size |
| `IGTD(image_size=(4, 4))` with 40 features | `ValueError` in `fit`: 16 pixels are not enough |
| `TINTO(pixels=20, image_size=(20, 20))` | `ValueError`: do not mix the old and the new parameter |
| `image_size=(5, 8)` read as width × height | No error, but the image is 5 rows by 8 columns |

TINTO, DeepInsight and Fotomics behave differently when there are more features than pixels. If you do not set `relocate`, they fit without an error and several features share a pixel. The [next tutorial](/blog/2027/01/17-tintolib-feature-relocation/) covers that case.

## 11. How to decide

1. **IGTD, REFINED or Clusters with your own CNN:** start with the default, `"squared"`. Try `"auto"` if there are many empty pixels and your model accepts rectangles.
2. **IGTD with a Vision Transformer:** use `"auto"` and `zoom` equal to the patch size.
3. **TINTO, DeepInsight or Fotomics:** start with 20 × 20. Increase it if there are more than a few hundred features or the features are too close.
4. **Pretrained model with a fixed input:** choose a canvas that divides the input exactly and complete the size with `zoom`.
5. **In all cases:** write the size in the code and check `layout_statistics_`.

## 12. Conclusions

`image_size` defines how many positions a synthetic image has. `"squared"` is simple and works with any vision model. `"auto"` reduces empty pixels with a rectangle that is never more than twice as wide as it is high. `zoom` enlarges the result without changing it. When each cell matches one patch, a Vision Transformer receives one feature per token. None of these choices guarantees a better model, so compare them with validation data.

## 13. Exercises

1. Calculate by hand the `"squared"` and `"auto"` canvases for 12, 21 and 72 features. Check them with the functions of the notebook.
2. Why does `"auto"` not choose 1 × 40 for 40 features, if it leaves no empty pixels?
3. You have 100 features and a Vision Transformer with 32 × 32 patches. Choose `image_size` and `zoom` so that each feature has one patch. How large is the image?
4. In an IGTD raster you find a pixel with value 255. Describe two possible causes and how to tell them apart.
5. Design a comparison between a 10 × 10 and a 40 × 40 TINTO canvas for a CNN. What must stay the same, and which data can you use to choose?

## 14. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [size rules](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/image_size.py), [IGTD](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/igtd.py), [TINTO](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/tinto.py) and [migration guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/MIGRATION_1.4.3.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).
- Zhu, Y., Brettin, T., Xia, F., Partin, A., Shukla, M., Yoo, H., Evrard, Y. A., Doroshow, J. H., & Stevens, R. L. (2021). Converting tabular data into images for deep learning with convolutional neural networks. *Scientific Reports, 11*, 11325. [DOI: 10.1038/s41598-021-90923-y](https://doi.org/10.1038/s41598-021-90923-y).
- Sharma, A., Vans, E., Shigemizu, D., Boroevich, K. A., & Tsunoda, T. (2019). DeepInsight: A methodology to transform a non-image data to an image for convolution neural network architecture. *Scientific Reports, 9*, 11399. [DOI: 10.1038/s41598-019-47765-6](https://doi.org/10.1038/s41598-019-47765-6).
- Dosovitskiy, A., et al. (2021). An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. *International Conference on Learning Representations*. [arXiv: 2010.11929](https://arxiv.org/abs/2010.11929).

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

The next article, **When Two Features Share a Pixel**, explains what happens when the projection places several features on the same position and how relocation gives each one its own pixel.

{% include blog-footer.html %}
