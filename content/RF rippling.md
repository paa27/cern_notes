Resources: https://swan001.cern.ch/user/paarruti/notebooks/MedAustron/studies/empty_bucket/bucket_calculations.ipynb

[[MedAustron]] places the [[RF]] at a fixed frequency above or under the stack energy and does not use any kind of channelling between adjacent buckets:

![](https://codimd.web.cern.ch/uploads/upload_62eed11975aeb75c2753dd6066e8d8d7.png)


The phenomenon they are exploiting is the single particle transverse tune modulation through chromaticity. The ripple in tune space can be estimated by looking at the the oscillation of the hamiltonian trajectories. The oscilattion amplitude for the beam in the stack is approximately:

$$ \delta Q_a = Q' \delta_a = (-4)\cdot 4e-5 = -1.6e-4 $$



Interestingly, the beam can sample the [[RF]] frequency (since it's debunched it covers the whole machine), but individual particles only experience the RF kick once every turn. This is akin to sampling a periodic signal at the revolution frequency $f_0$. In other words, each particle can only resolve $f_0/2$ (the Nyquist frequency). For an RF with sufficiently large frequency, aliasing effects will be present. For MA, $f_{rf} = f_0 + \Delta f, \Delta f=15000Hz$. 

As a first approximation, let's assume particles have the same revolution frequency, i.e. 

$$\Delta f >> \eta\delta_a f\approx 0.38\cdot 4e-5\cdot2.4e6=36Hz$$

If we take the whole stack momentum spread (4e-3), the change in frequency is more significant ($\approx 3600Hz$). For a fixed frequency each particle will see a discrite kick given by

$$ \Delta E (t) = eV\sin(2\pi f_{rf}t + \phi) $$

However, we must discretize this as 

$$ \Delta E (n) = eV\sin(2\pi (f_0+\Delta f)n/f_0 + \phi) $$

, where n is the turn number and $\phi$ is the initial phase at which the particle encountered the RF. For a DC coasting beam $\phi$ would be uniformly distributed. The range depends on the RF frequency and the RF's initial phase $\phi = \phi_{rf} + 2\pi\Delta t f_{rf}$. For frequencies higher than $f_0$ it should cover (0, 2pi).

The energy as a function of time can be expressed as a sum and the periodicity of the sine can be used to simplify:

$$ E(N) = E_0 + eV(\sin\phi + \sum_1^N \sin(2\pi(\Delta f/f) n + \phi)) $$

Let $\delta \omega = 2\pi\Delta f/f$. By using the sum rule for sine and by making use of the tricks in this link https://math.stackexchange.com/questions/2510511/sum-of-harmonics-of-the-sine-cosine-function-fx-sum-n-1n-sinnx it can be shown that the series can be expressed in closed form as

$$E(N) = E_0 + \frac{eV}{2 - 2\cos \delta\omega}\bigg( \sin\phi \sin[(N+1)\delta\omega + \phi] + \sin[N\delta\omega + \phi] +\sin[\delta\omega - \phi] \bigg) $$.

We can further simplify this quantity:

The average energy is given by

$$ \overline{E} = E_0 + \frac{eV}{2-2\cos\delta\omega} (\sin\phi + \sin[\delta\omega-\phi]) $$

The part that varies with each turn is

$$\Delta E = \frac{eV}{2-2\cos\delta\omega}(\sin[\delta\omega N + \phi] - \sin[\delta\omega+\delta\omega N + \phi)])$$.

So that $E = \overline{E} + \Delta E$

Now we can use trigonometric identities to arrive at

$$ \Delta E = \frac{eV}{2-2\cos\delta\omega}((1 -\cos[\delta\omega])\sin[\delta\omega N+\phi]) - \sin[\delta\omega]\cos[\delta\omega N+\phi] $$.

Finally we can combine the sines and cosine into a single sine term and use the double angle identity to simplify the numerator and denominator

$$\Delta E  = \frac{eV}{2\sin\frac{\delta\omega}{2}} \sin[\delta\omega N + \Omega]$$,

$$\Omega = \phi + arctan(\sin\delta\omega/(\cos\delta\omega-1))$$

Here are the oscillations for different initial phases:

![](https://codimd.web.cern.ch/uploads/upload_84bc3768bb4b307853ea656c0723ee65.png)

Here are the oscillations for same mean energy:

![](https://codimd.web.cern.ch/uploads/upload_f36fcde7b42239246a5646d39149bb5d.png)

The 15kHz frequency of each individual particle is 'washed out' because the phases are incoherent and uniformly distributed! The amplitudes agree well with the hamiltonian approach. 

When particles are plotted in a finer scale and the time offset between them is accounted for, the correlation with the phase reveals the RF pattern:

![](https://codimd.web.cern.ch/uploads/upload_ffccd6787587cabcf7e36dabb02a3c52.png)


The x-axis (time) and the phase with respect to the RF are correlated because

$$t = \frac{N}{f_0} + \Delta t, \ \ \phi = 2\pi\Delta t f_{rf}$$,

where the initial RF phase has been taken to be 0. This seems like a way of smoothing the ripple out for free, as long as we don't care for the high frequency component, which can be made arbitrarily large by going to higher and higher revolution harmonics.

### Improvement of (not) channeling parameters

By using the operational values of the RF cavity and injecting a strong 4kHz ripple, we can test if the ripple is suppresed like we observe in measurement. Here is the FFT of the spills with RF off vs. RF on:

![](https://codimd.web.cern.ch/uploads/upload_861f6b01a536b13cb12d9011457e1616.png)

The 4kHz ripple is strongly suppressed! And the RF signature can be clealy observed in the MHz range.

## Simulations and suggestions for spill improvement

No RF:

![](https://codimd.web.cern.ch/uploads/upload_cc1ce27fb06f6d6bb82efeb5bbd0ebba.png)

Nominal settings

![](https://codimd.web.cern.ch/uploads/upload_9b5ae85945298a2f547b93b5c079ec96.png)

Possible improvements:

![](https://codimd.web.cern.ch/uploads/upload_dd6ac50323f6d3a53e69571a28ea74b7.png)

i.e. scan at 5kHz with small voltages: 0.1kV to 1kV (mean to peak)

# Empty bucket (yes) channelling

Links: [[Empty bucket channelling]]

By selecting a bucket voltage of 0.15 kV (peak to peak) and locating the bucket on energy, we can push particles between buckets if we set the correct phase to compensate for the betatron core push.

[[Transverse phase space]]:

![](https://codimd.web.cern.ch/uploads/upload_ddd014f34edac1a07e44679a2a1d34fe.png)

[[Tomography]]:

![](https://codimd.web.cern.ch/uploads/upload_db4c26fa3cabd9db88a09847f8c6baa5.png)


[[Hamiltonian]]:


![](https://codimd.web.cern.ch/uploads/upload_fbd917ce7e5c3f9294647e05bee6259a.png)
