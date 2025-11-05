tags: #theory 
Links: [[Transverse beam dynamics]], [[Longitudinal beam dynamics]]

# Concept

A Hamiltonian system satisfies the property that

*The distribution function f is constant along any trajectory in phase space*

This basically states that Hamiltonian flow is incompressible or

$$\frac{Df}{Dt} = \frac{\partial f}{\partial t} + \underline{v} \cdot \underline{\nabla} f = 0$$

# MIT notes

![[Bradt_on_Liouville_Theorem.pdf]]
Link: https://www.mit.edu/~iancross/8901_2019A/readings/Bradt_on_Liouville_Theorem.pdf

Any forces  encountered by the particles must be conservative and differentiable (i.e.,  “smooth”); they must not change the total (kinetic plus potential) energies of the  particles nor can they be abrupt forces such as those arising from collisions. More formally, the forces must be divergence free in momentum space (p-divergence= 0)

A “smooth” force  is one that produces an infinitesimal change in momentum $\Delta p$ in an infinitesimal interval of time $\Delta t$. That is, it is differentiable with respect to the position, momentum and time variables.

Ok, this is a stupid observation but I had never realized that force is simply the speed of momentum. $v = \frac{dx}{dt}, \  F=\frac{dp}{dt}$

Liouville's theorem is equivalent to the Vlasov equation, which can be stated as:

$$\frac{dF}{dt} = \frac{\partial f}{\partial t} + \underline{v}\cdot\underline{\nabla}f + \underline{F}\cdot\underline{\nabla}f = 0$$

This equation states that the density of phase space points remains constant as one follows a fixed number of points in time.

The equation can be reinterpreted  by looking at:

$$\frac{d}{dt}(f dx dp) = dx dp \frac{df}{dt} + f \frac{d}{dt} (dx dp) $$

The first term is zero, so the first term also must be zero, meaning that volume must remain constant, as both number of particles and density must stay constant.



# Conservation of density

from Susskind's lecture on Classical mechanics there are two ways of visualizing the phenomenon.

1. If we keep our perspective fixed on a region of phase space, whatever comes in on one side, must come out on the other side, to maintain the density in the region fixed.
2. If we follow a 'piece' of phase space (A chuck of fluid) its density must stay constant, so if it stretches in one direction it must contract on the other, for example.



