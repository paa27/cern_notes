links: [[DOCT]], [[SHiP]]
tags: #paper

Voltage errors: 200 MHz -> 5%, 800 MHz cavities -> 15%
Phase errors large for 800 MHz. Look at Danilo's presentation in IPP days.

- [ ] Motivate the discrimination by time of flight case for SHiP
- [ ] Demonstrate the issues with conventional bunched beams, reference Javi's paper
- [ ] Introduce EBC with 200 MHz cavities

Mention in original paper: 

![[Pasted image 20230124165152.png]]

### Semi-analytical

- [ ] Channel width as a function of Delta/Gamma, the importance of stopband width
- [ ] Analytical formula for perfectly centred, zero stopband case (the hard limit of the technique)

### Leading results

- [ ] Meas: tomography of h16 buckets and barrier buckets (small aside about barriers)
- [ ] Ideal simulation: Tomography of EBC in PS

- [ ] Meas: bunched beam in PS transfer line
- [ ] Simulation: reproduction of bunch shape for single parameter

### Stellar result

- [ ] Meas: bunch length and bunch shape as function of Delta & Gamma
- [ ] Simulation: reproduction of this bunch shape

### After thought: losses

- [ ] Meas: loss and beam profiles in transfer line
- [ ] Simulation: transverse phase spaces as function of Delta/Gamma

For the crystal, I'd like to test if my model is good enough. For this I need to find the phase advance between the lss2 crystal and the zs. Then I will backpropagate to that location, denormalise, kick, propagate and compute losses.
- location: TECS.21602
- Phase advance: 
- crystal thickness: 0.8 mm. Source: https://indico.cern.ch/event/1194548/contributions/5093950/attachments/2562383/4417199/JAP%20WS%202022(3).pdf
- crystal operational mode: volume reflection
- nice explanation of crystal implementation: https://indico.cern.ch/event/1238463/
![[Pasted image 20230314131928.png]]

We can adjust the effective thickness of the septum to match the data!

![[Pasted image 20230314155223.png]]

![[Pasted image 20230314155232.png]]

![[Pasted image 20230314155247.png]]

![[Pasted image 20230314155253.png]]