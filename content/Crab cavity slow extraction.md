Links: [[Sloex]], [[Emittance]], [[RF]], [[Longitudinal beam dynamics]], [[Transverse beam dynamics]]
tags: #idea

# Concept

Can we slow extract particles by transferring part of the longitudinal [[Emittance]] to the transverse plane to push beam into the unstable region of the [[Steinbach]] using crab cavities like the ones that are now in the SPS for LHC testing?

The emittance exchange should be partial, what is the effect of this on emittance blow-up

# Transfer matrix

$$
M = \begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & k & 0 \\
0 & 0 & 1 & 0 \\
k & 0 & 0 & 1
\end{bmatrix}
$$

where the strength $k = \frac{eV}{E\rho}$. I imagine that for large displacements k takes more of a sinusoidal profile like usual RF cavities. The third longitudinal coordinate here is $z=c\Delta t$

Another reference reads that a thin crab kick is:

$$\Delta x' = \frac{eV}{E}\sin(kz + \phi)$$, 
but there must be a change in dpp... In fact, I find a good reference (listed in the links section under linear theory of crab cavities) that gives:

$$\Delta x' = \frac{eV}{E} kz, \ \ \Delta \delta = \frac{eV}{E} kx$$,

where $k=\omega / c$ is the wavenumber and therefore kz and kx are the phase of the particle with respect to the synchronous particle. In fact a non-linear treatment will most likely read something like:

$$\Delta x' = \frac{eV}{E} \sin(kz + \phi_0), \ \ \Delta \delta = \frac{eV}{E} \sin(kx + \phi_0)$$

# Change in emittance from LHC hardware

The crab cavities from SPS have a voltage of approximately V = 2MV (taken from https://cds.cern.ch/record/2696109/files/mopgw095.pdf). If we take the SPS slow extraction energy E=400 GeV, a normalized horizontal emittance of $\epsilon_N$=8 mm.mrad and a horizontal beta function of $\beta_x$=30 m at the crab cavities and a 1$\sigma$ bunch length of z=$0.4ns \cdot c = 0.12$ m the maximum kick that the cavity can deliver is

$$\Delta x' = \frac{eV}{E} = 5\mu rad$$, while the 1$\sigma$ divergence is

$$\sigma_{x'} \approx \sqrt{\frac{\epsilon_N}{\beta_x\beta_r\gamma_r}} = 25\mu rad$$.

The kicks from the crab cavity can have a sizable impact on the beam divergence and therefore on the action of the particle, perhaps pushing it into resonance.

# Links

Linear theory of crab cavities: https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.19.024001



