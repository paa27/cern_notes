tags: #theory 
Links: [[Duty factor]], [[Sloex]], [[Spill]]


# Using distribution

The probability mass function of a Poisson process with rate $\lambda$ is given by:

$$P(k) = \frac{\lambda^k \exp (-\lambda)}{k!}$$ for k in the natural numbers. Its characteristic function


# Using duty factor:

It is important to minimise the number of particles and turns in the tracking, while still retaining all the important features of the transfer function. Here a simple procedure is listed to determine these parameters. The initial parameters are

- $\omega$: the ripple angular frequency.
- $\delta Q$: the ripple amplitude in tune.
- $\dot{q}$: the DC tune speed, $\Delta Q / T$.
- $\omega_0$: revolution angular frequency.
- $Q'$: chromaticity.

1. Choose a number of periods $n_p$ to simulate. This should be chosen considering the effect of the windowing function on the FFT. Then the number of turns $n_t$ is

$$n_t = n_p \frac{\omega_0}{\omega}$$

2. Choose a total momentum spread to simulate. This should at least cover the DC sweep + the ripple amplitude. The minimum $\delta_{min}$ is given by

$$\delta_{min} = \frac{1}{Q'} (\dot{q}\frac{n}{\omega} + \delta Q)$$

3. Choose enough particles so that the duty factor is not dominated by Poisson statistics. The duty factor D is given by

$$D = \frac{<\phi>^2}{<\phi^2>}$$.

In order to resolve the ripple frequency we need to sample at the Nyquist frequency $2\omega$. If N is the total number of particles, the number of particles per sample bin is

$$\overline{N} = N/2n_p$$

Equating the duty factor for Poisson and that for the ripple we find the condition

$$\frac{\overline{N}}{\overline{N}+1} > \frac{1}{1+\frac{\omega^2\delta Q^2}{2\dot{q}^2}}$$

We can solve this to find

$$N > 4 n_p \frac{\dot{q}^2}{\omega^2\delta Q^2}$$

If one is interested in a minimum duty factor $D_m$ (say 99%), regardless of the ripple size, then

$$N > 4 n_p \frac{D_m}{1-D_m}$$.

For 99%, $N>4n_p\cdot 99$

Let's plug some numbers in for the MedAustron machine:

- $\omega$: $2\pi$(100, 1000, 10000)
- $\delta Q$: The breaking amplitude, i.e. $\omega\delta Q = \dot{q}$
- $\dot{q}$: $\Delta Q / T = Q'\delta / T = 4\cdot 0.004 / 10 = 0.0016s^{-1}$.
- $\omega_0$: $2\pi2.4 MHz$.
- $Q'$: 4

1. Let's take $n_p=10$ for each of the signals. We get $n_t = 10\omega_0 / \omega=2.4\cdot(10^5,10^4, 10^3)$

2. Minimum momentum spread is 

$$\delta_{min} = \frac{1}{4}(10\dot{q}/\omega + \dot{q} / \omega) = \frac{11\dot{q}}{4\omega} = 7\cdot (10^{-6}, 10^{-7}, 10^{-8})$$

3. Minimum number of particles is

$$4n_p = 40$$

For a minimum duty factor of 99%, then

$$40\cdot 99 = 3960$$

# Using energy per bin or shot noise

This section is related to [[Signal Processing]] and [[Noise generation]].
notebook: https://swan002.cern.ch/user/paarruti/notebooks/SWAN_projects/DFT/Noise.ipynb

If we compute the power spectrum of a Poisson process (mean and variance) we will be able to say whether a ripple of a given size should be visible in such a time series. This kind of noise is often called [shot noise](https://en.wikipedia.org/wiki/Shot_noise) For that we recall [Perseval's theorem](https://en.wikipedia.org/wiki/Parseval%27s_theorem). For the expected value of the power spectral density we get:
$$E[X^2[k]] = E[N x^2[n]] = N(Var(x[n])+E^2[x[n]]) = N(\lambda + \lambda^2)$$, where $\lambda = Var(x) = E[x]$ from the definition of the Poisson process. However, this includes the DC bin too, so it's not going to be indicative of what we need. If we define $\bar{x[n]} = x[n] - E[x[n]]$, i.e. subtract the mean of the series (which produces the non-zero DC bin) we get:

$$E[\bar{X}^2[k]] = N\lambda$$, which is the result we were looking for. The result agrees well with an empirical simulation test:

![[Pasted image 20220222105447.png]]


Now, we also want the variance per bin. For this I follow the derivation in this [link](https://dsp.stackexchange.com/questions/24170/what-are-the-statistics-of-the-discrete-fourier-transform-of-white-gaussian-nois). As a first approximation we may say that the spectrum is going to be the same as that for a Gaussian with $\sigma = \sqrt{\lambda}$. Then we get that the variance of our samples is given by 

$$Var(\bar{X}^2[k]) \approx \lambda^2 N^2$$

Or

$$STD(\bar{X}^2[k]) = \lambda N$$
So now we want to ensure that a pure sine wave will be big enough to rise out of the noise. The sine wave has frequency $k_0$ and amplitude $A_0$. It will therefore generate peaks of height $\lambda A_0 N / 2$ at DFT bins $k_0$ and $-k_0$. So the power spectrum at this bin must exceed the noise:

$$\frac{\lambda^2 A^2_0 N^2}{4} > 2\lambda N$$, where preferably we want the amplitude to be much larger. In the end we get

$$A_0>>\frac{2\sqrt{2}}{\sqrt{\lambda N}}$$.

Immediately we find important observations:

- Rebinning the data is not going to help us, since the product $\lambda N$ will stay fixed.
- Increasing the observation time increases N, so that's helpful.
- increasing the density of our simulation increases $\lambda$, so that's helpful. 

We may wonder if this threshold is actually correct. For that, we need to run a simple model of sloex, like the one I've been building for a while based on [[Bernoulli slow extraction, random model]]. The prediction works great! Once we get a 5 times or so the limit set above, the amplitude starts to become easily distinguishable:

![[Pasted image 20220222163636.png]]

Before that, it is lost in the noise. I tried a couple different values for the number of turns and the number of particles per turn and the result stays robust.

In this case I injected the ripples directly on the $\frac{d\Delta p / p}{dn}$ of the extraction. If one wants to inject them on the tune it must be clear that the output amplitude will be multiplied by omega, so the condition becomes:

$$A_0 \omega>>\frac{2\sqrt{2}}{\sqrt{\lambda N}}$$.

Furthermore, one will have the effect of the low pass filter, but it should affect both the noise and the ripple, so the relative effect should stay constant.

## Important formulas

$\lambda N =$ number of particles in time array, i.e. $n_{out}$

For ripple injection in tune:

$$A_0 \omega>>\frac{2\sqrt{2}}{\sqrt{\lambda N}}$$

For ripple injection in $\Delta p / p$:

$$A_0>>\frac{2\sqrt{2}}{\sqrt{\lambda N}}$$
When talking about the output we must satisfy that the bin satisfies:

$$a[n] >> \sqrt{2\lambda N}$$, to be sure that we are still measuring reductions that don't mix with the noise. For drawing the limit in python output plots:

```python

n_particles = np.sum(spill)
fspill = np.abs(scipy.fft.fft(spill))
f_lim = np.sqrt(2*n_particles)  # in total
t_lim = np.sqrt(spill) # around the mean
```