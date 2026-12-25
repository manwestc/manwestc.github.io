---
layout: single
published: true
mathjax: true
title: "From PNG to NumPy and Back: What Each Conversion Keeps"
date: 2027-02-11
last_modified_at: 2027-02-11
permalink: /blog/2027/02/20-tintolib-png-npy-conversion/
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
  - "APIs"
tags:
  - "PNG to NPY"
  - "NPY to PNG"
  - "Quantization error"
  - "Round trip"
  - "Image layouts"
  - "Batch conversion"
description: "Convert between PNG and NPY with TINTOlib: exact pixel round trips, eight-bit quantization error, layouts, metadata and batch conversion."
excerpt: "Learn which conversions between PNG and NumPy are exact, which are approximate and which TINTOlib rejects."
image: /images/Blog/2027-02-11-20-tintolib-png-npy-conversion.jpeg
header:
  teaser: /images/Blog/2027-02-11-20-tintolib-png-npy-conversion.jpeg
post_number: 20
short_title: "From PNG to NumPy and back"
series: files
topics:
  - "PNG, NPY and scales"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · PNG and NPY · Numerical Precision</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">From PNG to NumPy and Back</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Convert between image files and arrays, measure the error of eight bits and recognise the conversions that cannot be undone.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">png_to_npy</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">npy_to_png</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">convert_images</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">8 bits</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-02-11-20-tintolib-png-npy-conversion.jpeg" alt="Conceptual illustration of an array saved as an image and recovered with a small error" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Intermediate. You need basic NumPy and to know what a data type is.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-02-11-20-tintolib-png-npy-conversion.ipynb).

> **Evidence status.** The cover and Figures 1 and 4 are conceptual illustrations. Figures 2 and 3 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 13](/blog/2026/12/13-tintolib-native-image-export/) showed how encoders write PNG and NPY files, and [Tutorial 19](/blog/2027/02/19-tintolib-png-fixed-scale/) how the scale of a PNG is decided. Here we convert files that already exist.

## Video overview

{% assign t20_video = site.static_files | where: "path", "/video/Blog/2027-02-11-20-tintolib-png-npy-conversion.mp4" | first %}
{% if t20_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-02-11-20-tintolib-png-npy-conversion.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-02-11-20-tintolib-png-npy-conversion.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-02-11-20-tintolib-png-npy-conversion.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to convert between PNG and NPY, distinguish exact from approximate conversions, bound the error of eight bits, state the layout of an array and convert a complete folder without overwriting your originals.

## 1. Two containers, two kinds of content

| | NPY | PNG |
| :--- | :--- | :--- |
| Content | Numbers of the chosen type | Pixels of 8 bits (in this API) |
| Values | Any finite `float32`, `float64` or `uint8` | 0 to 255 per channel |
| Meaning | The raster itself | A grayscale or color picture of it |

The functions are in `TINTOlib.utils.image_io`:

```python
from TINTOlib.utils.image_io import png_to_npy, npy_to_png, convert_images, save_raster
```

{% assign t20_fig1 = site.static_files | where: "path", "/images/Blog/2027-02-11-20-conversion-paths.jpeg" | first %}
{% if t20_fig1 %}
![Which conversions between PNG and NPY are exact, approximate or rejected](/images/Blog/2027-02-11-20-conversion-paths.jpeg)

*(Figure 1. Conceptual summary. Pixels of 8 bits survive exactly. Floating-point values are approximated. A colormapped PNG cannot be turned back into values.)*
{% endif %}

## 2. From PNG to NPY: the pixels

```python
png_to_npy("image.png", "image.npy")
```

By default you get the decoded pixels, with type `uint8` and their channels: `(H, W)` for grayscale, `(H, W, 3)` for RGB and `(H, W, 4)` for RGBA. Converting back gives the same pixels:

```python
npy_to_png("image.npy", "copy.png", layout="HWC")
```

Here `layout="HWC"` is for a color image; a grayscale array of two dimensions needs none. This round trip is exact for the pixels. It does not keep the bytes of the file or its metadata.

Note that the native PNG of TINTO is **RGBA**, although it looks gray. Its array has four channels and its values are colors, not features.

## 3. Layouts must be said

An array of shape `(3, 3, 3)` can be height, width and channels, or channels, height and width. TINTOlib does not guess. For a three-dimensional NPY you give `layout="HWC"` or `layout="CHW"`; only a two-dimensional array is taken as `HW`.

```python
png_to_npy("image.png", "image_chw.npy", output_layout="CHW", drop_opaque_alpha=True)
```

`drop_opaque_alpha=True` removes the fourth channel, and only when every pixel of it is 255.

## 4. From floating point to PNG: you give the limits

A `float64` raster cannot be written as pixels without a rule. You must give it:

```python
npy_to_png("raster.npy", "raster.png", mode="linear", bounds=(0.0, 1.0))
png_to_npy("raster.png", "recovered.npy", bounds=(0.0, 1.0))
```

With limits $(a, b)$, the pixel and the recovered value are

$$
q = \mathrm{round}\!\left(255\,\frac{x-a}{b-a}\right), \qquad
\hat{x} = a + \frac{q}{255}\,(b-a).
$$

Since there are 256 levels, the error of a value inside the limits is at most

$$
|x - \hat{x}| \le \frac{b-a}{510}.
$$

{% assign t20_fig2 = site.static_files | where: "path", "/images/Blog/2027-02-11-20-quantization-error.png" | first %}
{% if t20_fig2 %}
![Reconstruction error of the values of the validation rasters after an 8-bit round trip](/images/Blog/2027-02-11-20-quantization-error.png)

*(Figure 2. Output of the companion notebook. Error of every value after writing an 8-bit PNG and reading it back. Values outside the limits, if any, are clipped first (Section 6). The errors of the 8-bit step lie within the theoretical bound.)*
{% endif %}

The limits are not stored inside the pixels. Keep them with the files, or the values cannot be recovered. With `metadata=True`, a JSON file is written next to the output with the limits and the type of conversion.

## 5. When the round trip must be exact

`exact=True` accepts the conversion only if reading back gives exactly the same numbers:

```python
npy_to_png("raster.npy", "raster.png", mode="linear", bounds=(0.0, 1.0), exact=True)
```

It succeeds for values that are already multiples of $1/255$ and raises `ValueError` for a value such as 0.5. It is a check, not a way to gain precision.

## 6. Values outside the limits

By default, a value outside the limits stops the conversion. Clipping must be requested:

```python
npy_to_png("raster.npy", "raster.png", mode="linear", bounds=(0.0, 1.0), out_of_range="clip")
```

{% assign t20_fig3 = site.static_files | where: "path", "/images/Blog/2027-02-11-20-clipped-roundtrip.png" | first %}
{% if t20_fig3 %}
![Original and recovered values when a ramp exceeds the limits of the conversion](/images/Blog/2027-02-11-20-clipped-roundtrip.png)

*(Figure 3. Output of the companion notebook. Values outside the limits come back as the limits. That part of the information is lost.)*
{% endif %}

## 7. What cannot be undone

A PNG drawn with a colormap, including the native PNG of TINTO, IGTD or REFINED, is rejected by `png_to_npy(..., bounds=...)`. Its channels are colors and the scale of the drawing is not in the file. You can still read its pixels, but they are not the raster.

{% assign t20_fig4 = site.static_files | where: "path", "/images/Blog/2027-02-11-20-not-invertible.jpeg" | first %}
{% if t20_fig4 %}
![A colored picture cannot be turned back into the numbers that produced it](/images/Blog/2027-02-11-20-not-invertible.jpeg)

*(Figure 4. Conceptual illustration. From the values to a picture there is a path. From a colormapped picture back to the values there is none.)*
{% endif %}

If you need the numbers, export NPY from the encoder, with `format="npy"` or `format="both"`. And remember that even a perfect raster does not recover the original table: several different rows can give the same image.

## 8. Arrays of 8 bits are exact

Rasters that are already `uint8`, such as those of BarGraph or BIE, go to PNG and back without any change:

```python
save_raster(bars, "bars.png")      # bars is a uint8 array
png_to_npy("bars.png", "bars.npy")
```

## 9. A complete folder

```python
report = convert_images(
    "output/png", "converted_npy",
    target_format="npy", recursive=True, manifest=True,
)
print(report["converted_count"], report["error_count"])
```

`convert_images` keeps the subfolders and file names, ignores other files and never changes the originals. It checks the destinations before writing and writes `conversion_report.json` when `manifest=True`.

## 10. Existing files and permissions

- Nothing is overwritten unless you pass `overwrite=True`.
- The destination folder of `png_to_npy`, `npy_to_png` and `save_raster` must exist.
- These functions write files that only their owner can read and write (mode `0600`), unlike the files of the encoders, which use your usual permissions. Keep this in mind if a training job runs as another user.

## 11. Common mistakes

1. Treating the pixels of a colormapped PNG as feature values.
2. Losing the limits of a linear conversion.
3. Dividing by 255 pixels that do not come from a linear scale.
4. Clipping without counting what was clipped.
5. Reading a three-dimensional array without saying its layout.

## 12. Conclusions

Eight-bit pixels move exactly between PNG and NPY. Floating-point rasters move approximately, with limits that you choose and an error that you can bound. A colormapped picture does not go back to numbers. When the values matter, keep the NPY files.

## 13. Exercises

1. Calculate the largest error for limits (−3, 3).
2. A raster has values 0, 0.25 and 1. Which of them are recovered exactly with limits (0, 1)?
3. Why does TINTOlib ask for the layout of a `(3, 3, 3)` array but not of a `(3, 3)` array?
4. Convert a folder of your project and check, for one file, that the pixels are identical.

## 14. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [image_io](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/utils/image_io.py) and [image export guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/image_io.md).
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

The next article looks at `RasterScale`, which learns the limits from the TRAIN rasters.

{% include blog-footer.html %}
