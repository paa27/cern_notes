links: [[Signal Processing]], [[Sloex]]
tags: #idea 


# Concept 

Could we use wavelet decomposition instead of Fourier decomposition for further insights of the spill?

# Theory

Wavelet decomposition relies on choosing an orthonormal basis other than complex exponentials to decompose a square-integrable signal. 

We start with a mother wavelet $\psi_{1,0}(t)$ which we can use to construct an entire family (Hilbert space) of the form:

$$\psi_{a,b} = \frac{1}{\sqrt{b}}\psi_{1,0}(\frac{t-a}{b})$$

Then a signal y can be decomposed into these components via the inner product:

$$C_{a,b} = <y, \psi_{a,b}>$$.

a is a location parameter (mean-like) and b is a scale parameter (standard distribution-like). 

Wavelet theory naturally treats different frequencies at different time scales. Slow frequencies will have poor time resolution but high frequency resolution, and vice versa for fast frequencies. This is simply a consequence of the uncertainty principle:

$$\Delta t \Delta f \geq \frac{1}{4\pi}$$.

# Non-wavelet kernels

The important complication about spills in general is the presence of the inherent rectifier effect. This makes also signals being processed strictly non-negative.

The Fourier representation, therefore, must spend lots of information to correct for this fact (even infinitely much), since a non-negative smooth periodic function is not part of the kernel.

For standard wavelet theory the situation is not much better, as one of the conditions for valid wavelets is the 'no zero frequency' condition, meaning that

$$\int_T dt \psi_{a,b} = 0$$,

so that the mean over a full period is 0.

It might still be an interesting framework, since the interactions between harmonics give rise to non-stationary contributions by different frequencies at different times.

However, now that Pandora's box is open for other kernels, how about we explore others that could be useful? Note that sticking to strictly non-negative kernels will get us into some trouble. For example, it will be very hard to satisfy orthogonality (impossible as long as two basis vectors overlap their non-zero regions.)

## Periodic Gaussian Kernels

An initial idea is to use Gaussian pulses to represent our function. Simple, quick, canonical. Moreover, we might think on how to extend this formalism to a periodic domain, since we expect a somewhat stationary pattern to repeat in the spill (this is probably a big assumption but let's see how far it takes us).

We can define one of these kernels as something like (taken from https://proceedings.mlr.press/v33/hajighassemi14.pdf, although with slightly different definition):

$$f_{\omega, \phi, b}(t) = \alpha^2 \exp\bigg(-\frac{1}{2}\bigg[\frac{\sin(\omega t + \phi)}{b}\bigg]^2\bigg)$$.

We don't consider $\alpha$ a free parameter as it must be used to make the basis vectors unit length. So we get:



