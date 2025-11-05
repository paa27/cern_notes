links: [[SPS]], [[Longitudinal beam dynamics]], [[Sloex]]
tags: #simulation #theory 


in: https://swan006.cern.ch/user/paarruti/notebooks/SPS/optics/detunings.ipynb

# Theory and basic tracking

We consider as an example the impact on path length in the CERN [[SPS]] for large betatron amplitudes, which is directly relevant for slow extraction. The longitudinal phase space bucket is deformed smoothly from the initial path dependence $dL/L(x_0)$ to that at large amplitudes just before the beam is intercepted by the septum $dL/L(x_1)$. We will calculate how big of an impact this is.

To calculate the extraction amplitude we observe the following: particles will roughly have a normalised X position of $x_{septum}/\sqrt{\beta_x}$. If the separatrix arm has no tilt, this will also correspond to the full amplitude. However, in the worst case scenario the separatrix will have a tilt of 60 degrees (Note that if we tilt it any more than this by angle $\alpha$, the next separatrix will become the extraction separatrix with angle 60 - $\alpha$). We are assuming that the triangle sides are much shorter than the separatrix arms. So, the smallest m and biggest scenarios are:

$$A_m = \frac{x_{septum}}{\sqrt{\beta_x}}, \ \ A_M = \frac{A_m}{\cos60^o} = 2A_m$$, which gives emittances (see [[Steinbach]]):

$$\epsilon_m = A_m^2, \ \ \epsilon_M = 4\epsilon_m$$.

So now we shall compute the change in path length for these two emittances. Note that this is the absolute worst case scenario, since the beam is actually growing in amplitude (and does so faster than exponential) so most of the time it stays at small emittances. For these values we get:

$$dL_m = 0.5 mm \ \ \ dL_M = 2 mm$$.

The approximate bunch length is around $\sigma = 0.4 ns = 100 mm$ , but note that the particles take several turns to leave the machine and it is the delta between the fastest and the slowest that matters.

Taking the simplified formula from [[Cornelis formula]] to estimate the number of turns it takes to extract a particle and the emittances at each step, we get that the total $dL=\sigma_L/5$, i.e. one fifth of the standard deviation in the worst case scenario where $A_{septum} = A_{M}$ and we are comparing this to particles getting extracted instantaneously. The effects would probably add in quadrature, making them even smaller. Still, they seem not negligible to some extent.

I will design a simple simulation with a non-linear drift for this. The value for $\bar{\xi} = \frac{\xi}{\epsilon}=0.0158$ in SI units. I generate a few stopbands of particles with a delta function in initial t and see what the discrepancy is in a usual extraction: 

![[Pasted image 20220427144809.png]]

The discrepancy is tiny compared to the linear spreading. The model for the non-linear drift was given by (which is non-symplectic but still preserves the total area, i.e. determinant is 1 but $J^T S J  \neq S$ so we are in the special linear group):

```python

import henontrack.objects as obj

class NonLinearLongitudinalTrack(obj.LongitudinalTrack):
    '''
    Longitudinal drift that includes higher order dependencies.
    
    Parameters:
    -----------
    
    nl_dpp: list
        n-th order dpp corrections starting at 2nd order.
    
    nl_emit_x: list
        n-th order $\epsilon_x$ corrections starting at 1st order.
    
    '''
    
    def __init__(self, length, gamma_tr, Cycle, nl_dpp = None, nl_emit_x = None):
        super().__init__(length, gamma_tr, Cycle)
        if nl_dpp is None:
            self.nl_dpp = np.array([0])
        else:
            self.nl_dpp = np.array(nl_dpp)
            
        if nl_emit_x is None:
            self.nl_emit_x = np.array([0])
        else:
            self.nl_emit_x = np.array(nl_emit_x)
            
    def track(self, Beam, step):
        dpp = Beam.get_dpp(self.cycle.p0[step])
        emits_x = 2*Beam.get_jx()
        
        linear_dffs = - self.eta[step] * dpp
        
        dpps_mat = dpp.reshape(dpp.shape[0], 1)
        powers = np.arange(2, self.nl_dpp.shape[0]+2)
        dpps_pow = dpps_mat**powers
        nl_dffs_dpp = dpps_pow@self.nl_dpp

        emits_x_mat = emits_x.reshape(emits_x.shape[0], 1)
        powers = np.arange(1, self.nl_emit_x.shape[0]+1)
        emits_x_pow = emits_x_mat**powers
        nl_dffs_emit_x = emits_x_pow@self.nl_emit_x
        
        dffs = linear_dffs + nl_dffs_dpp + nl_dffs_emit_x
        
        Beam.t = Beam.t - dffs / (self.f0[step] * (1 + dffs))
        return Beam      

```

Now let's think of adding the RF cavity so that we can see the effects coming from this non-linear contribution. In essence, as particles change their emittance during the extraction, the RF frequency gets closer or further to them, which effectively means that the bucket is drifting in $\delta$. We can quantify this by starting with the equations of motion of the non-linear system (or the Hamiltonian if you want):

$$\frac{\partial \phi}{\partial t} = \omega_{RF} (\xi + \eta \delta)$$

$$\frac{\partial \delta}{\partial t}=\frac{eV\omega_0}{E\beta^2}(\sin\phi - \Gamma)$$

and realising that the change of variables $\delta' = \delta + \frac{\xi(\epsilon_M)}{\eta}$ brings us back to the usual equation of motion. In other words, the contours get shifted by $\Delta\delta = - \frac{\xi}{\eta}$. In the SPS this number is $\Delta \delta = 1.7e-4$. The effect is small for large buckets but it can be clearly noticed for smaller ones:

![[Pasted image 20220427174629.png]]
![[Pasted image 20220427174636.png]]
![[Pasted image 20220427174641.png]]

The effect when the emittance starts to grow can be characterised by the bucket sweep formulation from [[RF Phase Displacement]]. To convert to that problem we simply notice that:

$$\frac{\partial \delta'}{\partial t} = \frac{\partial \delta}{\partial t} + \frac{\partial}{\partial t}\frac{\xi}{\eta}$$,

which gives the set of equations in the $(\phi, \delta)$ frame:

$$\frac{\partial \phi}{\partial t} = \omega_{RF} \eta \delta'$$

$$\frac{\partial \delta'}{\partial t}=\frac{eV\omega_0}{E\beta^2}(\sin\phi - \Gamma + \frac{E\beta^2}{eV\omega_0\eta}\frac{\partial\xi}{\partial t})$$

I think it could be interesting to run either a heavy simulation or a simulation with henontrack with the non-linear drift. We can see that the added term is some sort of time dependent $\Gamma'$, which would actually become a constant $\Gamma'$ if the growth in emittance was linear since (to this order):

$$\frac{\partial \xi}{\partial t} = \bar{\xi}\frac{\partial \epsilon}{\partial t}$$.

From [[Cornelis formula]] we know that this is not the case. We can derive that in fact

$$\frac{\partial \epsilon}{\partial n} = 2\lambda \epsilon^{3/2}$$, where n is the turn number (or time in units of turn number) which is much faster growth than linear growth. 
However, we might compute the average growth:

$$<\frac{\partial \epsilon}{\partial t}> \approx \frac{1}{T}<2\lambda \epsilon_n^{3/2}>_n$$,

with 

$$\epsilon_n = (\frac{1}{\frac{1}{\sqrt{\epsilon_0}} - \lambda n})^2$$.

The maximum n is computed from:

$$n_M = \frac{1}{\lambda}(\frac{1}{\sqrt{\epsilon_0}} - \frac{1}{\sqrt{\epsilon_M}})$$

If one goes through with the computation we can find that

$$<\epsilon_n^{3/2}>_N = \frac{1}{2}\frac{\epsilon_M - \epsilon_0}{\frac{1}{\sqrt{\epsilon_0}} - \frac{1}{\sqrt{\epsilon_M}}}$$.

For $\epsilon_M >> \epsilon_0$ (which is usually the case) we can reduce the expression to 

$$<\epsilon_n^{3/2}>_N = \frac{1}{2}\epsilon_M \sqrt{\epsilon_0}$$, which gives the correct units.

So finally we have,

$$<\frac{\partial \epsilon}{\partial t}> \approx \frac{2\lambda}{T} \frac{1}{2}\epsilon_M \sqrt{\epsilon_0}$$.

We can combine this with the necessary constant to get an average $\Gamma'$ that will quantify the effect in the dynamics:

$$<\Gamma'> = -\frac{E\beta^2}{2\pi eV\eta}\bar{\xi}\lambda\epsilon_M \sqrt{\epsilon_0}$$

![[Pasted image 20220428185150.png]]

For all our scenarios the bucket will become stationary and then start moving away from the beam! Very interesting. This will happen quickly and since the beam has already been bunched at small amplitudes I wonder if it will have time to debunch while it leaves the machine.

The phase space portrait can be reinterpreted as having an effective $\Gamma_{effective} = \Gamma + <\Gamma'>$:

![[Pasted image 20220428185551.png]]

# Heavy tracking

