---
layout: page
title: Research
permalink: /projects/
nav: true
nav_order: 1
---

My research focuses on developing efficient numerical methods for
deterministic and Bayesian inverse problems governed by
parameter-dependent dynamical systems.

## Tensor-Based Reduced-Order Modeling for Optimization-Based Inverse Problems

We develop a tensor reduced-order modeling (TROM) framework
for optimization-based inverse problems. The framework
approximates the parameter-to-observation map in tensor-train
(TT) format using TT-SVD and TT-Cross algorithms.

The TROM-based inverse problem is formulated as a regularized
nonlinear least-squares problem:

$$
\min_{\boldsymbol{\alpha}\in\mathcal{A}}
\left[
\frac{1}{2}
\lVert \widehat{f}(\boldsymbol{\alpha})
-\boldsymbol{y}_{\mathrm{obs}}\rVert_2^2
+
\frac{\lambda}{2}
\lVert\boldsymbol{\alpha}
-\boldsymbol{\alpha}_{\mathrm{ref}}\rVert_2^2
\right].
$$

Here, $\widehat{f}$ denotes the tensor-based approximation
of the parameter-to-observation map.

### Main Contributions

- Reduced-coordinate Gauss–Newton methods without forming
  the full observation-space Jacobian.
- Tensor-based optimization for approximate parameter
  recovery and data-informed initialization.
- Theoretical error-to-inversion analysis relating surrogate
  approximation errors to parameter recovery errors.
- Numerical investigation of computational efficiency,
  accuracy, and robustness.

### Numerical Applications

The methodology is demonstrated through inverse heat-transfer
and FitzHugh–Nagumo parameter-estimation problems.

<figure style="text-align: center; margin: 30px 0;">
  <img src="/assets/img/heat_transfer.png"
       alt="Temperature evolution in a heterogeneous medium"
       style="width: 100%; max-width: 750px; height: auto;">
  <figcaption style="font-size: 0.9rem; margin-top: 10px;">
    <em>Temperature evolution in a heterogeneous medium
    at three different time instances.</em>
  </figcaption>
</figure>

<figure style="text-align: center; margin: 30px 0;">
  <img src="/assets/img/FHN.png"
       alt="FitzHugh-Nagumo objective landscape and optimization trajectories"
       style="width: 85%; max-width: 450px; height: auto;">
  <figcaption style="font-size: 0.9rem; margin-top: 10px;">
    <em>Nonconvex objective landscape and optimization
    trajectories for the FitzHugh–Nagumo inverse problem.</em>
  </figcaption>
</figure>

**Related publication:**

S. Islam, A. Mang, and M. Olshanskii (2026).
*Tensor-Based Reduced-Order Modeling for Optimization-Based
Inverse Problems.*

[arXiv](https://arxiv.org/abs/2607.12613) |
[PDF](https://arxiv.org/pdf/2607.12613)

---

## Tensor-Based Inverse Problems and Uncertainty Quantification

*Ongoing research*

This project focuses on extending tensor-based reduced-order
modeling to wave propagation and inverse problems, with an
emphasis on efficient computational methods for deterministic
and Bayesian inversion.
