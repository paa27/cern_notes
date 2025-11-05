links: [[PS]], [[PS Fast BLMs]]
tags: #idea #measurement 

# Concept

We would like to set up a feed-forward system for the attenuation of the 250Hz spill ripple via air-coil quads.

# Links

relevant swan: https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/ripple_250Hz_analysis.ipynb

Previous implementation in PS: https://cds.cern.ch/record/1359959/files/cern-2011-004.pdf

slides from Pullia is sx workshop: 

![[CNAO_Slow_Extraction_-_SX_2022.pptx]]

![[Pasted image 20220201170609.png]]

They were compensating up to 700 Hz or so! Probably not but if they kill the slower main harmonic they will the next ones?

# Analysis 

The phase distribution of 9102 shots recovered with NXCALS for the first 2 days of October 2021. The device is F61.BLM008 sampling at 1kHz. Only EAST4 selector was used.

![[Pasted image 20211101135331.png]]

There is certainly some pattern but not peaked enough for a straight forward implementation.

The phase distribution during my MD seems to point at 2 main states, with some variance:

![[Pasted image 20211101135853.png]]

When taking a slice of the 9102 shots at f=249.58 Hz a similar pattern appears

![[Pasted image 20211101135940.png]]

Histogram using the BXSCINT reveals that there might be 2 nearby frequencies.

![[Pasted image 20211122143612.png]]

# Chat Verena

In the SPS they use a reference current to phase the corrective signal properly and this is for the 50Hz signal.