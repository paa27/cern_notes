tags: #theory #idea
Links: [[Sloex]]

# Concept

## Scanning bucket

A small empty bucket can be scanned through a range of frequencies and measure the beam intensity on an AC pickup to locate the beam in frequency domain. The noise band is located in this region.

## Noise generation

In the SPS from Marcel's paper this is the analog schematic for the noise generation:

![[Pasted image 20220324164650.png]]
 # Fokker-Plank vs. Vlasov

A simple model of slow extraction can be constructed by looking at the time evolution of the beam distribution in tune space, with a sink located at the resonant tune. In a chromatic extraction, where the resonance boundary depends only weakly on the betatron amplitude, one can take the momentum deviation as the x coordinate, linked via chromaticity to the betatron tune. In general, we will have:

$$\frac{\partial\rho}{\partial t} = 
\frac{\partial}{\partial x} (
D\frac{\partial\rho}{\partial x} -
v\rho
)
$$, which is the Fokker Plank equation, where D is a diffusion coefficient, i.e. RF noise and v is the coherent push from ramping the machine tune.

One may enforce a sink term where the beam is resonantly taken out, say $\rho(x=0) = 0$ . To asses the impact of ripple we set up a perturbation in the density that propagates from the resonance boundary towards the beam, in some sense reversing cause and effect and assessing the size of the perturbation via the wavenumber k of the wave. For non-diffusive case we have:

$$\rho_\epsilon = \epsilon\sin(\omega t - kx)$$. $\omega$ and $\epsilon$ are given by the power supply ripple amplitude and we want to find k, which will quantify the impact of the wave. Plugging in:

$$k = \frac{\omega}{v}$$. One can interpret the distance between the boundary and the first 0 of this wave as the size of perturbation we will see in the spill.

For the principal solution, we can solve by separation of variables and using the sinh function.

## Diffusion

When D becomes non-zero, free-travelling waves will not satisfy the equation and we resort to diffusion waves. Intuitively, this means that diffusion damps perturbation propagation. 

# Tests in PS

- First MD on original 300 ms extraction: https://cds.cern.ch/record/2827895?ln=en (pure noise, not so successful on ripple suppression, erratic frequency spectrum)
- Remarks from Hardt, proposes combined extraction (Noise band is applied only to particles near resonance, carrier frequency must be adjusted to follow magnetic ramp): https://cds.cern.ch/record/2832600/
- First MD of combined extraction at 10GeV/c (good duty factor, extraction efficiency only 50%, use of single 200MHz cavity): https://cds.cern.ch/record/2850142/
- Second MD, combined extraction at 10GeV/c (duty factor increases with noise power, at some point extraction efficiency decreases, spill macro-structure and transients at beginning and end of spill can be observed): https://cds.cern.ch/record/2850144/
- Pure stochastic extraction at 10GeV/c (several 200MHz cavities used, carrier frequency was swept, no remarks on spill quality): https://cds.cern.ch/record/2850145/
- Stochastic debunching and 10 second spill with pure stochastic extraction at 10GeV/c (a few extraction traces shown, some beam remains in ring): https://cds.cern.ch/record/2850149/
- Noise is added to the conventional 24 GeV/c extraction, which slightly increases duty factor. In fact, it eliminates the narrow-band peaks but adds wideband power through the rest of the spectrum (EBC was also tried for the first time in this MD, which yielded significantly better results): https://cds.cern.ch/record/2850150/ 


# Ideas

- The noise extraction is also reported to improve the spill quality at very high frequencies. This could be extremely useful for future experiments like SHiP. The reporting appears [here](https://www.researchgate.net/publication/44217685_Slow_extraction_at_400_GeVc_with_stochastic_RF_noise) for the SPS machine, using the 800MHz system.
- Can we compute the expansion of the velocity field? Violation of Liouville's theorem

# Links

Extraction at COSY: https://indico.gsi.de/event/4496/contributions/20772/attachments/15397/19482/Slow_Extraction_Workshop_HST_-_Aktuell.pdf

