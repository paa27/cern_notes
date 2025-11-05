links: [[Momentum-driven crystal slow extraction]]
tags: #theory 

## Intro

The goal of this document is to derive basic quantities to set up a crystal-based non-resonant slow extraction, where the beam is pushed into a bent silicon crystal that provides the main kick towards the extraction channel. The machine is operated far away from resonances.

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/optics/momentum_driven_crystal_slow_extraction.ipynb
## Basic parametrisation

In the figure below, one can see the linear transverse phase space of a particle with transverse amplitude $A_i=\sqrt{\epsilon_i}$ and relative momentum offset $\delta_i$. The crystal is at a distance $\Delta x$ from the centre of the ellipse. The centre of the ellipse is given by:

$$\vec{X} = \vec{X}_0 + \delta_i \cdot \vec{D}, $$
with the closed orbit $\vec{X}_0 = [X_0, X'_0]$, the dispersive vector $\vec{D}=[D, D']$. Let us set the closed orbit to zero without much loss of generality. Then, we may distinguish two initial conditions for our beam:

$$\text{Case 1:} (\delta_i \cdot D - \Delta x)<0$$

$$\text{Case 2:} (\delta_i \cdot D - \Delta x)>0$$

In the first case, the crystal is in the outside of the beam ("positive x"), while in the second case it is in the inside ("negative x"). Let us also adopt a shifted frame of reference where $\Delta x = 0$ (you can also think of using the closed orbit knob to achieve this).

For a given ellipse, the point that is closest to the crystal is then given by:

$$ \vec{P}_i = \vec{X}_0 + \delta_i \cdot \vec{D} \pm A_i \cdot \vec{\beta}, $$

 where the top sign is for Case 1 and the bottom sign in for Case 2, and in both cases  $\vec{\beta} = [\sqrt{\beta}, -\frac{\alpha}{\sqrt{\beta}}]$, $|\vec{\beta}| = \sqrt{\beta + \frac{\alpha^2}{\beta}}$.

# Momentum stopband

As we push an ellipse towards the crystal, at some point they will make contact when the following condition is satisfied:

$$\delta_i \cdot D \pm A_i \sqrt{\beta} = 0,$$
which is shown below in a diagram (very similar to Steinbach)

(Steinbach plot)

We can re-arrange and plug in the rms amplitude $A_i=\sqrt{\epsilon}$ to yield the momentum stopband $\delta_s$:

$$\delta_s = \mp\frac{\sqrt{\beta}}{D}\sqrt{\epsilon}.$$

$$\delta_s = \mp\frac{\sqrt{\beta}}{D}A_{RMS}.$$

One may also add a thickness $2d$ to the crystal, which may be represented by an additional 'chunk' between the two regions of thickness $2d/D$, yielding the boundary equation:

$$\delta_i \cdot D \pm A_i \sqrt{\beta} = \mp d.$$




## For the SPS

Let us know compute the stopband along the SPS ring. The plot below shows such quantity, assuming a normalised emittance of 10 mm.mrad :

![[Pasted image 20231012092010.png]]
We can already derive some interesting conclusions. If one takes the total SPS momentum spread to be $\delta_b = 2\cdot 10^{-3}$:

- For a momentum-driven extraction, one wants to choose a location where $\delta_s << \delta_b$. For the current resonant extraction $\delta_s = 5e-5$, whereas the current optics in the SPS only allow us to reach $\delta_s = 3e-4$ for the non-resonant crystal extraction, which would result in a momentum ramp 6 times slower that the current one. Longitudinal noise might be a more attractive alternative in this case.

- For an amplitude-driven extraction (e.g. RFKO), one wants to choose a region where $\delta_s >> \delta_{beam}$, where $\delta_{beam}$ is the total momentum spread of the beam. This happens at low-dispersion regions, with $D=0$ being the equivalent of an achromatic machine $Q'=0$ in the resonant analogy.

# Angular stopband

We have seen that several ellipses of different emittances are simultaneously touching the crystal edge, due to their different momenta. In other words, the points of contact among all ellipses share the X coordinate, but they may have different X' coordinates leading to an angular spread. This angular spread $\Delta X'$ should ideally be smaller than the crystal's acceptance $\Delta X'_c$ (around 20urad in channelling and 170urad in volume reflection for the current SPS crystals).

We may simply express the angular spread as $\Delta X' = X'_M - X'_m$, where these two angular coordinates cover an upper and lower bound of the beam distribution, respectively. In general, for a particle that makes contact with the crystal we have

$$X_i' = \delta_i D' \pm A_i \cdot (-\frac{\alpha}{\sqrt{\beta}}),$$
where we may substitute $\delta_i = \mp\frac{1}{D}(\sqrt{\beta}A_i + d)$ to obtain:

$$X_i' = \mp (\sqrt{\beta} \frac{D'}{D} A_i + \frac{\alpha}{\sqrt{\beta}} A_i + d\frac{D'}{D}),$$

where, again, the top sign is for case 1 (crystal outside) and the bottom sign in for case 2 (crystal inside).

If one chooses two limiting amplitude $A_M, A_m$, the angular spread is finally given by:

$$ \Delta X' = (A_M - A_m)\cdot |\sqrt{\beta} \frac{D'}{D} + \frac{\alpha}{\sqrt{\beta}}|, $$
or 

$$\Delta X' = \min (\delta_s, \delta_b) \cdot |\frac{D}{\sqrt{\beta}}(\frac{\alpha}{\sqrt{\beta}} + \sqrt{\beta} \frac{D'}{D})|$$


## Alignment condition

The expression for the angular spread provides a condition to get $\Delta X' = 0$, which one can think of an analogous principle to the Hardt condition in resonant extraction. This is obtained when:

$$D' = \frac{-\alpha}{\beta} D .$$
Indeed, this condition ensures that the dispersive vector $\vec{D}$ and the 'betatronic' vector $\vec{u}$ are parallel (or anti-parallel). 

**Side Note**

The same relationship may be in fact recovered by solving:

$$\vec{D}\cdot \vec{\beta} = \pm |\vec{D}||\vec{\beta}|.$$

or by enforcing that $\tan{\arg{\vec{D}}} = \tan{\arg{\vec{u}}}$

**End side note**

An intuitive particular case of this would be $D' = \alpha = 0$, i.e. a location where both $D$ and $\beta$ are at their extreme. This case is quite interesting, especially if we find a place where both $D$ and $\beta$ are maximum. Large $D$ will help with the momentum-driven extraction by decreasing the stopband and large $\beta$ will enhance the kick from the crystal. Yes, it is also true that large $\beta$ increases the stopband, but only with the square root.

## In the SPS

We may take $A_M - A_m = \sqrt{\epsilon}$ as a reasonable estimate for a chromatic extraction and then plot the angular spread for the SPS:



# Finite angular acceptance and effective width

In one of the previous sections, we have plotted the points of contact between ellipse and crystal in a diagram similar to the Steinbach diagram, where the thickness of the crystal could also be illustrated by adding an additional chunk.

However, this diagram ignores the finite angular acceptance of the crystal, which is a critical aspect of operation.

Let's now approximate how long a specific ellipse remains within the crystal acceptance by following the simplified approach shown in the figure below:

For a given initial condition along the vertical line, the width traversed until exiting the acceptance through the top side is:

$$\Delta x = \frac{\Delta x'_c - x'_0}{\tan{\theta}},$$
where $\tan\theta = \frac{D'}{D}$ in a momentum-driven extraction and $\tan{\theta} = -\frac{\alpha}{\beta}$ in an amplitude driven extraction. Note that once again the case where $D, \beta$ are at their extreme are very attractive, since the width goes to infinity (in fact it is simply limited by the manufacturing width of the physical crystal).

### Average width

Now we may average over all initial conditions to get the effective width $\Delta x_{c}$:

$$\Delta x_c = \int_{\infty} \rho (x'_0)\Delta x dx'_0.$$
For a very simple case we may say that the initial conditions are uniformly distributed along the vertical line to get:

$$\Delta x_c = \frac{\Delta x'_c}{2\tan{\theta}}.$$

**Side note**

One may try with an exponential distribution in $A^2_i$, but this is a rough estimate anyways, so idk if there is too much to gain.

**End side note**

## Momentum-driven



## Amplitude-driven



# Transit time

Until now, we have focused on the contact point between ellipses and the crystal. This has ignored two important facts:
- Firstly, the crystals efficiency $\eta$ is not 100%, even when the particle is within the angular acceptance. In the SPS crystal $\eta_{ch}\approx 0.5$ and $\eta_{vr}\approx 0.95$
- Secondly, a particle can be anywhere within the ellipse that touches the crystal edge. Depending on its initial phase, a particle may take several turns to rotate within the ellipse and interact with the crystal. To first, approximation, if we take a densely populated ellipse, we may take a probabilistic approach and say that if a solid angle $\phi$ is within the crystal acceptance, then the efficiency is $\eta_{\phi} = \frac{\phi}{2\pi}$.





# Kick size











