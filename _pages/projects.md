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

The main contributions of this research include:

- Reduced-coordinate Gauss–Newton methods without forming
  the full observation-space Jacobian.
- Tensor-based optimization for approximate parameter
  recovery and data-informed initialization.
- Theoretical error-to-inversion analysis relating surrogate
  approximation errors to parameter recovery errors.
- Numerical investigation of computational efficiency,
  accuracy, and robustness.

The methodology is demonstrated through inverse heat-transfer
and FitzHugh–Nagumo parameter-estimation problems.

**Related publication:**

S. Islam, A. Mang, and M. Olshanskii (2026).
*Tensor-Based Reduced-Order Modeling for Optimization-Based
Inverse Problems.*

[arXiv](https://arxiv.org/abs/2607.12613) |
[PDF](https://arxiv.org/pdf/2607.12613)

---

## Tensor-Based Full Waveform Inversion and Uncertainty Quantification

*Ongoing research*

This project extends the TROM framework to full waveform
inversion, focusing on efficient numerical modeling,
tensor-based approximation, and nonlinear inversion.

We are also incorporating Bayesian inversion into the
deterministic framework to quantify uncertainty in the
recovered parameters.
