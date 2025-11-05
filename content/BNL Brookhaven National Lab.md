
# Studies

## Collab opportunities with BNL

- Similar problem to be treated in xsuite and in bmad?
	- I propose that Lucy can work with Alex on octupole folding
- Kevin is interested in having a servo quadrupole, but one has to assess the impact of the local optics perturbation since the correction only happens in one location in the ring -> can be simulated with xsuite for sure...
	- In terms of analytical considerations, 
		- For very slow perturbations, the perturbation on the optics will be given by the full amplitude variation (or statistically be the rms variation)
		- For very fast perturbations, there will be no impact on the optics, but in any case, these don't need to be corrected since they don't affect the spill too much.
		- For perturbations in the order of the transit time, you will have some interesting dynamics.
- Octupole folding could be an interesting point of collaboration. We will have Mattias working on ML and non-linear beam manipulations.
	- Kevin wants to use and RL agent for corrections.
- Analytical work on EBC

Topics and points of contact:
- Octupole folding for loss reduction at septa, compare bmad to xsuite (aleksandr.gorn@cern.ch)
    
- Machine learning for octupole manipulations, starting Aug 1st (matthias.remta@cern.ch)
    
- Empty-bucket techniques, analytical work to understand certain non-linear effects
    
- Fast servo quadrupole, time-dependent perturbations on extracted beam.
    
- Dispersive component of slow-extracted beam, analytical + numerical.
    
- Machine learning for hysteresis compensation (anton.lu@cern.ch)
    
- Using beryllium for septa wires/foils (Jan.Borburgh@cern.ch, Bruno.Balhan@cern.ch)




## Visit to BNL 202406

[CodiMD](https://codimd.web.cern.ch/s4tJ5DV5SJm46AfOU-NWLQ)

Outcome of [[ICFA Mini-Workshop SX 2024]], Chat with Kevin:

Logistics: 
- Old guest number: B8580 (GUV office: 631-344-3333)
- Temp guest number: GR227362
- New guest number: B8580

Plans:
- Give a seminar about the status and progress of slow extraction R&D at CERN.
- Gather information for CERN's Future Ions Working Group by profiting from BNL expertise on ion operation.
- Visit BNL's facilities (irradiation facility for NASA, ion source, etc.) and discuss their upgrade plans for new facility (HEET).
- Meet with their team doing beam-dynamics simulation work.
- Sit in for some beam tests with ions to see how they operate the complex.
- Discuss possible collaborations, especially for beam time during LS3.

Tasks/Questions:
- Ask about the octupole configuration in the transfer line. Eliott found that he can use a single octupole to find a decent configuration
- Will HEET run with some kind of top-up injection? You could selectively extract certain energies while injecting on off-momentum buckets to prepare for the next one?
- Would you be willing to add some RFKO noise to your extraction?
- [x] #task Read through resources from Ruben about R2E 🔽 📅 2024-04-10 ✅ 2024-04-12
	- [https://youtu.be/1YNI6vywUxA?si=0T10b8XwsNgkkDIF](https://youtu.be/1YNI6vywUxA?si=0T10b8XwsNgkkDIF)
	- [https://youtu.be/LvpEddIUjf0?si=pfiSPJz2ZfLsuq9y](https://youtu.be/LvpEddIUjf0?si=pfiSPJz2ZfLsuq9y)
	- [https://videos.cern.ch/record/2299807](https://videos.cern.ch/record/2299807)
- [x] #task Submit guest request, seminar title, abstract and bio ⏫ 📅 2024-04-19 ✅ 2024-05-21
- [x] #task Arrange flights and lodging 🔼 📅 2024-04-19 ✅ 2024-06-11



### Notes from Ruben's resources

Mike Sivertz
- Neutrons can only lose energy via the strong force: nuclear scattering. That's why they are so hard to stop! Charged particles mostly lose energy via ionisation, i.e. electron displacement.
- For heavier nuclei at high energy, the Bragg curve is not nearly as pronounced as that for light nuclei such as protons. This is because fragmentation will produce a variety of Bragg curves that are averaged against each other:
![[image_20240411.png]]
- At low energy the effect is less pronounced due to less nuclear interactions -> less fragmentation
- Radiation facilities essentially operate on shoot-through method!! This is done so that they sit on the flat part of the Bragg curve where LET is more or less independent of thickness -> **Q**: but why not flattened Bragg peak like in medicine? Large dpp spread beams. Yes, they do it!
- **Q** Interest mixed beams?
- Uniformity of NSRL in the transverse plane is 2-3% RMS variation

Kevin Brown:
- HEET will provide higher energy range (but not much more than NSRL), but higher number of hours for irradiation and better spill quality is needed.


### Seminar

- Start with hi-ECN3
	- Intro to experimental program
	- Highlight issue with beam loss and activation
		- Talk about main point of activation: ZS, mention RP prediction with ML
		- Propose a first solution: changes to ZS directly.
		- Propose an indirect solution -> less beam loss
			- Summary of attempts: octu folding, difusser, half quadrupole, COSE
			- Converge on crystal shadowing, explain concept
			- Mention crystal alignment with ML
			- Why not take it further? -> concepts for septum-less SX with crystal
			- For this, we need good crystals and many crystals -> in-house production at CERN
		- But how can we know we reduced losses? 1 slide on cryogenic current comparator
	- Shift gear to spill quality. Not all protons are made equal!
		- Show the different issues across different timescales if particle rate is too high
		- Show some numbers for current spill, and highlight the importance for current experiments also (mostly NA62)
		- Mention the direct approach: power converter investigations, etc.
		- Mention the feedback approach: ML 50/100Hz correctors
		- Mention the global approach: RF techniques
			- Studies on RF channelling
			- Impact on beam loss
			- RF channelling to reduce losses ?! (preliminary)
			- RF channelling adds some high-frequency structure :( We try to minimise it
	- Alternative operational mode: RF channelling adds some high-frequency structure :) We try to maximise it.
	- Actually, all this RF stuff comes originally from the PS. Show PS tests and explain that it is a great test bed
- Shift gear to PS
	- Explain program, in particular focusing on HEARTS
	- Explain initial attempts to provide low-intensity beams (beam shaving etc.). We can't run on open loop, so RF stability is crap at low intensity!
	- We do transverse noise -> RFKO
	- Mention the possible pulsed beam tests by ENUBET
- Shift gear to medical, commonalities with both PS and SPS
	- TBC

# Meetings

