# Notes on corrections

- Lat step of formula 19 ($\sqrt{Var(X)Var(X')} = \frac{1}{2}<A^2>$) only applied to radially symmetric phase-space distributions, so I removed it to stay general.
- I had miscalculated the synchrotron tune, which is actually ~210 turns (shown with vertical dashed red line in plot below). Good eye, Giuliano! Now the spill modulation nicely agrees with the analytical prediction in the FFT, modulo the fact that the synchrotron tune of the actual beam (non-zero amplitude) is slightly slower due to the typical amplitude detuning inside the RF bucket.
![[image_20240320.png]]
- Figure: 1.20: Indeed I was plotting significance, but only 1sigma. I replotted it with 3sigma significance instead.
![[image_20240320-3.png]]

- Updated the Poisson limit for plots of this kind from 1sigma significance to 3sigma significance:
![[image_20240321.png]]

- Simplified plots of this kind by only plotting duty factor F. It is already enough to show the beam quality:

Old:

![[image_20240322.png]]


New:

![[image_20240321-1.png]]