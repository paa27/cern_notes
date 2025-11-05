links: [[Transverse beam dynamics]], [[Longitudinal beam dynamics]], [[Tracking]]
tags: #idea

# Concept

Characterise the discrepancy between a simple rotation and the actual one turn map derived from maptrack.

We can further extend this to create thin kick maps that are 'as close as possible' to the actual one turn map in some sense. Here are some initial observations:

![[IMG_20211214_120025471.jpg]]

Option 1: Probably run the 'truth' on PTC and run the simplified model on python.

Option 2: We can get the Taylor expansion of the entire lattice with PTC. For the simplified model of truncated power series algebra (TPSA) this python implementation would be useful: https://github.com/zhanghe9704/tpsa-python

Option 3: We probably need usage of the BCH (https://en.wikipedia.org/wiki/Baker%E2%80%93Campbell%E2%80%93Hausdorff_formula) formula, but after that it's just equating terms in the Hamiltonian.