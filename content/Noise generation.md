links: [[Signal Processing]], [[Low frequency fluctuations of spill rates during slow resonant extraction]], 
tags: #theory #simulation 


# Pure Noise (Tune)

Numerical experiments here: https://swan-k8s.cern.ch/user/paarruti/notebooks/SWAN_projects/DFT/tune_noise.ipynb

Our goal is to generate a noise signal as input to a spill simulations. In other words, we are looking for a signal like:

$$Q(t) = \dot{q} t + noise$$, such that the spill looks like:

$S(t) = \rho (\dot{q} + \frac{d}{dt} noise)$,

which can be approximately expressed as a Poisson process with the noise on top, for frequencies much smaller than the cutoff frequency:

$$s(t) \approx Pois(\lambda) + \rho\frac{d}{dt} noise$$

and we want the input noise to be a certain ratio of the Poisson rate. The strategy goes as follows:
- Choose a given ratio R
- The power of the input noise per bin is given by:
	- $$E[Noise^2[k]] = NE[noise^2[n]]$$
	- For Gaussian white noise, the power spectrum is flat and therefore independent of k, so we get:
		- $$Noise^2[k] = N^2 (Var[noise] + E[noise[n]]^2)$$
- The power in the derivative of this is 

$$E[k^2 Noise^2[k]] = k^2 N (\sigma^2 + \mu^2)$$, where I have used the typical symbols for variance and mean.

- So the ratio observed in the spill will be:
	- $$R^2 = \frac{k^2 N (\sigma^2 + \mu^2)}{\dot{q}^2 N^2}$$
- As one can see, this ratio is frequency dependent, since differentiating white noise will give us non-white noise. We can choose a frequency $k_0$ at which the ratio will be the one we desire (or we could inject frequency dependent noise). In this former case, we may re-define:

	- $$R_0^2 = \frac{k_0^2 N (\sigma^2 + \mu^2)}{\dot{q}^2 N^2}$$, such that the prescribed ratio is satisfied at the chosen frequency.
- Assuming we inject noise with 0 mean, this finally gives us the needed $\sigma$ of our input to be:
	- $$\sigma = R_0\frac{\dot{q} \sqrt{N}}{k_0}$$
This is numerically verified here:

![[Pasted image 20221230180918.png]]

![[Pasted image 20221230180923.png]]

![[Pasted image 20221230180931.png]]
![[Pasted image 20221230180949.png]]
I implemented it in [[henontrack]] and used it to produce the transfer function of white noise (with peak of 0.1 at 50 Hz, 1/867 turns). Seems to work really well:

![[spill_and_fspill_.png]]

# Pure noise (RF)

For pure white noise, we can generate random kicks at turn n for each particle i by drawing from a voltage distribution of the form:

$V[i, n] \sim X(\mu=0, \sigma=V_{RMS})$, 

where X is a random variable like a Gaussian or a uniform distribution.

We can easily generate a huge $V[i, n]$ matrix as a lookup table before running our sim.

# Band-limited (RF)

For band-limited noise one needs to add restrictions on the kinds of frequencies allowed to contribute to the kick to capture the auto-correlation of the signal. 

In this case we will have to pass our $V[i, n]$ matrix through some sort of band-pass filter. This post shows how to do it: https://dsp.stackexchange.com/questions/9654/how-to-generate-band-limited-gaussian-white-noise-in-matlab.

I still don't fully understand if this approach is correct, since we are moving the carrier frequency depending on each particles revolution frequency.

The other approach is to give up and discretize the signal frequencies so that the voltage signal is

$V(t) = \sum_k A[k]\sin(2\pi(1+k\Delta f)f_0 t + \phi[k])$,

where we generate $A \sim X(0, V_{RMS})$ and $\phi\sim U(-\pi, \pi)$. We demand that the sum over k covers the entire band-pass. This is equivalent to multiplying the actual signal by a Dirac comb in frequency domain. 

There is in fact no need to discretize in uniform intervals $\Delta f$ and maybe it is more productive to also sample f uniformly in the band-pass interval for N modes (limited by computation time).

If we had a measurement of the cavity voltage, the amplitudes and phases could be computed from this directly.

# Non-white noise

For noises that follow a different spectral density function such as pink or brown, one can:

1. Generate unit white noise vector in frequency domain.
2. Apply a frequency dependent gain.
3. Apply band-pass filter.
4. Scale by variance
5. Convert back to time kicks.

# Switching between timescales

Let's say we obtain a measurement at a specific sampling frequency $f_s$ and we want to regenerate a signal at a different sampling frequency $f'_s$. The signals may also come from different time lengths. The key is to keep the power per unit frequency the same (I think):

