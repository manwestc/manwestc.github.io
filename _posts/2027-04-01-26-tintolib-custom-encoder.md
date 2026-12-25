---
layout: single
published: true
mathjax: true
title: "Writing Your Own Tabular-to-Image Encoder with TINTOlib"
date: 2027-04-01
last_modified_at: 2027-04-01
permalink: /blog/2027/04/26-tintolib-custom-encoder/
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
  - "Custom encoder"
  - "MappingMethod"
  - "AbstractImageMethod"
  - "Batch independence"
  - "Testing"
  - "Persistence"
description: "Write a tabular-to-image encoder on TINTOlib base classes: fitting on TRAIN, NPY and BOTH export, persistence and batch independence tests."
excerpt: "Learn what you must implement and what you inherit when you write your own encoder."
image: /images/Blog/2027-04-01-26-tintolib-custom-encoder.jpeg
header:
  teaser: /images/Blog/2027-04-01-26-tintolib-custom-encoder.jpeg
post_number: 26
short_title: "Writing your own encoder"
series: workflow
topics:
  - "API and migration"
  - "Spatial encoding"
---

<div style="background: linear-gradient(135deg, #0f172a 0%, #312e81 38%, #6d28d9 66%, #0f766e 100%); border-radius: 12px; padding: 2.5rem 2rem; margin: 1.5rem 0 2.5rem; display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; color: #fff;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <p style="margin: 0 0 0.4rem; font-size: 0.78rem; letter-spacing: 0.12em; text-transform: uppercase; color: #ddd6fe; font-weight: 600;">TINTOlib 1.4.3 · Extending the Library · Testing</p>
    <h1 style="margin: 0 0 0.75rem; font-size: clamp(1.5rem, 4vw, 2.1rem); font-weight: 800; line-height: 1.2; color: #fff;">Your Own Encoder</h1>
    <p style="margin: 0 0 1rem; font-size: 0.97rem; color: #ede9fe; line-height: 1.55;">Implement a small encoder on the base classes, inherit export and persistence, and test that each image depends on its own row.</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">MappingMethod</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">_fitAlg</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">_transformAlg</span>
      <span style="background: rgba(255,255,255,0.15); border-radius: 20px; padding: 0.25rem 0.75rem; font-size: 0.78rem; color: #f5f3ff;">Tests</span>
    </div>
  </div>
  <div style="flex: 0 0 auto; max-width: 270px; width: 100%;">
    <img src="/images/Blog/2027-04-01-26-tintolib-custom-encoder.jpeg" alt="Conceptual illustration of a new method plugged into an existing library" style="width: 100%; border-radius: 10px; box-shadow: 0 8px 32px rgba(0,0,0,0.45); display: block;">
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
- **Level:** Advanced. You need Python classes and to know the difference between fitting and transforming.
- **Source notebook:** [Download the complete executable notebook](/assets/notebooks/2027-04-01-26-tintolib-custom-encoder.ipynb).

> **Evidence status.** The cover and Figures 1 and 2 are conceptual illustrations. Figures 3 and 4 are outputs of the companion notebook, which uses seed 42 and a small synthetic table. The notebook checks with assertions the behavior described here and writes a receipt only if every check passes. It does not train a neural network or compare predictive performance; the example method is deliberately simple.

---

> **Series note.** This article continues the TINTOlib 1.4 series. [Tutorial 23](/blog/2027/03/23-tintolib-coordinates-fitted-state/) queried the layout of the built-in encoders, and [Tutorial 24](/blog/2027/03/24-tintolib-feature-attributions/) projected attributions onto them. Here we write an encoder of our own.

## Video overview

{% assign t26_video = site.static_files | where: "path", "/video/Blog/2027-04-01-26-tintolib-custom-encoder.mp4" | first %}
{% if t26_video %}
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <video controls preload="metadata" poster="/images/Blog/2027-04-01-26-tintolib-custom-encoder.jpeg" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 10px; background: #000;">
    <source src="/video/Blog/2027-04-01-26-tintolib-custom-encoder.mp4" type="video/mp4">
    Your browser does not support the video tag. <a href="/video/Blog/2027-04-01-26-tintolib-custom-encoder.mp4">Open the video overview</a>.
  </video>
</div>
{% else %}
The video overview will be available here once the accompanying MP4 is uploaded.
{% endif %}

## Learning objectives

By the end of this tutorial you should be able to implement an encoder on TINTOlib base classes, declare what it can export, test that it does not leak information between rows and know what it does not inherit.

## 1. Why build on the library

A research prototype usually starts as a script that scales, draws and saves. Built on a base class, the same idea gets data validation, column checks, file naming, the problem CSV and persistence, and it can be compared with other methods under the same interface.

{% assign t26_fig1 = site.static_files | where: "path", "/images/Blog/2027-04-01-26-inherit.jpeg" | first %}
{% if t26_fig1 %}
![The author writes the fitting and drawing steps and inherits the rest from the library](/images/Blog/2027-04-01-26-inherit.jpeg)

*(Figure 1. Conceptual illustration. You write what is specific to your method; the base class does the rest.)*
{% endif %}

## 2. Choosing the base class

| | `AbstractImageMethod` | `MappingMethod` |
| :--- | :--- | :--- |
| For | Any image | One pixel per feature |
| You write | `_fitAlg`, `_transformAlg`, `_img_to_file` | `_fitAlg`, `_transformAlg` |
| NPY and BOTH | You declare and write them | Already implemented |
| Coordinate queries | Not available | Available |

## 3. The contract

```python
def _fitAlg(self, x, y):        # TRAIN only: learn and store in attributes
    ...

def _transformAlg(self, x, y):  # any rows: one image per row, learn nothing
    ...
```

{% assign t26_fig2 = site.static_files | where: "path", "/images/Blog/2027-04-01-26-fit-transform.jpeg" | first %}
{% if t26_fig2 %}
![Fitting learns a state from training data and transforming only applies it](/images/Blog/2027-04-01-26-fit-transform.jpeg)

*(Figure 2. Conceptual illustration. The learned state is written once, by fitting. Transforming reads it for each row.)*
{% endif %}

- `x` arrives already transformed by the `transformer`, as a DataFrame with the same column names.
- `y` is `None` for `problem="unsupervised"`.
- Call `self._save_image(image, target, index)` once per row.
- What you set in `_fitAlg` is saved by `saveHyperparameters`, so it must be picklable.

## 4. An example: order by variance

The notebook implements `VarianceOrder`: features are placed row by row from the largest to the smallest TRAIN variance.

```python
class VarianceOrder(MappingMethod):
    def _fitAlg(self, x, y):
        self.variance_ = x.to_numpy(dtype=np.float64).var(axis=0)
        ...
        self._build_features_mapping(x.columns, positions)   # (F, 2): row, column

    def _transformAlg(self, x, y):
        for i, row in enumerate(x.to_numpy(dtype=np.float64)):
            self._save_image(self._render(row), None if y is None else y.iloc[i], i)
        self._features_mapping_to_csv()

    def _get_logical_grid_shape(self):
        return (self.side_, self.side_)
```

`MappingMethod` sets no scaler, and without a colormap name the PNG takes the Matplotlib default. That is why the constructor passes `MinMaxScaler()` and `cmap="binary"`.

{% assign t26_fig3 = site.static_files | where: "path", "/images/Blog/2027-04-01-26-learned-layout.png" | first %}
{% if t26_fig3 %}
![Variances of the training columns, the learned layout and one image](/images/Blog/2027-04-01-26-learned-layout.png)

*(Figure 3. Output of the companion notebook. The variances measured on TRAIN, the positions derived from them and the image of one VALIDATION row.)*
{% endif %}

It is a teaching example. Variance after min-max scaling depends on the shape and the extremes of each column, and it is not a measure of relevance: in this table `signal`, the feature closest to the target, has the smallest variance and takes the last position.

## 5. Test what can go wrong

The most serious error in a custom encoder is silent: computing something from the batch inside `transform`. The files are written, the network trains, and the image of a row depends on its neighbours. Two cheap tests:

| Test | Detects |
| :--- | :--- |
| A row alone and inside a batch give the same image | Statistics of the batch |
| Reversing the rows only reverses the images | State carried from one row to the next |

The notebook runs both on the correct encoder and on a subclass that rescales each batch.

{% assign t26_fig4 = site.static_files | where: "path", "/images/Blog/2027-04-01-26-batch-test.png" | first %}
{% if t26_fig4 %}
![The same row alone and in a batch with a correct encoder and a defective one](/images/Blog/2027-04-01-26-batch-test.png)

*(Figure 4. Output of the companion notebook. The defective encoder gives a different image for the same row when it is exported alone.)*
{% endif %}

Note that the defective encoder **passes** the order test: a minimum and a maximum do not depend on the order. One test is not enough. Add to them: the state does not change after `transform`; a loaded model gives the same images; reordered columns are rejected.

## 6. Export capabilities

With `AbstractImageMethod`, `format="npy"` is rejected until `_supports_npy_export()` returns `True`, and then `_img_to_file` receives paths ending in `.npy` and must write them. `BOTH` needs `_supports_dual_export()` and `_img_to_files`. With `MappingMethod` you inherit both **while you do not override `_img_to_file`**.

## 7. What you do not inherit

- `project_attributions` accepts only the five built-in anchor encoders.
- No relocation: if two of your features fall on one pixel, handling it is your task.
- No `png_clip` unless your constructor passes it on.
- No guarantee of stability for the methods whose names start with `_`. They are the documented extension points today, but **pin the version** of TINTOlib and run your tests after upgrading.

## 8. Before using it in research

1. State what is learned on TRAIN and what is fixed.
2. Keep the tests of section 5 next to the code.
3. Compare against existing encoders and tabular baselines with the protocol of Tutorial 25.
4. Ablate the placement rule: a random layout with the same pixels is the natural control.

## 9. Conclusions

A new encoder needs little code: what is learned and how a row is drawn. The work that remains is to show that it respects the separation between TRAIN and new data, and then that it is worth using. This tutorial addresses only the first.

## 10. Exercises

1. Add a `seed` and a random layout as a control for `VarianceOrder`.
2. Write a defective encoder that the order test detects and the alone-or-batch test too.
3. Give `Strip` NPY support and repeat the two tests.
4. What happens to the column check if you override `loadHyperparameters` without calling the base class?

## 11. References and resources

- **TINTOlib**. Code: [GitHub](https://github.com/oeg-upm/TINTOlib) · [PyPI](https://pypi.org/project/TINTOlib/).
- **TINTOlib crash course** (notebooks and videos): https://github.com/oeg-upm/TINTOlib-Crash_Course
- **TINTOlib 1.4.3 sources:** [custom encoders guide](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/docs/custom_encoders.md), [base class](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/abstractImageMethod.py) and [mapping base class](https://github.com/oeg-upm/TINTOlib/blob/v1.4.3/TINTOlib/mappingMethod.py).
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

The series on TINTOlib 1.4 ends here. Revisit [Tutorial 25](/blog/2027/03/25-tintolib-complete-workflow/) when you want to evaluate a method of your own.

{% include blog-footer.html %}
