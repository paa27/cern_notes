links: [[Sloex]], [[ripple]], [[Duty factor]], [[SPS]]
tags: #theory #paper

#author : Marcel Gyr
url: https://cds.cern.ch/record/199487/files/CM-P00061460.pdf

#idea : remove peaks of the transfer function before fitting.

# Noise estimation of TF

If we assume that the input from our magnets is white noise into the tune (except for the strong harmonics), then we can compute the noise density from the spill measurement. If the noise density is given by $N_0$, then the measured output noise power density is

$$S(\omega) = \frac{N_0}{2} H(\omega)H^{*}(\omega)$$,

where H is the transfer function and the factor half comes from the fact that we are accounting for both positive and negative frequencies in H. We can estimate $N_0$ by assuming that H does not dissipate power at some low enough frequency interval $\Delta\omega_0$ and thus solve

$$N_0 = \frac{1}{\Delta \omega_0} \int_{\Delta \omega_0}X(\omega)X^{*}(\omega) d\omega$$

