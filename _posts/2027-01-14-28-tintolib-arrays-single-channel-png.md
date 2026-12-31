---
layout: single
published: true
mathjax: true
title: "Synthetic Images in Memory and Single-Channel PNG with TINTOlib"
date: 2027-01-14
last_modified_at: 2027-01-14
permalink: /blog/2027/01/28-tintolib-arrays-single-channel-png/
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
  - "transform_to_arrays"
  - "NumPy"
  - "PNG"
  - "Single channel"
  - "PyTorch"
  - "Memory"
description: "Use transform_to_arrays to obtain synthetic images without files, and png_channels and gray_from_rgba to work with single-channel PNG."
excerpt: "Learn the two representations of transform_to_arrays and when a gray PNG can hold one channel."
image: /images/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.jpeg
header:
  teaser: /images/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.jpeg
post_number: 28
short_title: "Images in memory and gray PNG"
series: files
topics:
  - "PNG, NPY and scales"
  - "Morphology diagnosis"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.5.0 · Arrays · PNG · PyTorch</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Images in Memory</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Get the synthetic images in one NumPy array, feed a data loader and store gray PNG files with a single channel.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">transform_to_arrays</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">representation</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">png_channels</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">gray_from_rgba</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.jpeg" alt="Conceptual illustration of synthetic images going from tabular data to an array in memory" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need NumPy, basic PyTorch and the tutorials on native export and pixel values.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-01-14-28-tintolib-arrays-single-channel-png.ipynb).

> **Evidence status.** The cover and Figures 1 and 3 are conceptual illustrations. Figures 2 and 4 are outputs of the companion notebook, which uses the wine data set of scikit-learn with seed 42. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance. Printed values were obtained on macOS (Apple silicon) and can differ with other versions of the libraries.

---

> **Series note.** This article continues the articles on files and pixel values. [Tutorial 27](/blog/2027/01/27-tintolib-1-5-0-whats-new/) gives the overview of version 1.5.0, which adds the two tools explained here.

## Video overview

{% assign t28_video = site.static_files | where: "path", "/video/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.mp4" | first %}
{% if t28_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-01-14-28-tintolib-arrays-single-channel-png.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to choose between the native and the exported representation, generate synthetic images without files, connect them to a PyTorch data loader and use single-channel PNG files without losing information.

## 1. From files to arrays

Until 1.4.3, using synthetic images meant writing a folder and reading it back. That is still the right option when the data do not fit in memory or when you want an auditable set of files. For small and medium data sets, `transform_to_arrays` removes the round trip:

```python
encoder.fit(train)                                   # learns from TRAIN only
train_images = encoder.transform_to_arrays(X_train)
validation_images = encoder.transform_to_arrays(X_validation)
```

The method receives **only the feature columns** of `fit`, without the target, with the same names and order. Image `i` corresponds to row `i`. It writes nothing and it does not fit anything, so calling it on validation data does not leak information into the encoder.

{% assign t28_fig1 = site.static_files | where: "path", "/images/Blog/2027-01-14-28-memory-vs-disk.jpeg" | first %}
{% if t28_fig1 %}
![Two paths from a fitted encoder: files on disk and an array in memory](/images/Blog/2027-01-14-28-memory-vs-disk.jpeg)

*(Figure 1. Conceptual illustration. Both paths draw the same synthetic images.)*
{% endif %}

## 2. The signature

```python
transform_to_arrays(X, *, representation="native", max_batch_bytes=2 * 1024 ** 3)
```

| `representation` | Values, type and shape of | Depends on |
| :--- | :--- | :--- |
| `"native"` | The NPY file of the same configuration | The data and the layout |
| `"exported"` | What `load_image` reads from the PNG file | Also `cmap`, `png_clip`, `png_channels` and `zoom` |

`"exported"` needs an encoder that can write PNG: with `format="npy"` it raises `ValueError`.

The native values are not gray levels. In an encoder that scales the features with a `MinMaxScaler` fitted on TRAIN, validation values can fall outside the range [0, 1]. Decide the normalization of your model from TRAIN and apply it unchanged to the other splits.

The notebook writes the NPY files and compares them with the array: same type and same values.

```text
(45, 5, 5) float64
In memory and on disk: identical
```

The 45 validation rows give one array of 45 images of 5 × 5 pixels in `float64`, equal to the files of the same configuration.

## 3. Rows and memory

To obtain only some images, pass those rows:

```python
encoder.transform_to_arrays(X_validation.iloc[[3, 10, 7]])
```

`max_batch_bytes` limits the size of the returned array. It is checked after drawing the first image and before reserving the batch. Some methods reserve memory of their own before that first image, so the limit is not a limit on the memory of the process.

With `max_batch_bytes=100`, the call stops and states the size that it needs:

```text
ValueError: Batch of 45 images of shape (5, 5) and dtype float64 needs 9000 bytes, above max_batch_bytes=100: at most 0 of these images fit. Raise max_batch_bytes (None disables the limit).
```

The figure of 9000 bytes is $45 \times 5 \times 5 \times 8$.

A batch of $n$ images of $H \times W$ pixels and $C$ channels in a type of $b$ bytes needs

$$
n \, H \, W \, C \, b \ \text{bytes}.
$$

For 100 000 images of 224 × 224 pixels in `float64` this is about 40 GB. Work by blocks, or write files and use a lazy loader, as in [Tutorial 22](/blog/2027/02/22-tintolib-loading-images/).

One configuration cannot be split in blocks: `TINTO` with `blur=True`, `submatrix=False` and `train_m=True` draws each image using the blur of the whole batch.

## 4. Differences with `transform`

- Infinite values in `X` always raise `ValueError`.
- A synthetic image with NaN or infinite values raises `ValueError`, while some methods would still write it to disk.
- A custom encoder needs `format="both"` support.

If you pass the whole DataFrame, target included, the message says so and shows the correction:

```text
ValueError: TINTO transform_to_arrays: X has columns that are not features of fit: 'cultivar'. 'cultivar' was the target column of fit. Pass only the feature columns, without the target; for example, X.drop(columns=['cultivar']).
```

{% assign t28_fig2 = site.static_files | where: "path", "/images/Blog/2027-01-14-28-in-memory.png" | first %}
{% if t28_fig2 %}
![Four synthetic images of 5 by 5 pixels generated in memory](/images/Blog/2027-01-14-28-in-memory.png)

*(Figure 2. Output of the companion notebook. Four validation rows with TINTO and `image_size=(5, 5)`, on one gray scale.)*
{% endif %}

**Reading the figure.** The four rows light the same 13 pixels, because the layout is fixed at `fit`; what changes from row to row is the intensity. The first and last columns are background in every image. In the second panel, one of the occupied pixels is almost black: a value close to the minimum seen in TRAIN is hard to tell from the background by eye.

## 5. A PyTorch data loader

```python
import numpy as np
import torch
from torch.utils.data import DataLoader, TensorDataset

tensor = torch.from_numpy(np.ascontiguousarray(images, dtype=np.float32)).unsqueeze(1)
labels = torch.from_numpy(validation["cultivar"].to_numpy().astype(np.int64))
loader = DataLoader(TensorDataset(tensor, labels), batch_size=16, shuffle=False)
```

The array of a one-channel encoder has shape `(n, H, W)`, so `unsqueeze(1)` adds the channel axis. A multichannel array has shape `(n, H, W, C)` and needs `permute(0, 3, 1, 2)`.

```text
(16, 1, 5, 5) torch.float32
```

This is the first batch of the loader: 16 images, one channel, 5 × 5 pixels.

## 6. PNG files with one channel

The gray PNG files of the encoders that draw with Matplotlib have four channels: three equal copies of the gray level and an opaque alpha. The new keyword-only parameter `png_channels=1` writes an 8-bit image in mode `L` with the same pixels as the R channel.

```python
TINTO(problem="classification", target="cultivar", cmap="gray", png_channels=1)
```

| | `png_channels=None` | `png_channels=1` |
| :--- | :--- | :--- |
| Mode of the PNG | RGBA | `L` |
| Shape when loaded | `(H, W, 4)` | `(H, W)` |
| Gray levels | | The same, pixel by pixel |
| NPY files | Unchanged | Unchanged |

It is available in `TINTO`, `IGTD`, `REFINED`, `DeepInsight`, `Fotomics`, `BIE` and `FeatureWrap`, and it needs a gray color map. The default of `TINTO` is gray. `REFINED` uses `viridis` by default, so pass `cmap="gray"`. It cannot be combined with `format="npy"`.

{% assign t28_fig3 = site.static_files | where: "path", "/images/Blog/2027-01-14-28-one-channel.jpeg" | first %}
{% if t28_fig3 %}
![An RGBA image with three equal channels and an opaque alpha reduced to one channel](/images/Blog/2027-01-14-28-one-channel.jpeg)

*(Figure 3. Conceptual illustration. No information is lost when R, G and B are equal and alpha is 255.)*
{% endif %}

If your pipeline opens images with `Image.open(path).convert("RGB")`, your model receives the same numbers from both kinds of file.

{% assign t28_fig4 = site.static_files | where: "path", "/images/Blog/2027-01-14-28-png-channels.png" | first %}
{% if t28_fig4 %}
![The R, G, B and alpha channels of a usual PNG and the single channel](/images/Blog/2027-01-14-28-png-channels.png)

*(Figure 4. Output of the companion notebook. One validation row. The first three panels and the last one are equal; alpha is 255 everywhere.)*
{% endif %}

**Reading the output.** The shapes and the size on disk of the 45 validation files were:

```text
RGBA: (45, 20, 20, 4) - one channel: (45, 20, 20)
Bytes on disk of the 45 files: {'RGBA': 12003, 'one channel': 5068}
```

The single-channel files take about 42% of the space of the RGBA files in this example. Do not carry that ratio over to other data: PNG is compressed, so it depends on the size and content of the images. The guaranteed saving is in the decoded array, which has one quarter of the values.

## 7. Reading old and new files together

`load_image` and `load_images` accept `gray_from_rgba=True`. It reduces an opaque gray RGBA image to one channel and leaves single-channel images as they are:

```python
from TINTOlib.utils.image_io import load_images

batch = load_images(paths_of_old_and_new_files, gray_from_rgba=True)   # (n, H, W)
```

A colored or transparent image raises `ValueError`. It never converts colors to gray by averaging.

## 8. Which path to choose

| Situation | Recommended path |
| :--- | :--- |
| Small data, fast iteration | `transform_to_arrays` |
| Data larger than memory | `transform` to NPY and a lazy loader |
| Exact values needed | NPY or `"native"` |
| Images that people must look at | PNG, with a documented scale |
| Pretrained model with three channels | Repeat the channel explicitly, at load time |

## 9. Conclusions

`transform_to_arrays` gives the same synthetic images as the files, without the files. `"native"` keeps the numbers of the layout and `"exported"` reproduces what a PNG would hold. A single-channel PNG stores the same gray levels as the usual file. None of these options changes what the model can learn by itself; they make the pipeline simpler and the representation explicit.

## 10. Exercises

1. Estimate the size of the native array of 50 000 rows with `image_size=(20, 20)` in `float64`. Does the default limit allow it?
2. Why should the target be removed before calling `transform_to_arrays`?
3. A colleague compares a model trained on `"native"` arrays with one trained on PNG files scaled per image. Which other difference, apart from the file format, does this comparison include?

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

To look inside the synthetic images that you have just generated, continue with [Your First Morphology Report](/blog/2027/01/29-tintolib-first-morphology-report/).

{% include blog-footer.html %}
