links: [[SPS]], [[PS]]
tags: #lecture

# Motivation

My thesis comprises of beam dynamics design and optimisation studies for slow extraction schemes tailored to meet future specific experimental requirements. The studies of future beams will shed light on ways of improving current operation. A topic of interest is the use of advanced algorithms to improve spill quality. Implementations of machine learning techniques could have great potential in this area. For example, one could attempt to model the expected spill harmonic content from a given machine configuration via Artificial Neural Networks. This could be combined with a controller to make online corrections.

# Notes

Website: https://python-course.eu/machine-learning/

Slides:

https://www.python-course.eu/online/course/

-   user: iis
    
    password: i14i15s92
    
-   cern.bodenseo.de

or user: cern
password: c14e15r92

I could use the Bunch class from sklearn instead of dictionaries if I want to use the syntax obj.key

- Learn about your data first! Then do ML: plot 1D histograms, 2D histograms, 2D scatter
- pd.plotting.scatter_matrix for creating a grid of all 2D feature cross sections. I could probably use it for my beam plots.
- Could I program a VAE that mimics the step response of the slow extraction?
- Always normalize/standardize!
- Each perceptron in a neural network is basically finding the distance to a dividing hyperplane. The these distances are added non-linearly (you can think of a voting system).
- I could use this below for generating all the cross terms of a tracking code:
~~~
from sklearn.preprocessing import PolynomialFeatures

poly = PolynomialFeatures(degree=2)
poly.fit_transform(X)
~~~