---
layout: single
published: true
mathjax: true
title: "Loading Synthetic Images for Training: Layouts, Memory and Label Alignment"
date: 2027-02-25
last_modified_at: 2027-02-25
permalink: /blog/2027/02/22-tintolib-loading-images/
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
  - "PyTorch Dataset"
  - "Data loading"
  - "Memory"
  - "Label alignment"
  - "Channels-first layout"
  - "Pretrained networks"
description: "Load TINTOlib images for training: explicit layouts, channels, memory limits, label alignment through the CSV file and a lazy PyTorch Dataset."
excerpt: "Learn to load synthetic images with the right layout, keep them aligned with their labels and control the memory."
image: /images/Blog/2027-02-25-22-tintolib-loading-images.jpeg
header:
  teaser: /images/Blog/2027-02-25-22-tintolib-loading-images.jpeg
post_number: 22
short_title: "Loading synthetic images for training"
series: workflow
topics:
  - "Deep and hybrid models"
  - "PNG, NPY and scales"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Data Loading · PyTorch</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Loading Images for Training</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Turn the files of an encoder into NCHW tensors, keep every image with its label and estimate the memory you need.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">load_image</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">load_images</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">NCHW</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">PyTorch</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-02-25-22-tintolib-loading-images.jpeg" alt="Conceptual illustration of image files paired with their labels and stacked into a batch" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate to advanced. You need basic PyTorch: tensors, `Dataset` and `DataLoader`.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-02-25-22-tintolib-loading-images.ipynb).

> **Evidence status.** The cover and Figures 1 and 4 are conceptual illustrations. Figures 2 and 3 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 20](/blog/2027/02/20-tintolib-png-npy-conversion/) converted files and [Tutorial 21](/blog/2027/02/21-tintolib-raster-scale/) scaled rasters. Here the files become batches for a network.

## Video overview

{% assign t22_video = site.static_files | where: "path", "/video/Blog/2027-02-25-22-tintolib-loading-images.mp4" | first %}
{% if t22_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-02-25-22-tintolib-loading-images.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-02-25-22-tintolib-loading-images.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-02-25-22-tintolib-loading-images.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to load PNG and NPY files with an explicit layout, pair every image with its label, estimate the memory of a batch and write a lazy PyTorch `Dataset`.

## 1. What the encoder leaves on disk

For a classification problem:

```text
output/train/
    classification.csv      # images, values, and the original features
    00/000003.npy           # class 0, row 3
    01/000000.npy           # class 1, row 0
```

The file number is the position of the row in the frame, and the folder is the class. The CSV file lists the routes **in the order of the rows**, with the target in the column `values`.

## 2. Pair through the CSV, not through the folders

```python
table = pd.read_csv("output/train/classification.csv")
paths = [f"output/train/{route}" for route in table["images"]]
labels = table["values"].to_numpy()
```

A listing of the folders sorted by name groups all the files of class 0 before those of class 1. If you join that list with the labels of your original frame, images and labels no longer correspond, and nothing raises an error. In the companion notebook, that join gives 6 wrong labels out of 16.

{% assign t22_fig1 = site.static_files | where: "path", "/images/Blog/2027-02-25-22-label-alignment.jpeg" | first %}
{% if t22_fig1 %}
![The CSV file keeps each image with its label, while a sorted folder listing does not follow the row order](/images/Blog/2027-02-25-22-label-alignment.jpeg)

*(Figure 1. Conceptual illustration. The CSV route follows the rows of the table. A sorted listing follows the folder names.)*
{% endif %}

## 3. Loading one image

```python
from TINTOlib.utils.image_io import load_image

image = load_image(paths[0], output_layout="CHW", dtype=np.float32)   # (1, H, W)
```

Nothing is done unless you ask:

| Argument | Effect |
| :--- | :--- |
| `output_layout` | `"HW"`, `"HWC"` or `"CHW"` |
| `channels=3` | Repeats a single channel three times |
| `divisor=255` | Divides the pixels; it is never applied on its own |
| `dtype` | `float32`, `float64` or `uint8` |
| `drop_opaque_alpha` | Removes a fourth channel that is 255 everywhere |
| `padding` | Adds zeros at the bottom and on the right |
| `value_range` | Raises an error if a value is outside; it does not clip |

For the native RGBA PNG of TINTO:

```python
load_image(path, output_layout="CHW", drop_opaque_alpha=True, divisor=255)   # (3, H, W)
```

Remember from [Tutorial 19](/blog/2027/02/19-tintolib-png-fixed-scale/) that this PNG is a drawing with its own scale. If the values matter, load NPY files.

## 4. Loading a batch

```python
from TINTOlib.utils.image_io import load_images

batch = load_images(paths, output_layout="CHW", dtype=np.float32)     # (N, 1, H, W)
```

The order of the batch is the order of `paths`. All images must have the same shape and type.

{% assign t22_fig2 = site.static_files | where: "path", "/images/Blog/2027-02-25-22-paired-batch.png" | first %}
{% if t22_fig2 %}
![The first images of a validation batch with their class and source row](/images/Blog/2027-02-25-22-paired-batch.png)

*(Figure 2. Output of the companion notebook. Eight images of the batch, each with the class and the identifier of its row, taken from the CSV file.)*
{% endif %}

## 5. How much memory?

A batch needs

$$
\text{bytes} = N \times C \times H \times W \times \text{bytes per value}.
$$

For 100,000 images of $3 \times 224 \times 224$ in `float32` this is about 56 GiB. `load_images` has a limit, `max_batch_bytes`, of 2 GiB by default. It reads the first image, computes the total and stops before reading the rest if it does not fit.

{% assign t22_fig3 = site.static_files | where: "path", "/images/Blog/2027-02-25-22-batch-memory.png" | first %}
{% if t22_fig3 %}
![Memory needed by a batch as a function of the number of images](/images/Blog/2027-02-25-22-batch-memory.png)

*(Figure 3. Output of the companion notebook. Memory grows linearly with the number of images. The dashed line is the default limit of 2 GiB.)*
{% endif %}

Raising the limit does not create memory. For large datasets, load one batch at a time.

## 6. A lazy PyTorch `Dataset`

This class is **your code**: TINTOlib does not include it and does not depend on PyTorch.

```python
import torch
from torch.utils.data import Dataset, DataLoader

class RasterDataset(Dataset):
    def __init__(self, root, table):
        self.paths = [f"{root}/{route}" for route in table["images"]]
        self.labels = table["values"].to_numpy().astype("int64")

    def __len__(self):
        return len(self.paths)

    def __getitem__(self, i):
        image = load_image(self.paths[i], output_layout="CHW", dtype=np.float32)
        return torch.from_numpy(image), torch.tensor(self.labels[i])

loader = DataLoader(RasterDataset("output/train", table), batch_size=32, shuffle=True)
```

Each image is read when it is needed. `shuffle=True` is safe, because the path and the label of an index travel together.

{% assign t22_fig4 = site.static_files | where: "path", "/images/Blog/2027-02-25-22-lazy-loading.jpeg" | first %}
{% if t22_fig4 %}
![A Dataset reads only the files of the current batch](/images/Blog/2027-02-25-22-lazy-loading.jpeg)

*(Figure 4. Conceptual illustration. The files stay on disk and only those of the current batch are in memory.)*
{% endif %}

## 7. The layout that a network expects

PyTorch convolutions take `(N, C, H, W)`. TensorFlow and Keras usually take `(N, H, W, C)`, which you obtain with `output_layout="HWC"`. Do not use `reshape` to move channels: it changes the meaning of the positions. Ask the loader for the layout.

## 8. Small images and pretrained networks

A canvas of 3 × 3 pixels is valid for a small network. A network pretrained on photographs expects other sizes and three channels. You can choose a larger canvas with `image_size`, or replicate its pixels with `zoom` ([Tutorial 16](/blog/2027/01/16-tintolib-image-size/)), repeat the channel with `channels=3` and apply the normalization of the pretrained model in your own code. These steps are part of the experiment and must be reported.

## 9. Checklist

1. Take routes and labels from the same CSV file.
2. State `output_layout` and `dtype`.
3. Check that one loaded image matches its row.
4. Estimate the memory before loading everything.
5. Keep TRAIN, VALIDATION and TEST in separate folders.
6. Apply the same loading steps to the three splits and in production.

## 10. Conclusions

Loading is part of the method. An explicit layout, a route and a label from the same row, and a known memory cost avoid errors that are silent in the training curves. This tutorial checks shapes and correspondence; it does not train or compare models.

## 11. Exercises

1. How much memory do 60,000 images of 1 × 28 × 28 need in `float32`? And in `uint8`?
2. Your folder listing gives a good accuracy on TRAIN and a random one on VALIDATION. How can you find out whether the labels are misaligned?
3. Extend the `Dataset` so that it applies a saved `RasterScale`.
4. Write the equivalent loading code for Keras with layout `HWC`.

## 12. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [load_image and load_images](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/image_io.py), [files written by the encoders](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/abstractImageMethod.py) and [image export guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/image_io.md).
- **Blogs & Tutorials**: https://www.manuelcastillo.eu/blog/
- **TINTOlib Official Documentation (latest).**
  - [English documentation](https://tintolib.readthedocs.io/en/latest/)
  - [Spanish documentation](https://tintolib.readthedocs.io/es/latest/)

### Methods cited in this tutorial

- Castillo-Cara, M., Talla-Chumpitaz, R., García-Castro, R., & Orozco-Barbosa, L. (2023). TINTO: Converting Tidy Data into Image for Classification with 2-Dimensional Convolutional Neural Networks. *SoftwareX, 22*, 101391. [DOI: 10.1016/j.softx.2023.101391](https://doi.org/10.1016/j.softx.2023.101391).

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

The next article looks at the fitted state of an encoder: where each feature is and how to ask for it.

{% include blog-footer.html %}
