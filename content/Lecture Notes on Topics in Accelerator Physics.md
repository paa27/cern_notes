tags: #theory 
Links: [[Tracking]], [[Transverse phase space]], [[Liouville's theorem]]

Lecture notes by Chao on Lie maps, modern approach to tracking, truncated power series algebra

# Where to find them?

https://www.osti.gov/biblio/812598-lecture-notes-topics-accelerator-physics

Or I have a copy on my Zotero that I'm following.

# Notes

## Symplectic integrators with complex timesteps

Exercise 11 from Chao led me down a rabbit hole to this paper: https://iopscience.iop.org/article/10.1086/376844/pdf

- The solutions for higher order leap frog type methods lead to a set of equations for the needed timesteps. These equations accept complex solutions that give integration schemes with smaller error terms.
- We need to learn how to integrate with complex time.
- #eureka  : The drift-kick-drift model is equivalent to breaking down the hamiltonian into T (kinetic) and V (potential) terms and alternate between them to integrate particle motion! When doing something like matrix (quadrupole rotation)-kick-matrix (quadrupole rotation) we are following the classical perturbation theory approach of breaking up the integration into something we know how to solve (harmonic oscillator or the piecewise constant Hill's equation) and something we don't (higher order multipoles).
- To go back to real coordinates one can either take the total magnitude or the real part. The imaginary part solely comes from integration error, so it should be small.
- #idea : Do something with complex time integrators for accelerator tracking