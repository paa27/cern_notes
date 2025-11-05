tags: #theory #simulation 
Links: [[Tracking]]

Full title: Mathematical and Numerical Methods for Non-linear Beam Dynamics
link: https://arxiv.org/pdf/2006.09052.pdf

Note: This is a brilliant intro to advanced topics such as normal forms, Lie operators, Hamiltonian.

- 'A sad and dismal story in accelerator physics is the definition of the emittance'. #funny
- 'It is common practice to use q for the coordinates when Hamiltonian and Lagrangian formalisms are used. This is deplorable because q is also used for particle charge.' #funny 
- Good derivation of the [[Hamiltonian]] provided.

- [[Transverse beam dynamics]]:

![[Pasted image 20210930120448.png]]
![[Pasted image 20210930120506.png]]

- n-th order [[Multipole]]:

![[Pasted image 20210930120602.png]]

A few remarks are required after this list of Hamiltonian for particular elements.  
- Unlike seen in many introductory textbooks and lectures, a multipole of  
order n is not required to drive a nth order resonance - nothing could be  
more wrong !!  
- In leading order perturbation theory, only elements with an even order (and  
larger than 2) in the Hamiltonian can produce an amplitude dependent tune  
shift and tune spread.
- Poincare mark a paradigm shift from the old classical  treatment to a more modern approach. The question of long term stability of a dynamic system is not  answered by getting the solution to the differential equation of motion, but by the determination of the properties of the surface where the motion is mapped out.

Hill's equation is of the form

$$\frac{d^2 x(s)}{ds^2} + K(s)x(s) = 0$$,

where K is a periodic function $K(s) = K(s + C)$ and can be expressed as

$$K(s) = a_0 + \sum_0^\infty \cos(2 n s)$$.

Instead of solving the ODE directly, we will focus on a map driven approach, since we only care about certain locations in the machine and are mainly concerned with the general properties of the surface in which the motion happens.

A map transports the phase space coordinates from one location to another. A particularly important map is the one turn map $M_C$, which transports one period:

$$x_{s+C}= M_C x_s$$

There is an invariant of motion, the action:

$$x^T M_C x = J$$.

Also, the map will have an eigenvector associated with the eigenvector 1, and this is the closed orbit (i.e. a fixed point):

$$x_{co} = M_C x_{co}$$

We have two tasks:
1. Compute the map
2. Analyze the map

## Normal forms

A normal form is a transformation that converts the initial map into a 'simple' map such as a pure rotation. We are looking for the transformation A such that

$$R = A M A^{-1}$$.

Note that A contains the structure of the motion. In linear theory it is specified by the twiss parameters. 

The eigenvectors of the rotation matrix are $\lambda_{\pm}=  \exp(\pm i \Delta \mu)$

## Action-angle variables

See [[Transverse phase space]]

## Taylor maps

We can compute the map by expanding a Taylor series around the equilibrium orbit.

$$x_i = \sum_j R_{ij} x_j + \sum_j \sum_k T_{ijk} x_j x_k + ...$$.

The issue with this approach is that the map is not symplectic in general. For symplecticity we need the Jacobian $J _ij= \frac{\partial x_i}{\partial x_j}$ to satisfy the relationship:

$$J^T S J = S$$, where S is the symplectic metric.

We can symplectify a transformation $M_{NS}$ by adding a piece of the next order:

$$M_{S} = M_{NS} + \epsilon^N M_{\epsilon}$$,

so that the accuracy remains on the same order but the physics are restored.

## Symplectic integrator

We can construct a symplectic integrator by concatenating drifts and kicks. The drift-kick-drift method is a second order symplectic integrator and it is equivalent to the leap-frog method. It is is given by

$$x_L' = x'_0 + L f(x_0 + \frac{L}{2} x_0')$$
$$x_L = x_0 + \frac{L}{2}(x_0' + x_L')$$,

where $f(x) = \frac{\Delta x'}{\Delta s}$ is the thin kick.

To show that it is in fact symplectic one has to simply compute the Jacobian. To show that it is second order plug in $x'_L$ into $x_L$, expand f in a Taylor series and compare it to the actual Taylor series formula. The error will be 3rd order.

Yoshida ( #author ) showed that one can construct a symplectic integrator of arbitrary order with the recursive relationship

$$S_{k+2} = S_{k}^1 S_{k}^0 S_{k}^1$$,

where the superscripts specify the constants for the kicks and drifts and can be found in the original reference. The symmetry of the integrator makes sense and can be seen as the need to preserve time reversibility.

## Lie Maps

Lets define the Poisson bracket by

$$[f,g] = \sum_i \frac{\partial f}{\partial x_i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial x_i}$$.

Then we can express Hamilton's equation as

$$\frac{dx_i}{dt} = [x_i, H], \frac{dp_i}{dt} = [p_i, H]$$.

We can see that the Hamiltonian is the generator of time translations. Therefore, if the Hamiltonian doesn't change with time $\partial_t H = 0$ f is an invariant of the motion iff

$$[f, H] = 0$$.

We can define the Lie operator as:

$$:f:g = [f, g]$$

and can further define a Lie transformation given by

$$\exp(:f:) = \sum_n \frac{(:f:)^n}{n!}$$.

With these tools we can see that Hamilton's equation has the solution

$$x_1 = \exp(-s:H:) x_0$$.

More in general for non-constant Hamiltonian we may say that the solution is

$$x_1 = \exp(-:F:) x_0, \ F = \int_s H(u)du$$.

We should see these objects as the generalization of the matrix linear treatment to the non-linear realm.

An important concept is that of the effective Hamiltonian, which relates to the one turn map:

$$M_C = \exp(-C :H_{eff}:)$$.

## Concatenation of maps

if $[f,g]=0$ then we can use the identity 

$$\exp(:f:)\exp(:g:) = \exp(:f+g:)$$.

Otherwise, one must use the Baker-Campbell-Hausdorff identity. if one of the contributions is much smaller than the other one, the BCH (which has infinitely many terms) can be truncated at first order.