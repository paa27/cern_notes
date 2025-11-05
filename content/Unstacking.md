tags: #theory 
Links: [[RF]], [[Sloex]]

# Concept

An RF is used to grab pieces of the stack and locating them closer (or guide them into) the resonance. It's the opposite of [[stacking]]. It was originally proposed by Hardt to be used in LEAR in its unbunched form to produce long spills. [[PIMMS]] later proposed it in its bunched form.

# Links

Original paper from Hardt: https://cds.cern.ch/record/322574/files/197906039.pdf

# Notes

- This method can be used for ultraslow [[Sloex]]. The stack can be broken up into several pieces and each of them extracted individually.
- There are challenges with the adiabatic nature of the process if one sweeps too fast.
- $T_e$ is the length of the fictitious constant spill that yields the same amount of accidental coincidences as the actual spill of length $T_s$:

$$T_e = D T_s$$,

where D is the [[Duty factor]].
- To keep the sweeping reasonably adiabatic, Hardt proposes to keep the number

$$ \frac{\alpha^2}{\Gamma} = (\frac{A}{16M})^2 \frac{2\pi\eta f_{RF} T_{sweep} }{p \Delta p_{total}} $$,

where $\alpha$ is the area factor, $\Gamma$ is the stable phase of the bucket, A is the beam momentum area $2\pi\Delta p_beam$, M is the number of sweeps and $\Delta p_{total}$ includes the margins to ramp up and down the voltage. (Note that the entire calculation is in p and not dpp).



# #image

![[Pasted image 20210917185050.png|500]]