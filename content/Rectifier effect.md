# Concept

Let $\phi$ be the spill, rate of particles extracted (dN/dt) and Q the tune of the machine. Then, to first approximation ([[Rectifier effect]])

$$ \phi = \rho \frac{dQ}{dt} \ for \ dQ/dt > 0, $$

$$ \phi = 0, \ for \ dQ/dt < 0 $$,

where $\rho$ is the particle density at the instability boundary.

This behaviour will have the effect of chopping up the extracted spill when the ripple amplitude is larger than the DC component. For a tune function of the form

$$ dQ/dt = \dot{Q_0} + 2\pi f A_f \cos{2\pi f t} $$

The spill chops for $$ A_f \geq \frac{\dot{Q_0}}{2 \pi f} $$

In the worst case scenario, where $A_f >> \dot{Q_0} /f$, the behaviour is that of a half-wave rectifier https://en.wikipedia.org/wiki/Rectifier#Half-wave_rectification. In this case the extracted spill picks up a DC component, the driving harmonic magnitude goes in half and all other even harmonics pop up. Fourier series of half-wave rectifier:

![](https://codimd.web.cern.ch/uploads/upload_80323ce7fb72cd4fb33e5b587cf54306.png)


As we can see, the rectifier effect gets 'worse' linearly with frequency. We would expect high frequencies to inevitably break up the spill. However, particles are not extracted immediately and the equation above is only accurate for ripples of frequency

$$ f << 1/\tau_0 $$,

where $\tau_0$ is the [[transit time]] of the particles, i.e the time it takes a particles to leave the machine since the moment it becomes unstable (leaves the stable triangle). In fact, particles with different tune distances $\epsilon$ and different starting locations in phase space (X, X') will have different transit times. This leads to a spread in the extraction time of particles, which smooths out the ripples. A more general form of the spill equation would then be something like

$$ \hat{L} \phi = \rho\frac{dQ}{dt}, \ for \ dQ/dt > 0  $$

$$ \hat{L} \phi = 0, \ for \ dQ/dt < 0  $$,

where \\( \hat{L} \\) is a linear operator. 

Another way to split up the behaviour would be by the condition

$$ \hat{L} \phi = \frac{dQ}{dt}, \ if \ Q(t) = max\{Q(t_i)| t_i <t\} $$.

$$ 0, \ else $$

The new condition is more restrictive. It says that we only extract particles if our tune reaches the highest value it has ever reached in the entire ramp up to that point in time. This can also make sense, since if particles are extracted in some region in Q-space, then there shouldn't be any left if I come back at a later moment in time. Here is what happens to dQ/dt and one can see that higher harmonics appear:

![](https://codimd.web.cern.ch/uploads/upload_483a64b570365ee96e8c22b722e120e4.png)

![](https://codimd.web.cern.ch/uploads/upload_e9086ea1b86a3344f8d7d47d6c91163e.png)

at some point, for high enough frequencies, a low pass filter occurs

![](https://codimd.web.cern.ch/uploads/upload_b40d5b935ca867127afeb14e9ae77cdd.png)
