tag: #theory
Links: [[Sloex]]

# Concept

The amount of turns to be extracted with 3rd integer resonance can be derived from the simple difference equation:

$$\Delta A_3 = \frac{3}{4} S A^2$$,

where the subscript indicates that the growth is for 3 turns. Based on simulation, Cornelis claimed and confirmed that the average time to get extracted is twice as much time as this formula predicts as some particles must travel along the separatrix before growing in amplitude. 

Thus,

$$N = \frac{8}{S\sqrt{\epsilon_{RMS}}}$$

The differential equation 

$$\frac{dA}{dn} = \lambda A^2$$

then explains the main dynamics where n is time in units of turns and $\lambda=\frac{S}{8}$, which can be solved to obtain

$$A(n) = \frac{1}{\frac{1}{A_0}-\lambda n}$$.  To find out whether a particle has enough time to get extracted one may simply ask... Will the particle leave the machine (head of to infinity) before it intersects the steinbach boundary? We can equate the Steinbach boundary [[Steinbach]]]:

$$\pi A^2 =  48\sqrt{3}\pi^2 \frac{dQ^2}{S^2}$$

However, we first need to be a bit careful, we will shift the x-axis so that we locate the particle initially at the coordinates $(0, A_0)$. This gives us the equation for the separatrix:

$$A(q) = -A_0 + \Delta' t$$, where q is our shifted tune and the gradient can be obtained from the stable area equation to be:

$$\Delta' = \frac{dA}{dq} = \frac{\sqrt{48\sqrt{3}\pi}}{S} \frac{dq}{dn}$$.

and we have assumed

$$q(n) = \dot{q}n$$. The equation for the amplitude growth and the separatrix can be equated and we may ask, what value fo $A_0$ will produce a single solution? i.e. both curves become tangent.

The solution we obtain is 

$$A_0 = (\sqrt{2}-1)\sqrt{\frac{\Delta'}{\lambda}}$$

There's also a solution at

$$A_0 = (\sqrt{2}+1)\sqrt{\frac{\Delta'}{\lambda}}$$
But this one is tangent to the asymptote going to minus infinity:

![[Pasted image 20220201103048.png]]

So it's not valid.

To find the ratio that stays in the machine one shall use the exponential distribution of the action. Remember that $2J = A^2$ and so

$$J_0 = \frac{(\sqrt{2}-1)^2}{2}\frac{\Delta'}{\lambda}$$
And one may integrate from [[Distributions]]:

$$\rho(J)dJ = \frac{1}{\epsilon_{rms}}\exp(-J/\epsilon_{rms})dJ$$ or we can further normalise with the change of variables $j = J/\epsilon_{rms}$ so that

$$\rho(j)\frac{\partial J}{\partial j}dj = \rho(J)dJ$$.

We finally get

$$\frac{I_{in}}{I_{total}} = \int_0^{j_0} \exp(-j)dj $$
with $j_0 = J_0 / \epsilon_{rms}$

## Cornelis' values

Cornelis actually uses slightly different expressions for the computation:

$$\Delta ' = \frac{8\pi}{k\beta}\frac{dq}{dt}$$

In order to compute the amount of beam that remains in the machine is 

$$\frac{I_{in}}{I_{total}}=\int_0^R r \exp(\frac{-r^2}{2\sigma^2}dr)$$,
with 

$$R = (\sqrt{2}-1)\frac{8}{k\beta\sigma}\sqrt{\pi\frac{dq}{dt}}$$

# My derivation

We can estimate whether the channelling will be too fast to extract by comparing the typical extraction time $\tau_{extract}$ with the typical resonance crossing time $\tau_{res}$. As a first step I will compare simply RMS values:

$$\tau_{res} = \frac{2 \Delta \delta_{rms}}{d\delta / dt_{rms}}$$

$$ 2 \Delta \delta_rms = 2 \sqrt{S^2 \epsilon_{rms}/(48\sqrt{3}Q'^2\pi)} $$

$$ d\delta / dt_{rms} = F(\Delta, \Gamma) \frac{\Delta Q}{Q' \Delta T} $$

For $\tau_{extract}$ as a first approximation we use the equation

$$\Delta A_{3} = \frac{3}{4} S A^2$$

Therefore, we can make it a differential equation and solve for the time constant of the process:

$$dA/dt = \frac{f_0 S}{4} A^2$$

We assume that the time a particle takes to reach the septum is that which it takes to get to infinity (note that the amplitude grows faster than exponential). The expression we obtain is

$$ \tau_{extract} = \frac{4}{S f_0 A_0} $$. We can take $A_0 = \sqrt{\epsilon_{rms}}$ to find a representative value.

For the PS the values are $S=70 m^{1/2}$, $\epsilon_{rms}=1.5e-6 / \beta\gamma$ m.rad. This gives $\tau_{extract} \sim 200$ turns. 

Now we can calculate the maximum speed-up factor that allows us to remain below this value:

$\Delta \delta_{rms} = 6e-4$

$Q' = 3.5$, $\Delta T = 0.4$ s, $\Delta Q/Q' = 0.006$

$\tau_{res} = 1/F 20000$ turns

Therefore we can expect that speed ups of order 100 will reduce the number of particles being successfully sped up (not necessarily extracted since particles come back around the bucket and can get extracted again).

# Finite amplitude septum and tracking in emittance

To calculate the extraction amplitude we observe the following: particles will roughly have a normalised X position of $x_{septum}/\sqrt{\beta_x}$. If the separatrix arm has no tilt, this will also correspond to the full amplitude. However, in the worst case scenario the separatrix will have a tilt of 60 degrees (Note that if we tilt it any more than this by angle $\alpha$, the next separatrix will become the extraction separatrix with angle 60 - $\alpha$). We are assuming that the triangle sides are much shorter than the separatrix arms. So, the smallest m and biggest scenarios are:

$$A_m = \frac{x_{septum}}{\sqrt{\beta_x}}, \ \ A_M = \frac{A_m}{\cos60^o} = 2A_m$$, which gives emittances (see [[Steinbach]]):

$$\epsilon_m = A_m^2, \ \ \epsilon_M = 4\epsilon_m$$.

We can convert the equation in A to an equation in $\epsilon$:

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


#  #image 

![[Pasted image 20210918122119.png|500]]



