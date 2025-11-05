links: [[RFKO]]
tags: 

We will derive the 0th order time structure expected from a simple periodic chirp. Let $\mathcal{F}$ be the Fourier transform as defined by (see [[Signal Processing]]):

$$\mathcal{F}\{\phi(t)\} = \int_{-\infty}^{\infty}\phi(t)\exp(-i 2\pi f t)dt$$

- We start with a Dirac train at the repetition period T: https://en.wikipedia.org/wiki/Dirac_comb

$$N_r(t) = \sum_{n=-\infty}^{\infty} \delta(t - nT) 
\rightarrow \mathcal{F} \rightarrow 
N_r (f) = \frac{1}{T}\sum_{k=-\infty}^{\infty} \delta (f - \frac{k}{T})
$$

- A single pulse of length $\tau$ can be simplified as a rectangular function: https://en.wikipedia.org/wiki/Rectangular_function , https://www.thefouriertransform.com/pairs/box.php

$$N_p(t) = N_0 rect(\frac{t}{\tau})
\rightarrow \mathcal{F}\rightarrow 
N_p(f) = N_0 \tau \frac{\sin(\pi \tau f)}{\pi \tau f},$$

where $N_0$ is the height of the pulse.

- The two are combined via the convolution theorem: https://en.wikipedia.org/wiki/Convolution https://en.wikipedia.org/wiki/Convolution_theorem

$$N(t) = \int_{-\infty}^{\infty}dt' N_r(t')N_p(t-t')
\rightarrow \mathcal{F} \rightarrow
N(f) = N_r(f) \cdot N_p(f)$$

Arriving at the expression:

$$N(f) = N_0 \tau \frac{\sin(\pi \tau f)}{\pi \tau f}\frac{1}{T}, \text{ for } f = \frac{k}{T}, \forall k\in \mathbb{Z}; 
\ \ 0 \text{ for other f} $$

- To compare apples for apples, we may normalise by the total number of extracted particles (i.e. the DC component) and will take the absolute value since we are concerned with the size of the spectral component:
$$\bar{N}(f) = |\lim_{f'\rightarrow 0}\frac{N(f)}{N(f')}| =
|\frac{\sin(\pi \tau f)}{\pi \tau f}|
$$

- Finally, we may want to know the magnitude of such component at the first harmonic of the repetition frequency:

$$\bar{N}(f=1/T) = |\frac{\sin(\pi r)}{\pi r}|$$ , with $r=\tau / T$ being the ratio between how long the sweep is and the separation between consecutive sweeps. Note that this function is zero at $r=1$, which is where we predict the minimum will sit.
