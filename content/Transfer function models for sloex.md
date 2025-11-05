links: [[Sloex]], [[Duty factor]],[[SPS]], [[PS]], [[Impulse response and transit time]]
tags: #theory #simulation 

# Ideas

Look into this library to build transfer functions: https://python-control.readthedocs.io/en/0.9.0/generated/control.frd.html#control.frd

Look into state space representation of systems

#idea Use of deep learning/neural networks/machine learning:

1. Use the extremely simplified bernoulli model to generate outcomes (only one parameter, max 2 if we introduce amplitude dependence) and use an algorithm to imprint a style on it. The style would be derived from more complex simulations like madx.
2. Use a deep learning algorithm to directly model the non-linear transfer function. We could start by using the simple model to check and then move to a more complicated model (more cumbersome to generate data) and finally to the real machine (probably hard to have enough clean data).
3. Compute the REVERSE transfer function of the slow extraction process so that we can do corrections.

# Project

## Data generation

We need a test set

