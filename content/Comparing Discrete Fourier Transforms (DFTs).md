links: [[Signal Processing]]
tags: #theory 

# Concept

It is often the case that we have two (or more) time series that we want to compare in frequency domain. For example, to compute the transfer function we must be able to divide the inputs pairwise $T[n] = \frac{Y[n]}{X[n]}$. What happens if X and Y have been sampled at different frequencies $f_x, f_y$ and they also have different lengths $N_x, N_y$?

# Investigation

To study this problem I used this notebook: https://swan002.cern.ch/user/paarruti/notebooks/SWAN_projects/DFT/Compare_DFTs.ipynb

The basic idea was to generate two sinusoids with the same frequency $f$ and unit amplitude, but with different time steps $\Delta t_{1,2}$ and different lengths $N_{1,2}$:

![[Pasted image 20220208101443.png]]

If we perform the scipy FFT with conventions in [[Signal Processing]] and we divide by the signal lengths we get

![[Pasted image 20220208101813.png]]

We can think of solving the problem either in time domain or frequency domain, the problem being that we need to cover the same frequency range with the same frequency spacing. Our best friend will of course be interpolation. We end up having four obvious options:

- interpolate in time, upsampling the signal with bigger $\Delta t$ and shortening the signal with largest time length $N\Delta t$
- interpolate in time, downsampling the signal with smaller $\Delta t$ and shortening the signal with largest time length $N\Delta t$
- interpolate in frequency, upsampling the signal with bigger $\Delta f$ and shortening the signal with largest time length $N\Delta f$
- interpolate in frequency, downsampling the signal with smaller $\Delta f$ and shortening the signal with largest time length $N\Delta f$.

Note that $\Delta f=\frac{1}{N\Delta t}$.  

## First approach: 'Upsample and shorten'

