# Formulas

$$\eta = \frac{1}{\gamma_{tr}^2} - \frac{1}{\gamma^2}$$

This is the convention from Lee, but the opposite from Wiedemann!!

# Equations of Motion

It's most general form in $\Delta t, E$ coordinates:

$$ \Delta t_{n+1} = \Delta t_n + (1/f_{n} - 1/f_{0, n}) = \Delta t_n + \eta \Delta p / p \frac{1}{f_{0, n}(1 - \eta \Delta p / p)}$$,

with $\eta = \eta(\Delta p / p)$ and

$$ E_{n+1} = E_{n} + f(t, \Delta t_{n+1})$$

(NB: Equivalent to eqs 18 and 12 in https://blond-admin.github.io/BLonD/modules/equations_of_motion.html after some rearranging and also I update time before energy instead of vice versa)

# Hamiltonians
Energy offset (Lee, synchrotron motion):

$$H = \frac{h\eta\omega_0^2}{2\beta^2E} (\frac{\Delta E}{\omega_0})^2 + \frac{eV}{2\pi}(\cos\phi - \cos\phi_s + (\phi-\phi_s)\sin\phi_s)$$

Energy offset, arbitrary waveform (Lee, barrier buckets):

$$H = - \frac{\eta}{2\beta^2 E_0}\Delta E^2 - \frac{1}{T_0}\int_0^\tau e V(\tau')d\tau'$$

Relative momentum offset:

$$H = \frac{1}{2}h\omega_0\eta\delta^2 + \frac{\omega_0 e V}{2\pi\beta^2E}(\cos\phi - \cos\phi_s + (\phi-\phi_s)\sin\phi_s)$$

Normalised (bucket height =2, area =16):

$$H = \frac{1}{2}\omega_0\nu_sP^2 + sign(\eta)\omega_0 \nu_s (\cos\phi - \cos\phi_s + (\phi-\phi_s)\sin\phi_s)$$,

$$\nu_s = \sqrt{\frac{h|\eta|eV}{2\pi\beta^2 E_0}}$$ is the synchrotron tune at 0 phase (i.e. no acceleration)

# Standard map and Chaos

In normalised coordinates (and assumming slow adiabatic change in V, E), we can write:

$$P_{n+1} = P_{n} - 2\pi\nu_s (\sin\phi_n - \sin\phi_s)$$

and

$$\phi_{n+1} = \phi_n - 2\pi\nu_s sign(\eta)P_{n+1}$$,

which is the equation of the standard map. The equation exhibits global chaos for $\nu_s = 0.39324366$ (Lee 4th edition, p. 240).

We can think of this model, as the numerical integration of the pendulum equation. From this point of view, the larger the 'integration step' $2\pi\nu_s$ the less accurate the integration of the pendulum leading at some point to chaotic structures.

The concept is related to the kicked rotator. Comprehensive explanation here: https://steck.us/dissertation/das_diss_04_ch4.pdf

Chaotic structures can be understood to arise as more and more 'buckets' from different harmonics start to overlap.

Structure close to separatrix explained here: https://cds.cern.ch/record/141934/files/3607_001.pdf

Classic paper on instabilities and randomness from Chirikov: https://www.sciencedirect.com/science/article/pii/0370157379900231

# Adiabatic condition

To consider the trajectories as closed, we require

$$\alpha_{ad} = |\frac{1}{\omega^2_s}\frac{d\omega_s}{dt}| = |\frac{1}{2\pi}\frac{dT_s}{dt}|<<1$$

According to Lee 4th ed., p.241, a value of 0.05 is small enough. 

However, contributions to the non-adiabaticity can come from other changing parameters. In general, the adiabaticity criterion is that the relative change in a parameter r must be much smaller than the relative change in time. Something like:

$$\alpha = |\frac{\frac{\Delta r}{r}}{\frac{\Delta T}{T}}| << 1$$. Another way of thinking about it is that the total change in r in one period T must be much smaller than r:

$$|T\frac{dr}{dt}| << r$$, $$\alpha = \frac{T}{r}\frac{dr}{dt}$$.

# Bucket height and area

In general bucket height H and area A are given by

$$H = 2 F Y(\Gamma), \ A=16F\alpha(\Gamma)$$
, where the factor F depends on the units chosen (it is 1 in normalised coordinates). The factor Y is given by

$$Y^2 = |\cos\phi_s-\frac{\pi -2\phi_s}{2}\sin\phi_s|$$
, where $\phi_s = \arcsin\Gamma$ and $\alpha$ is approximately given by

$$\frac{1-\Gamma}{1+\Gamma}$$

# Path dependence

## Slip factor

$\eta = \frac{1}{\gamma_{tr}^2} - \frac{1}{\gamma^2}$
For FODO lattice (Lee 4th, p. 129) $\gamma_{tr} \approx Q_x$

$$\frac{df}{f} = -\eta \frac{dp}{p} = -\eta \delta$$

If we want to explicitly expand $\gamma_{tr}$: 
$$\eta (\delta) = -\frac{1}{\gamma^2} + \sum_i \alpha_i \delta^i$$


## Momentum compaction factor(s)

The $\alpha$s from the previous equation are the momentum compaction factors and solely depend on the machine optics. The first term is given by

$$\alpha_0 = \frac{1}{C}\int \frac{D}{\rho} ds$$.

For accelerators with no chromatic corrections we have (Lee 4th, p. 232) that

$$\alpha_1 \approx \frac{1}{\gamma_{tr}^2}$$

## Amplitude effects

If we want to include both terms in momentum and in amplitude that affect the one turn time of a particle we get

$$\frac{d f}{f} = \frac{1}{\gamma^2}\delta - \frac{d L}{L}(\bar{x})$$.

Now we can get the change in path length in general, as a function of all phase space variables $\bar{x}$. The terms that exclusively depend on $\delta$ are the momentum compaction factors.

Wiedemann goes through the process here p. 289: https://link.springer.com/content/pdf/10.1007%2F978-3-319-18317-6.pdf

The main idea is to 

1. start with trajectories in a curvilinear system, where we get that the path length is

$$\int_C ds \sqrt{(1+\kappa x)^2 + y^2 + x'^2 + y'^2}$$,

where $\kappa = \frac{1}{\rho(s)}$ is the curvature in the bending dipoles.

2. Expand the square root up to a given order around the reference length $L_0$.

3. Plug in the perturbative solutions for x, y, x', y' . E. g. 

$$x = x_0 + x_\beta + \sum_i D^{(i)}_x \delta^i $$.

4. Solve for $\frac{dL}{L}$ with some simplifications.

5. The second order expression is for example given by:

$$\frac{dL}{L} = \xi (\epsilon_x, \epsilon_y) + \frac{1}{2}(<x'^2_0> + <y'^2_0> + <\kappa^2 x_0^2>) + \sum_{i=1..2} \alpha_i \delta^i$$,

where the first term is the transverse amplitude dependent term:

$$\xi = \frac{1}{4}(\epsilon_x <\gamma_x> + \epsilon_y <\gamma_y> + \epsilon_x <\kappa^2 \beta_x>)$$.

As we can see, path length becomes longer for large amplitude particles as expected. The second term comes from the reference orbit distortion (usually adjusted to the center of mass of the beam) and the third term accounts for chromatic effects. To second order we get a Hamiltonian that looks like this:

$$H = h\omega_0 [\xi (\frac{\Delta E}{\omega_0}) 
                + \frac{\eta\omega_0}{2\beta^2 E}(\frac{\Delta E}{\omega_0})^2
                + \frac{\alpha_1 \omega_0^2}{3\beta^4 E^2}(\frac{\Delta E}{\omega_0})^3]
                + \frac{eV}{2\pi}(\cos\phi - \cos\phi_s + (\phi-\phi_s)\sin\phi_s)$$
				
or in $(\phi, \delta)$:

$$H = h\omega_0 (\xi\delta + \frac{1}{2}\eta\delta^2 + \frac{1}{3}\alpha_1 \delta^3) + \frac{eV\omega_0}{\beta^2 E}(\cos\phi - \cos\phi_s + (\phi-\phi_s)\sin\phi_s)$$

```python
def quadratic_hamiltonian_de(phi, de, harmonic,omega0,
                voltage_gev, beta, e_gev,
                phi_s, eta, xi=0, alpha1=0):
    
    hk0 = xi*de/omega0 
    hk1 = eta*omega0/(2*beta**2*e_gev) * (de/omega0)**2
    hk2 = alpha1*omega0**2/(3*beta**4*e_gev**2) * (de/omega0)**3
    hk = harmonic*omega0*(hk0+hk1+hk2)
    hp = voltage_gev/(2*pi)*(np.cos(phi) -  cos(phi_s) + (phi - phi_s) * sin(phi_s))
    
    return hk + hp
```


# Synchrotron tune

The linearized synchrotron tune is given by

$$Q_s = \frac{\omega_s}{\omega_0} = \sqrt{\frac{heV|\eta_0|}{2\pi\beta^2 E}}\sqrt{\cos\phi_s}$$


# Links

- Derivation of equations of motion starting from zero, completely general: https://cds.cern.ch/record/107802/files/cern-56-25.pdf (pg. 44)
- Theory of RF acceleration: https://cds.cern.ch/record/863008