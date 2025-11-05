links: [[RF Noise Stochastic Sloex]], [[RF]], [[Longitudinal beam dynamics]]
tags: #paper 

#author : S. van der Meer

link: https://cds.cern.ch/record/1425945?ln=en

# Concept

- I see this paper as the groundwork for understanding any kind of stochastic acceleration or stochastic extraction of the beam

# Notes

- Let's say we have an ideal band-pass filter with limited power output P. This means that the integral across the pass-band in the power-spectral density should always add to P. From Perseval's theorem we have:

$$E = \int_W |X(2\pi f)|^2 df = \int_\infty |x(t)|^2 dt$$.
- We can either put all the energy into 1 mode and get an energy of $V_m^2$ or we can split it in a uniform distribution. For the latter, if we do this over a period T, with a system of band-pass W, Perseval's theorem tells us that we will get a number of bins $N=2WT$. We can think of this in the sense that a system of bandwidth W can only really generate pulses as short as $T_s = \frac{1}{2W}$. Therefore, there are only $T/T_s$ unique scenarios, which gives $N=2WT$. So now if I want to estimate the variance on the seen voltage per turn, I need to get my central limit theorem, which tells me that:

$$E[<V>^2] = V_{rms}^2/N = V_{rms}^2/2WT$$. So we can rearrange to get

$$V^2_{bin} = \frac{V_{rms}^2}{2WT}$$
. I'm off by a factor 2! 

This is the amount of voltage seen by a particle sitting at a specific frequency bin, which is how we calculate the diffusion constant in [[RF Noise Stochastic Sloex]]. Note that one can further take $V_m^2 = 2V_{rms}^2$.


