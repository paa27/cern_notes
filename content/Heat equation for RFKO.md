Here I try to formalise RF knockout in the same way as [[RF Noise Stochastic Sloex]]. Note that most of this is equivalent to Wiedemann's (p. 298 vol. 2) treatment of Fokker-Plank equation for an electron beam confined to a finite aperture. The big difference is that we don't have synchrotron damping and therefore $\alpha_w=0$ so no stationary modes exist. 

- Coordinates: Intuitively, radial coordinates seem to suit best to this application, since the stable region is limited by a certain emittance. So we will work with:

$$r=\sqrt{X^2 + X'^2}, \ \phi = \arctan{\frac{X'}{X}}$$, where X, X' are already normalised coordinates and their relation to the physical position and angle can be found in [[Transverse phase space]]. As a comment, intuitively I feel like the azimuthal motion loses most of the relevance in this simple diffusion model and will be dropped initially. 

- Boundary condition: We know that now the boundary sits at some emittance value where the stable region ends. This can easily be computed from [[Steinbach]]. Here I'll just call it $\epsilon_M (\delta)$, where I know it depends on the momentum deviation from the resonant momentum. This defines my radial boundary condition, which is simply Dirichlet and also periodic in the angle variable:

 $$\psi(r=\sqrt{\epsilon_M})=0$$
  $$\psi(\phi=\pi) = \psi(\phi=-\pi), \ \psi'(\phi=\pi) = \psi'(\phi=-\pi)$$.
- Diffusion constant: From [Brownian motion](https://en.wikipedia.org/wiki/Brownian_motion) we know that the diffusion constant is given by

$$D = \frac{E[x^2]}{2n\Delta t}$$, where n is the number of dimensions. So we basically need a mean-squared displacement in r in a given interval $\Delta t$ to recover a somewhat valid diffusion constant. For the radial coordinate we have from Wiedemann:

$$D_r = \frac{1}{2} (D_x + D_p)$$. For a band-limited noise spectrum we can use the same logic as van der Meer in his seminal paper to obtain:

$$E[x^2] = \frac{k}{WT}V^2_{rms}$$. See [[RF Noise Stochastic Sloex]] for more details and perhaps a factor 2 is missing since we are in radial coordinates.

For a frequency sweep the exact derivation I need is shown in 'Comparison of experimental results with the theory of radio-frequency acceleration process in FFAG accelerators, Jones' Section IV. Sweeping through the resonance creates an amplitude growth

$$\Delta R = \frac{a}{2}\frac{f}{\sqrt{|df/dt|}}$$, where a is the kick (voltage) in units of normalised coordinates.

From 'Sources of spill ripple in the RFKO... , Noda, 2002', Appendix B, the same result can be derived. In this case Noda tells us that

$$r_n = \sqrt{\beta}|\theta\frac{\sin(n-1)\pi d}{2\pi d}|$$, where $\beta$ is the beta function at the kicker, $\theta$ the kick angle (which we can express as $V/B\rho$) n is the number of turns and d the tune distance. the rate of change (with $n-1 \approx n$) is given by:

$$\frac{dr}{dn}=\sqrt{\beta}\frac{\theta}{2}\cos(n\pi d)$$. Now we assume the resonance is crossed in a linear fashion so that $d = d_0 - \frac{dq}{dn}n$. One can plug this in, complete the square in n, do a change of variables to account for all constants and offsets and see that the results will indeed be:

$$\Delta r = \sqrt{\beta}\frac{\theta}{2\sqrt{2}}\frac{1}{\sqrt{|dq/dn|}}$$, where we have used the fact that $\int_{-\infty}^{\infty}\cos(x^2)dx = \sqrt{\pi/2}$. I'm still unsure about the factors 2 and so on...


- The differential equation: We are looking for the heat equation in polar coordinates (although it could become the Fokker-Plank if we start to make some dynamic changes like combining the noise with the quadrupole ramp). [Here](https://www.ndsu.edu/pubweb/~novozhil/Teaching/483%20Data/24.pdf)'s a very nice intro to the polar heat equation. The expression in coordinate-free form is:

$$\frac{\partial \psi}{\partial t} = \nabla \cdot(D\nabla\psi)$$. We can express it in polar coordinates:

$$\partial_t \psi = \frac{1}{r}\partial_r(r D\partial_r\psi) + \frac{1}{r^2}\partial_\phi(D\partial_\phi\psi)$$. The relevant expressions for operators in coordinate-dependent frames are found here: 

As a first model we will say that the distribution is isotropic and the diffusion force in the azimuth is 0 to keep it that way. So we can simplify to the 1-D equation:

$$\partial_t \psi = \frac{1}{r}\partial_r(r D\partial_r\psi)$$. (**Important: the area elements becomes rdr, which must be used when talking about total particles and not just the density function. This area element is encoded already in the time evolution equation.**) One can use separation of variables: $\psi  =R(r)T(t)$ and obtain the two equations to solve:

$$T' + \lambda DT = 0$$
$$r^2 R'' + r R' + (\lambda r^2 - 0)R = 0$$, where I can added that awkward 0 to make it obvious that this is the Bessel function with m=0 (no oscillations azimuthally). This makes sense since the isotropic distribution should add to zero over one revolution. The solution must be Bessel functions of the first kind, since the second kind blows up at 0 and so we get:

$$R \sim J_0 (\sqrt{\lambda} r)$$, which looks like this:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5d/Bessel_Functions_%281st_Kind%2C_n%3D0%2C1%2C2%29.svg/300px-Bessel_Functions_%281st_Kind%2C_n%3D0%2C1%2C2%29.svg.png)
Now we have the boundary condition. Basically, we admit $\lambda$ such that $J_0$ is scaled to perfectly match its (infinite) zeros $\zeta_{k, 0}$ with the zero at the boundary. Thus we get:

$$\sqrt{\lambda_k}\sqrt{\epsilon_M} = \zeta_{k, 0}$$.

$$\lambda_k = \frac{\zeta_{k, 0}^2}{\epsilon_M}$$. Remember that one must integrate with the unit area element being $dA = rdr$ to recover the actual number of particles!

**The spill is the derivative of the solution w.r.t. the radial coordinate, evaluated at the boundary of the domain**

Can probably use asymptotic expressions close to the boundary (r=R) to compute wave propagation mitigation:

![[Pasted image 20221108102620.png]]

# Detailed derivation w/ plots

dir: 1_Projects/RFKO-diffusion

Our point of theoretical departure will be:

$\partial_t \psi = \frac{1}{r}\partial_r(r D\partial_r\psi)$

with $\rho(r=R, t) = 0$ as boundary condition and with 

$$\rho_0(r) = \rho(r, t=0) \approx \frac{1}{A}\exp(-(\frac{r}{R\sigma})^2)$$
as our initial condition, where
- $A = \frac{1}{N}\int_0^R \exp(-(\frac{r}{R\sigma})^2)r dr$ with N being the initial total number of particles. This will ensure that the the area under the curve represents the number of particles as a function of time.
- The $\approx$ sign indicates that we will actually expand $\rho_0$ in terms of the basis functions of the domain up to a chosen order $i$, since $\rho_0$ itself does not satisfy boundary conditions.

To solve this equation, we will look for a separable solution $\rho = R(r) T(t)$. Then, we plug in and separate, arriving at

$$\frac{T'}{DT} = \frac{R'' + \frac{1}{r}R'}{R} = -\lambda^2$$

For now, we will assume that D is a constant, and we can therefore find time solutions:

$$T' = -D\lambda^2T \rightarrow T(t) = \exp(-D\lambda^2t)$$

For the radial component we get:

$$R'' + \frac{1}{r} R' + \lambda^2 R = 0,$$
which admits solutions of the form

$$J_0(\lambda_i r), \ \ \lambda_i = \frac{\zeta_i}{R}, $$
which are the 0-th order Bessel function with increasing oscillation "frequency", given by the position of the different zeros.

So this finally yields a solution of the form:

$$
\rho(r,t)=\sum_{n=1}^{\infty} a_n\exp(-D\frac{\zeta_n^2}{R^2}t)
$$

$$
\rho(r,t)=\sum_{n=1}^{\infty} a_n\exp(-D\frac{\zeta_n^2}{R^2}t)J_0(\frac{\zeta_n r}{R}),
$$

where $\zeta_n$ are the positive zeros of $J_0$.

Coefficients (finite $R$):

$$
a_n=\frac{2}{R^2[J_1(\zeta_n)]^2}

\int_{0}^{R} r\,f(r)\,J_0\left(\frac{\zeta_n r}{R}\right)\,dr.
$$

To get initial conditions in our case, we need:

$$
a_n=\frac{2}{A R^2[J_1(\zeta_n)]^2}

\int_{0}^{R} r\,\exp\left[-\left(\tfrac{r}{R\sigma}\right)^2\right]

J_0\left(\frac{\zeta_n r}{R}\right)\,dr.
$$
The normalisation factor $A$ can be found analytically for a bounded Gaussian to be (including the $2\pi$ factor to account for angular integral later on):

$$
A=\frac{2\pi}{N}\int_{0}^{R}\exp\left[-\left(\frac{r}{R\sigma}\right)^2\right]\, r\,dr.
$$

Let $y=\frac{r}{R\sigma}$ $\Rightarrow$ $r=R\sigma y,\ dr=R\sigma\,dy$. Then

$$
A=\frac{2\pi}{N}\,(R\sigma)^2\int_{0}^{1/\sigma} y e^{-y^2}\,dy

=\frac{2\pi}{N}\,\frac{(R\sigma)^2}{2}\Bigl(1-e^{-1/\sigma^{2}}\Bigr).
$$

So

$$
\boxed{\,A=2\pi\frac{R^{2}\sigma^{2}}{2N}\Bigl(1-e^{-1/\sigma^{2}}\Bigr)\, }.
$$


**If you assume the boundary is at infinity** (replace the upper limit $R$ by $\infty$ so the integral is analytic):

$$
\int_{0}^{\infty} r\,e^{-\beta r^2}J_0(\alpha r)\,dr=\frac{1}{2\beta}\,e^{-\alpha^2/(4\beta)},

\quad \beta=\frac{1}{R^2\sigma^2},\ \alpha=\frac{\zeta_n}{R},
$$

giving

$$
a_n \approx \frac{\sigma^2}{A[J_1(\zeta_n)]^2}\,

\exp\left(-\frac{\zeta_n^2\sigma^2}{4}\right)\
$$

(which is the $R\to\infty$ / infinite-boundary approximation to the finite-$R$ coefficients).

Finally, the spill will be given by the total flux exiting the disk, which is expressed by $- 2\pi R D \frac{\partial \rho}{\partial r} |_{r=R}$, which yields:

$$
\Phi(t)=2\pi D \sum_{n=1}^\infty a_n\,e^{-D\frac{\zeta_n^2}{R^2}t}\,\zeta_n\,J_1(\zeta_n)
$$

Simulation output for flux:
![[image_20250822.png]]
Comparison with half the diffusion coeff:
![[image_20250822-3.png]]


Simulation output for beam distribution inside stable region:

![[image_20250822-2.png]]

# time dependent diffusion coefficient

Make $D$ time-dependent via the accumulated “diffusive time”

  

$$
\Theta(t)\equiv\int_0^t D(\tau)\,d\tau.
$$

  

With your Bessel expansion

  

$$
u(r,t)=\sum_{n\ge1} a_n\,e^{-(\zeta_n^2/R^2)\Theta(t)}\,J_0(\zeta_n r/R),
$$

  

the outward flux density at $r=R$ is

  

$$
q(R,t)=D(t)\sum_{n\ge1} a_n\,\frac{\zeta_n}{R}\,J_1(\zeta_n)\,e^{-(\zeta_n^2/R^2)\Theta(t)}.
$$

  

Total outward power (unit thickness):

  

$$
\Phi(t)=2\pi D(t)\sum_{n\ge1} b_n\,e^{-\lambda_n^2\Theta(t)},\qquad

\lambda_n=\zeta_n/R,\quad b_n\equiv a_n\,\zeta_n\,J_1(\zeta_n).
$$

  

### Enforcing constant flux $\Phi(t)\equiv\Phi_0$

  

You need

  

$$
D(t)=\frac{\Phi_0}{2\pi\,S(\Theta(t))},\qquad

S(\Theta)\equiv \sum_{n\ge1} b_n\,e^{-\lambda_n^2\Theta},
$$

  

together with $\Theta'(t)=D(t)$. Hence $\Theta$ satisfies the autonomous ODE

  

$$
\Theta'(t)=\frac{\Phi_0}{2\pi\,S(\Theta)}.
$$

  

This integrates **explicitly**:

  

$$
t(\Theta)=\frac{2\pi}{\Phi_0}\sum_{n\ge1}\frac{b_n}{\lambda_n^2}\Bigl(1-e^{-\lambda_n^2\Theta}\Bigr).
$$

  

Invert $t\mapsto \Theta(t)$ (numerically, monotone), then recover

  

$$
\boxed{\;D(t)=\frac{\Phi_0}{2\pi\,S(\Theta(t))}\; }.
$$

  

### Asymptotics and feasibility

  

* **Early time ($\Theta\ll1$)**: $S(\Theta)\approx \sum b_n$.

$\Rightarrow$ $D(t)\approx \dfrac{\Phi_0}{2\pi\sum b_n}$ (approximately constant initially).

* **Late time**: the $n=1$ mode dominates, $S(\Theta)\sim b_1 e^{-\lambda_1^2\Theta}$.

Then $t(\Theta)\to t_\ast$ with

  

$$
t_\ast=\frac{2\pi}{\Phi_0}\sum_{n\ge1}\frac{b_n}{\lambda_n^2}\ (<\infty).
$$

  

As $t\uparrow t_\ast$, $S(\Theta)\to0$ and $D(t)\to\infty$.

**Conclusion:** a truly constant flux is achievable only up to a finite horizon $t_\ast$; beyond that, it would require unbounded $D$.

  

### Practical recipe

  

1. Compute $b_n=a_n\,\zeta_n\,J_1(\zeta_n)$ from your initial data.

2. Precompute $t(\Theta)$ via the series above; invert to get $\Theta(t)$.

3. Set $D(t)=\Phi_0/(2\pi S(\Theta(t)))$.

4. If you must stay within $D_{\max}$, ensure $t$ is restricted to where $D(t)\le D_{\max}$; otherwise allow flux to roll off.

Only numerical step is to invert t(theta):
![[image_20250827-3.png]]


Bathtub can be reproduced more or less, but it looks clear to me that it mostly yields the correct value only when the first term in the Bessel series dominates... Why?

![[image_20250822-4.png]]

For $\sigma = 0.333$

![[image_20250825.png]]
![[image_20250825-1.png]]
From the particles left directly:
![[image_20250825-2.png]]

Trying with chirp, instead of purely random kicks. It is very finicky in terms of the start and end tunes of the chirp, as well as the coupling to the longitudinal motion... This is the best shot I could get after a lot of tweaking:

Diffusion constant tuned by hand:
![[image_20250825-4.png]]

![[image_20250825-3.png]]
If the kick is not big enough, we leave a large piece of the distribution behind and the flux estimate is not that good:
![[image_20250825-6.png]]

![[image_20250825-5.png]]
The reason for it is that not all particles get kicked equally. In particular, a correlation remains between the time of arrival and the radius. To alleviate it, we need to reduce the correlation between sweeps, which we can do by adding a random phase shift just before every sweep (this way the rms growth will definitely add in quadrature):

![[image_20250825-7.png]]

This pretty much nails our flux and distribution (modulo some transients). Diffusion constant was obtained analytically.

![[image_20250825-8.png]]

![[image_20250825-9.png]]
The voltage bathtub falls out naturally from the formalism:

![[image_20250825-10.png]]

It yields a fairly constant flux:
![[image_20250825-11.png]]

We can slightly improve this by keeping the voltage piecewise constant (so that it does not vary per chirp) by taking the midpoint

![[image_20250827.png]]

This helps a lot!
![[image_20250827-2.png]]

# Tests

30/09/2026, 18:07

