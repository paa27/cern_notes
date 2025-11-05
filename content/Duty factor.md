tags: #theory 

# Definition

The duty factor is a measure of the uniformity of the extracted spill. The formula for the duty factor is given by

$$\mathcal{F} = \frac{<\phi>^2}{<\phi^2>} \leq 1$$
$$\mathcal{F} = \frac{<I(t)>^2}{<I^2(t)>} \leq 1$$
,

where $\phi = \frac{dN}{dt}$ is spill, the rate of extraction.

# Interpretations

## Time domain

We can write $\mathcal{F}$ explicitly in the time domain as

$$\mathcal{F} = \frac{(\frac{1}{T}\int_0^T \phi dt)^2}
{\frac{1}{T}\int_0^T \phi^2 dt}$$

or from N discrete samples of the spill (which is what we get from the detector at the end of the day):

$$\mathcal{F} = \frac{(\frac{1}{N}\sum_n \phi[n])^2}{\frac{1}{N}\sum_n\phi[n]^2}$$

Here we see that the duty factor is the DC power to total power ratio.

## Frequency domain 

We can write $\mathcal{F}$ in the frequency domain as well. The convention for the Fourier transform is found in [[Signal Processing]]. In this case, to find $<\phi>$ we substitute the Fourier series representation and then use the delta function Fourier representation to arrive at

$$<\phi> = \frac{1}{T}\int_{-\infty}^{\infty}\Phi(\omega)\delta(\omega)d\omega$$

as long as we define $\phi=0$ in the domain outside [0, T]. For the squared mean we can use Parseval's theorem to arrive at

$$<\phi^2>=\frac{1}{T}\int_{-\infty}^{\infty}|\Phi|^2d\omega$$.

With this we finally arrive at

$$\mathcal{F} = \frac{(\frac{1}{T}\int_{-\infty}^{\infty}\Phi(\omega)\delta(\omega)d\omega)^2}{\frac{1}{T}\int_{-\infty}^{\infty}|\Phi|^2d\omega}$$

Again, we can also express this is terms of discrete samples as

$$\mathcal{F} = \frac{(\frac{1}{N}\sum_k \Phi[k] \delta[k])^2}{\frac{1}{N}\sum_k |\Phi[k]|^2}$$

## Distribution moments

We can also use the identity $Var(X) = <X^2> - <X>^2$ to rewrite the duty factor as

$$\frac{1}{1 + \frac{Var(\phi)}{<\phi>^2}}$$,

where we can recognize that $\frac{Var(X)}{<X>^2}$ as a measure of how much variability there is in the data. 

## Use for experiments

It is possible to interpret the duty factor as the proportionality constant between the spill time $T_s$ and an effective spill time $T_e$ that would have the same number of accidental coincidences for a constant extracted intensity:

$$T_e = \mathcal{F} T_s$$.

# Poisson

Note that slow extraction is effectively a Poisson process, with an average particle rate. Since for a Poisson random variable $Var(X) = <X> = \lambda$, we can rewrite the duty factor as

$$D = \frac{1}{1 + \frac{1}{\lambda}}$$.

This has some implications on the statistical limit of the duty factor, which is somewhat important to set up spill simulations and is outlined here [[Poisson limit]].

# Ripple

![[IMG_20211026_172416246.jpg]]

 We can derive the duty factor in terms of the tune ripple INSIDE the machine as

$$\mathcal{F} = \frac{1}{1 + \Delta}$$, 

where $\Delta$ will depend on the machine parameters and it's a measure of the non-uniformity of the spill.

In the linear regime (small ripple) and for slow ripple (where the frequency is much slower than the extraction transit time, see [[Impulse response and transit time]]) we can get the explicit equation

$$\Delta = \frac{\frac{1}{2}\sum_k \omega[k]^2 Q[k]^2}{\dot{q}^2}$$,

where Q is the Fourier representation of the tune function and $\dot{q}$ is the linear part of the tune derivative with respect to time, for example we can get it with a linear fit:

$$\dot{q} = \frac {N\sum_i {t[i]\frac{dQ}{dt}[i]}-\sum_i {t[i]}\sum_i {\frac{dQ}{dt}[i]}}{N\sum_i {t[i]^{2}}-(\sum_i {t[i]})^{2}}$$

## Speed-up estimation

We can use measurements of the duty factor to estimate the ratio of mean tune speeds between two extraction methods, as long as we assume that the tune ripple stays the same. The result is given by (In the linear regime as)

$$\frac{\dot{q}_1}{\dot{q}_0} = \sqrt{\frac{\frac{1}{\mathcal{F_0}} - 1}{\frac{1}{\mathcal{F_1}} - 1}}$$


# Links

- One of first mentions of effective spill time (could not find original reference (1) in CDS): https://accelconf.web.cern.ch/p71/PDF/PAC1971_0973.PDF
- Hardt ( #author ) in intro to [[Unstacking]] paper.
- Gyr paper on spill quality: [[Low frequency fluctuations of spill rates during slow resonant extraction]]