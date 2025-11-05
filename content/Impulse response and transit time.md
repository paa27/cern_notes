# Sources

PIMMS 1,
M. Pari's thesis,
Marcel Gyr, measurements of SPS transfer function #measurement 

Calculations in personal SWAN notebook

# Goal

To develop a quick, semi-analytic method to explore transfer functions of slow extraction process using elementary strips presented by Pullia in PIMMS. 

#idea use two gaussian pulses for the spike and the pulse instead of a delta function and a square wave.

# [[Rectifier effect]]

The slow extraction process suffers from a rectifier effect, when the ripple amplitude exceeds the DC component of the spill.

# System identification with impulse response

We are interested in the frequency response of the new equation and how this can lead to smoothing. We expect the behaviour to give rise to some sort of low-pass filter effect, which has been observed in the literature before.

Transfer plots (log amplitude vs log frequency) show a second order low pass filter effect in the SPS (Gyr). As ripple amplitude increases into the non-linear regime, the order of the filter increases as well (M. Pari). 

A feature that characterizes a linear ODE is its impulse response . The impulse response S(t) is the output of the system when the input or forcing term u(t) is the dirac delta function https://en.wikipedia.org/wiki/Impulse_response. For our case, the 'forcing term' is the tune ramp:

$$ \hat{L}S(t) = u(t) = \frac{dQ}{dt}(t) =  \delta(t) $$.

The nice thing of obtaining the impulse response is that in a linear time invariant system we can predict the output $\phi(t)$ to any input dQ/dt(t) to be given by

$$ \phi(t) = \frac{dQ}{dt}(t)*S(t) = \int_{t_0}^{t_f} \frac{dQ}{dt}(\tau) S(t-\tau) d\tau $$

In other words, we decompose any input into an infinite succession of delta functions weighted by a given amount. Therefore, the output is simply a weighted sum of the impulse response (or the convolution if we want to be more mathy). 

It is interesting to note that when
- $S(t)=\delta(t)$ (Diract delta). 'Very slow ripples': we recover a derivator circuit. Ripples pass unaltered and their magnitude is proportional to the frequency.
- $S(t) = \Theta(t)$ (Heaviside function). 'Very fast ripples': we recover an integrator circuit. Ripples are 'averaged out' over one period. 

In reality, we will lie somewhere between these two behaviours, plus the effect of the rectifier. So we expect to have a piecewise impulse response with \\(S(t) = 0\\) when the input is 'rectified' and S(t) being some other function when not.

Moreover, the transfer function is simply given by the Fourier transform of the impulse response (for linear systems).


## Derivation of impulse response

We want to find what kind of spill we extract when the stable triangle recedes a tiny amount, just enough to extract an infinitely thin strip of particles. In other words:

$$ \frac{dQ}{dt} = \delta Q \delta(t) $$,

so that $$ Q_{t>0} = Q_0 + \delta Q $$.

![](https://codimd.web.cern.ch/uploads/upload_a87bdb0bf2d07d12dbf5f4cbbed5aaf4.png)


In a truly linear circuit one can set $\delta Q$ = 1 without any remorse, but in slow extraction we need to stay within $\delta Q$ << 1, if we don't want our entire model to break. This shouldn't be an issue anyway since stacks are typically O(1e-3) in tune spread.


I'm being sloppy with positive or negative signs, but we want to choose everything so that the stable region shrinks, i.e. we get closer to the resonant tune. When the region expands this corresponds to the 'rectifier part' of the equation, where the impulse response is S(t) = 0.


Pullia derives an approximation of the impulse responses in PIMMS 1, section 4. Here I summarize the gist of the derivation with the main formulas and the main approximations.

---------

**NOTE**: I rushed this section a bit. It will probably be unclear, plus it's the most involved one.

1. Particles have different transit times depending on their tune distance $\epsilon = 6\pi dQ$ and their position in phase space. Their journey to the septum can be split into the journey along the separatrix arm + the journey along the edge of the stable triangle. If we consider the vertical edge we can get away just with the X' dependance. We also need to adopt the Kobayashi formalism of taking the 3-turn time as the fundamental time interval. The transit times are of the form

$$ \tau = \tau(\epsilon, X') $$

![](https://codimd.web.cern.ch/uploads/upload_734c9d0b2e5ae10e19588bd3fef1d175.png)


2. When the separatrix recedes a little bit, the line density that is exposed to the unstable region has a particular shape. In general, particles travel slower close to the unstable fixed points (think an overshot pendulum barely passing through the upside-down portion of its journey), so we expect a higher density of particles near those and a smaller one in the center. If we focus on the 'vertical edge' again, this density only varies with X', because X=constant.

$$ \rho_l = \rho_l(X') $$

![](https://codimd.web.cern.ch/uploads/upload_bd188ee65a24a08ee957949ec0f11be5.png)


3. However, as time passes and the triangle gets smaller, we must also consider how the transverse distribution affects the line density. For example, a gaussian distribution has way more particles at the 1-std deviation mark than at the 4-std mark. 

$$ \rho_T = \rho_T(\epsilon) $$ 

- For a gaussian, the transverse density is given by

$$ \frac{\sigma^2}{\epsilon_0^2}\epsilon\exp(-\sigma^2\epsilon^2/(2\epsilon_0^2))$$

4. By combining the line density and the radial density we get an expression for the typical band profile that leaves the machine at a given instant.

![](https://codimd.web.cern.ch/uploads/upload_3b3dc627b92c639212c84344a787ab0a.png)


$$ \phi_{impulse} = S(t) = 
\int_\epsilon S(t, \epsilon) \rho_T(\epsilon) d\epsilon $$

5. If the emittance range stays constant (momentum extraction instead of amplitude extraction), this band accounts for the whole spill (ignoring the stack edges). Otherwise, the impulse response will be time dependent

6. Pullia ends up approximating each constant  \\(\epsilon\\) strip, i.e. \\(\rho_l \\) by a time delay + dirac delta function + a rectangle. Conceptually, this comes from the smallest possible transit time \\(\tau_0\\) (trajectory along the separatrix arm only) + dense region near the fixed point + the more evenly spread region in the rest of the separatrix. The spread \\( \Delta \tau \\) is actually around \\(\tau_0\\) (see Pullia), meaning that the slowest particle takes roughly \\(\tau = 2\tau_0\\). Both the delta function and the rectangle have a similar amount of particles (half of the strip). Therefore:

$$ S(t, \epsilon) = \frac{1}{2} [\delta(t-\tau_0) + unif(t-\tau_0 ; \tau_0)] $$

with unif is the uniform distribution given by

$$ unif(t, \Delta T) = 0, |t - \Delta T/2| > \Delta T/2 $$
$$ unif(t) = \frac{1}{\Delta T}, |t - \Delta T/2| \leq \Delta T/2 $$,

where \\(\tau_0(\epsilon)\\) is the smallest transit time. This quantity depends on the tune distance. Here is a sketch of the elementary strips for two different tune distances

![](https://codimd.web.cern.ch/uploads/upload_95395a2c4fe9ea18d588124531824214.png)



## Steps to get the effective dQ limits for a gaussian

We equate the phase space ellipse area to the sloex triangle area for a given $\sigma, \it{\epsilon_x}, S$:

For ellipse: $A = \sigma^2 \it{\epsilon_x}$, for triangle: $A = \frac{4\sqrt{3} (6\pi dQ_{max})^2}{3S^2}$.

Therefore $dQ_{max} = \sqrt{\frac{3S^2\sigma^2\it{\epsilon_x}}{4\sqrt{3}(6\pi)^2}}$

For the minimum tune distance, we will need to choose a positive non-zero value, as transit time approaches infinity for 0 tune distance. This is ok since a 2d gaussian doesn't have many particles for a small ring around 0. I chose minimum dQ to be within the limits Pullia recommends in his derivation (he makes some assumptions to simplify expressions).

# Simulations

I use Michelangelo's Henon map results as a benchmark to see if I get similar answers, since I know those are with good agreement with experiment at least for the SPS up to 200 Hz

file:///tmp/mozilla_sotal0/sim_quad-1.png![](https://codimd.web.cern.ch/uploads/upload_2abbd8d25659c2e04166a5610d46ff23.png)

Parameters:

![](https://codimd.web.cern.ch/uploads/upload_86e796fb44170938d201a4a800776462.png)


## Linear response:

In this regime dQ/dt > 0 always. In fact, for the approximation of the impulse response, Pullia assumes dQ/dt = <dQ/dt>, but also shows that the answer is quite insensitive to dQ/dt, as the term is inside a logarithm.

MA impulse response for gaussian. 'Band' is the impulse response.

![](https://codimd.web.cern.ch/uploads/upload_7f587dbd127a73b25d4d27d1bb46f92a.png)

mean time = 490
std time = 380

MedAustron TF from Fourier transform:

![](https://codimd.web.cern.ch/uploads/upload_2dd3db531c1a69004478bfd150e5b19c.png)

Same plot including also the spike and band FTs

![](https://codimd.web.cern.ch/uploads/upload_e7da25f23afb227a3afeabeedaa80bc2.png)



[[SPS]] TF from Fourier transform:

![](https://codimd.web.cern.ch/uploads/upload_edf2edd1df983ee9fe1ba694a43358e8.png)




The transfer function shows good agreement in terms of the placement of the pole and the slopes! We expect the MA model to do better, because Pullia's estimations for transit times rely on static parameters, meaning that for example the change in stable triangle area should be small compared to the transit time. This is quantified by

$$ \frac{\dot{\epsilon}}{\epsilon^2} << 1 $$. For the [[SPS]] I had to push this number to 0.1 to get a 'decent' impulse respons shape. Perhaps one could expand everything to higher orders in Pullia's work to get better approximations or simply compute transit times numerically by running a quick simulation like the one by Michelangelo in his thesis (pg. 70, 71).



-----------------

Verification with single frequencies and and white noise convolutions (We will need convolutions for the non-linear treatment of the model, so they'd better work!). I left frequencies w.r.t the revolution frequency so that one can appreciate in relative terms the frequency response.

I also include what happens when the transverse distribution is uniform. The low pass filter becomes of a smaller order!

[[MedAustron]]:

![](https://codimd.web.cern.ch/uploads/upload_c0fffcb149678306b2f0183dd6f2d0bc.png)

[[SPS]]:

![](https://codimd.web.cern.ch/uploads/upload_80ffb36428a62ec9a2c210cc3380322a.png)

----------------

What happens when we change the resonant sextupole, for example? This was one of the studies in Michelangelo's thesis, as we expect a smaller resonant sextupole to help ripple suppresion...

In [[MedAustron]], nominal S = 29. Let me change it to 100. Immediately, the impulse response is way sharper:

![](https://codimd.web.cern.ch/uploads/upload_06da2b6cd08772165043cea164e4295e.png)

Mean time:190.77029218918858
Std time:166.04503352220388

If we compute the new linear transfer function:

![](https://codimd.web.cern.ch/uploads/upload_2f9e18dfd59ecdb4f205a4322aab0874.png)

Old tf with nominal value for comparison:

![](https://codimd.web.cern.ch/uploads/upload_2dd3db531c1a69004478bfd150e5b19c.png)

The maximum has moved from 1kHz to 2kHz and the maximum amplitude has increased from 3e-3 to 8e-3! These are the same qualitative effects that Michelangelo sees in his SPS scan (Note that he also scans the chroma, which I kept constant): 

![](https://codimd.web.cern.ch/uploads/upload_1691929ea6905fa8bea236593e048968.png)



## Non Linear response

The next step is to incorporate the rectifier effect in order to take a look at the non-linear ripples. We follow this procedure (for individual frequency scans. Remember we are non-linear now! No superposition):

1. Choose a ramp in Q(t) with fixed \\(\dot{Q_0}\\) and fixed \\(A_f\\):

$$ Q(t) = \dot{Q_0}t + A_f \sin(2\pi f t) $$

2. The input to our model is actually dQ/dt, so:

$$ dQ(t)/dt = \dot{Q_0} + 2\pi f A_f \cos(2\pi f t) $$

3. We rectify the input.

4. We convolve with the impulse response.

5. We perform the FFT and compare amplitudes.

### dQ/dt rectifier

Our first way of rectifying is by using dQ/dt. If dQ/dt>0 the input is unchanged. Otherwise it is set to 0.

Non-linear transfer function for MA-like model:

![](https://codimd.web.cern.ch/uploads/upload_50cc545ca96ddf995f89a0307cdccc98.png)

The legend shows the frequency at which the spill would break up for that specific amplitude, i.e. when the rectifier effect should become apparent. That's the exact moment when the transfer function 'departs' from the linear one.

### maxQ rectifier

There is another way of rectifying the signal that we have mentioned before:

$$ if \ Q(t) = max\{Q(t_i)| t_i <t\} $$, instead of $$ if \ dQ/dt > 0 $$.

Transfer function for MA-like model

![](https://codimd.web.cern.ch/uploads/upload_e1b20f299e113d7dd580fcc2e9d9e2ab.png)



### What do the rectifiers mean?

We can think of these two rectifiers as limits for the real behaviour. The dQ/dt rectifier assumes that we ALWAYS have particles to extract as long as we are moving into the stack. the maxQ method assumes that we NEVER have particles to extract if we have already traversed that part of the stack in the past. The reality will lie in between due to the phenomenon of recapture. A certain proportion of particles will be recaptured and, in  general, there will be 'some' particles to extract when moving into the stack. We should expect that at the limits 

-  ($f<< 1/\tau$), the effect is a maxQ rectifier, since particles have time to leave the edge of the unstable triangle before it comes back to recapture.

- ($f>> 1/\tau$), the effect is a dQ/dt rectifier, since very few particles leave time to escape in the ripple period. However, we would probably need a rescaling factor to account for the decrease in 'absolute' number of particles extracted.

In our case, looking at the impulse response, most particles stack between ($\tau$) = 100 and 1000 in units of 3-turn time (very roughly!). So we have some limits set by this at f = (1e-3, 1e-2). Therefore one might expect that f=1e-4 should be pretty much a maxQ effect and f=1e-1 a dQ/dt effect. For example, the 'flattening' of the non-linear transfer functions at small frequencies (in control theory they would say that 'the zero disappears') is an apparent effect in the maxQ rectifier graph in the relevant domain f = (1e-5, 1e-3-ish):

![](https://codimd.web.cern.ch/uploads/upload_5f290067733e250ea4fcb2612f4627d7.png)



# Is it an LTI?

LTI (Linear Time Independent) circuits are convenient to work with. In fact, the whole concept of a response being the convolution of impulse response with the input assumes linearity and time independance. Effectively we are setting up a weighted sum over all times!!

One could potentially deal with time dependance by finding a more general impulse response (or Green's function) of the form

$$ S(t-\tau, \tau)$$.











