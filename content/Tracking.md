tags: #theory #simulation 
Links: [[Transverse phase space]]


Compilation of different knowledge about particle tracking, numerical integration, maps, tracking codes, etc.

# Poisson bracket integration

Hamilton's equations say:

$$\frac{d\underline{x}}{dt} = J \underline{\nabla} H$$,

where $\underline{x} = (x, y, ..., p_x, p_y)$, J is the symplectic matrix and H is the Hamiltonian. One can use the Poisson brackets and express this as 

$$\frac{d\underline{x}}{dt} = {H, \underline{x}} = L_H \underline{x}$$,

where we have $L_H$ is the Lie derivative. The solution is obtained by integration to be

$$\underline{x} = \exp (t L_H) \underline{x_0}$$.

In practice it is really difficult to compute this exponential and the truncation destroys the condition of symplecticity (makes the system non-Hamiltonian, breaks conservation of energy, breaks Liouville's theorem).

# E. Forest stuff

link, good summary of all sympletic tracking methods: https://cds.cern.ch/record/258894/files/P00021026.pdf

Forest argues that since the global Hamiltonian of the machine is terribly complicated, highly localized (not smooth), the real machine has errors anyway, and we are not interested in the precise time evolution of particle trajectories we can replace the 'real system' by the symplectic map (integrator) and study its properties.

- [[A contemporary guide to beam dynamics]]



# W. Herr, CAS

- [[Mathematical and Numerical Methods for Non-linear Beam Dynamics]]


# Guido Sterbini, Optics

- [[Linear optics]]

# Chao, Lectures

- [[Lecture Notes on Topics in Accelerator Physics]]

# Symplectic factorisation

## Kick factorisation

The idea is to make the truncated power series maps into generalised kick elements that can be used for tracking fast for sloex. It looks like this:

![[Pasted image 20220218112532.png]]

Good summary: https://cds.cern.ch/record/399402/files/p213.pdf
- Points to reference 17 for more details. This is the original reference by Irwin, which Forest refers to as Jolt tracking. The main issues are
	- How does one choose the linear part?
	- How does one choose the number of non-linear elements?
	- More technical stuff about normal forms...

Irwin's original paper: https://www.osti.gov/servlets/purl/6778518
- Interesting reference: MacKay, Transition to chaos for area preserving maps, 1985. Mentioned for identifying chaos via residue criteria.

Irwin's algorithm can be improved by making Cremona maps and this is explained in [here](https://journals.aps.org/prab/pdf/10.1103/PhysRevSTAB.6.064001) and here: 

- D. T. Abell, [Ph.D. thesis](https://journals.aps.org/prab/pdf/10.1103/PhysRevSTAB.6.064001), University of Maryland, 1995.
- A. J. Dragt and D. T. Abell, in Integration Algorithms  
and Classical Mechanics, edited by J. E. Marsden,  
G.W. Patrick, and W. F. Shadwick, Fields Institute  
Communications Vol. 10 (American Mathematical  
Society, Providence, RI, 1996), pp. 59–85



## Symmetric factorisation

Good summary: https://cds.cern.ch/record/399402/files/p213.pdf
- Points to reference 18 for more details.

## Polynomial factorisation

link: https://arxiv.org/pdf/physics/0212098.pdf


# Links

- Basic math: https://npac2013.lal.in2p3.fr/2010-2011/Cours/AccConcepts/Integrator_handout.pdf
- CAS course on numerical tools and analysis: https://cds.cern.ch/record/2723239/files/CERN-ACC-2020-0012.pdf
- Very useful summary of available codes: https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwiA46abvon2AhU5_rsIHeoeDe8QFnoECBAQAQ&url=https%3A%2F%2Fcare-hhh.web.cern.ch%2FHHH-2004%2FTalks%2520Session%25203%2FDecking-beamcodes.ppt&usg=AOvVaw09gL44t1LNI8xc6cF1Ehf6
