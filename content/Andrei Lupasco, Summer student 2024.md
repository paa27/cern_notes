links: 
tags:

# TODO

- [x] #task Send Andrei some info about the repo and his arrival ⏫ 📅 2024-06-12 ✅ 2024-06-13

# Project

Final project description: https://codimd.web.cern.ch/PjlWvo94TJKMKEnNiCHpGw#

Title: Optimisation of RF techniques for improved slow extraction from the Super Proton Synchrotron

Project proposal:

Experimental users in the North Area receive long spills of particles from the CERN Super Proton Synchrotron via resonant slow extraction. Recent R&D efforts have demonstrated that Radio Frequency (RF) techniques have a large potential to substantially improve the quality of such spills. However, the modelling and optimisation of RF techniques can be challenging and computationally expensive. In this project, the student will develop an effective approach that exploits machine-learning frameworks to investigate RF techniques relevant to slow extraction, e.g. empty-bucket channelling. In particular, a surrogate model will be built to speed up the evaluation of control techniques, and finally different numerical methods will be tested to maximise spill quality.


- [x] #task Draft summer student projects 🔼 📅 2024-01-28 ✅ 2024-01-23

Option 1 (ML): Optimisation algorithms to improve the phase displacement blow-up method
Option 2 (Experimental): Continuation of KFA71 measurements
Option 3 (ML): Employing AIFeynmann to extract rules of thumb from data. One application: Study the ripple suppression/bunching capabilities of EBC and get a closed form formula
Option 4 (Theory): Develop a diffusion formalism for RFKO, trying to arrive at a formula for spill rate and ripple suppression as a function of the exciter strength.

Project: Applications of symbolic regression to accelerator physics

Project: Optimisation of RF techniques for improved slow extraction from the Super Proton Synchrotron

Project Proposal:

Experimental users in the North Area receive long spills of particles from the CERN Super Proton Synchrotron via resonant slow extraction. Recent R&D efforts have demonstrated that Radio Frequency (RF) techniques have a large potential to substantially improve the quality of such spills. However, the modelling and optimisation of RF techniques can be challenging and computationally expensive. In this project, the student will develop an effective approach that exploits machine-learning frameworks to investigate RF techniques relevant to slow extraction, e.g. empty-bucket channelling. In particular, a surrogate model will be built to speed up the evaluation of control techniques, and finally different numerical methods will be tested to maximise spill quality.

Project Training Value:

The student will learn the basics of accelerator physics and machine learning, and have the opportunity to apply it to a practical problem in the improvement of beam extraction from a synchrotron. The student will become acquainted with relevant modelling tools and characterisation techniques commonly applied for accelerators, as well as the necessary theory. The student will get a feel for what is like to work at a large-scale accelerator laboratory in a truly international environment. The student will be able to work with experts in different fields including beam physics, accelerator operation and engineering. There is plenty of freedom for the student to take initiative and make a significant contribution to CERN.


# Studies

## Report/Presentation

- Mention the next step could be to inject noise.
- Mention that next step could be to include intensity effects in model.

- Motivation/Intro: 
	- Reduce high frequency structures. You can say something similar to the abstract here: https://cds.cern.ch/record/2886026/files/document.pdf
	- Some work on reducing these structure has already been conducted in the past: https://indico.cern.ch/event/1176807/contributions/4942956/attachments/2475750/4248620/RobertoPiandani_sps_mpc24.pdf
	- In particular, reducing these structures will becomes critical with the recently approved SHiP experiment: https://ship.web.cern.ch/. SHiP will have a higher sensitivity to high-frequency structures in the spill.
	- Additionally, SHiP's spill will be ~4 times shorter than that of current experiments (from 4.8 seconds down to 1.2 seconds). Currently, the RF cavities must be kept on for 800 ms to tame the re-bunching of the beam. Rebunching phenomenon for SPS is shown here: https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.21.034401
	- The remnant 200MHz structure in the spill has been measured and can be seen in the plot below:

- Current Fixed Target cycle:
	- Explain the phase jump and bunch rotation. You can get some help from my PhD thesis: https://cds.cern.ch/record/2900716?ln=en
	- The current strategy to reduce the time structure is to wait enough time for the beam to debunch -> you can show the phase space as a function of time for one of your cases.
	- Then, the beam is slow extracted. You can show a Steinbach diagram and mention that the beam continues to debunch as it is slow extracted. Perhaps you can already introduce how you model this slow extraction process with your equation.
	
-  Alternative scheme: PDBU
	- Explain this manipulation, perhaps showing again phase space for one particular configuration, as well as what the voltage and frequency programs should do.
	- Introduce your metrics, i.e. how you will compare each scenario both in momentum and in time offset.
- Results:
	- I'd probably start with eta0
	- Then I will have the next section saying that, due to collective effects, the RF structure seems to persist for longer than the prediction to eta0. Therefore, you build effective models with lower eta...

- Conclusion and Further work
	- Include collective effects in simulation.
	- Explore using band-limited noise instead of frequency sweeps.



## Taking a look at RF beam structure in spill

dir: 1_Projects/SPS/operations/IPP_for_Matt_fast_RF_structure.ipynb

- Self-bunching
	- [Modulations at 200MHz and 1.4GHz](https://paf-spsu.web.cern.ch/meetings/2013/m08-08/SPSU_2013-08-08_TH.pdf)
	- [Modulations at 200MHz and 1.4GHz II](https://indico.cern.ch/event/212966/contributions/429115/attachments/336426/469390/Headtail_2012-10-22.pdf)
	- [High frequency impedance sources SPS](https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.21.034401)

![[image_20240823.png]]

![[image_20240823-1.png]]

![[image_20240823-2.png]]

## Basic physics simulator





## Personal info

lupascoandrei3@gmail.com


![[andrei.pdf]]

![[Transcript_official.pdf]]


## Candidate selection

[[Candidate selection Summer student 2024]]
# Resources

- AIFeynman: https://arxiv.org/abs/1905.11481
- PySR: https://arxiv.org/abs/2305.01582


# Meetings

- [x] #task Prepare resources for Andrei and organise zoom meeting 🔼 📅 2024-04-08 ✅ 2024-04-22

- [x] Tell Andrei to prepare a couple slides for the ABTEF
	- One slide about you, one slide about your project. e.g. https://indico.cern.ch/event/1409164/contributions/5922826/attachments/2843071/4970370/VAT_Project_Stephen_Sanchez.pdf

TODO (me):
- [x] Prepare tours for Andrei (RP training)
- [x] Tour de couloir
- [x] Quick chat with Francesco
- [ ] Find analytical and semi-analytical resources for bunch rotation
- [x] Correct the SPS sequence: start with max voltage (arrival at flattop and stabilisation) -> then give 200 MV voltage as free parameter

TODO (Andrei):
- [ ] Find mapping from longitudinal emittance to optimised bunch rotation parameters
- [ ] Use pyMoo for genetic algorithm
- [ ] End-to-end differentiable implementation?
- [ ] Add frequency offset as dpp kick to simulator.
- [ ] Add comparison to simply waiting the beam to debunch

## 20240822, Chat with Arthur

- [x] #task Set up parallel MD for PDBU 📅 2024-08-29 ✅ 2024-10-02
- [ ] Andrei to send frequency curve to Arthur.
- [ ] Me to perform test where I move the RF away from the beam during sloex.

## 20240802, Chat with Giulia

- [x] #task Follow up with Arthur and Giulia about adding RF noise 🔼 📅 2024-08-16 ✅ 2024-08-20

- Check with Arthur if we can program into dfrevslip.
- Can we inject limited bandwidth noise instead of having to chirp? Bartek Bielawski
	- SA.BlowUpNoise(Ampli, Phase)
	- BeamCtrl/BlowUpNoise

## 20240708, Notes during holidays

- Did you end up meeting Andrea?

Within the two param model (steps_rotate, steps_unstable):
- Is the surrogate model good enough to perform an optimization task on it directly without using the physics model? i.e. try to run your genetic algorithm on the surrogate.
	- Since there was a bug before, now you may try to reduce the size of your model and see if it can still fit the data from the physics simulator.
- How would you build a surrogate of the actual loss function that we are interested in? i.e. both the momentum piece and the time piece
	- One could try to predict the combined loss function... but it might be a more useful model if they can be predicted independently to preserve some of the physics intuition.
	- At this point, you may try to see if the two pieces of the loss function have a fundamental trade-off between them.
- What do the best solutions found by the optimiser look like? It would be good to see their phase-space configurations and compare them to the "classical" result of bunch rotation.
- I think that the parameter model performing the inverse of the surrogate model will be difficult to build, since the mapping is not one-to-one. 
	- Instead, I think we can use the surrogate model in a similar way to that which Francesco uses in his crystal paper -> as priors for a Bayesian optimisation algorithm.
	- In the beginning, you may use the physics simulator as the ground truth, but the idea would be to use the real machine at some point.
	- Check out rank-weighted Gaussian processes. 

Increasing dimensionality:
- Can you incorporate the longitudinal emittance as a parameter (controlled by bucket_area_rms)? 
	- As a rule of thumb, keep the longitudinal emittance less than 30% of the bucket area (or even a bit smaller). Otherwise, you will generate too many particles outside the RF bucket. Double check this in the phase space

## 20240618, chat with Francesco

TODO:
- [ ] Add Andrei to computing group

## 20240617, welcome

- [x] Computing resources
- [x] Communications: mattermost, email, cernphone
- [x] Logging progress: gitlab markdown/ codimd, any other tool

First test -> MOGA?

First technical task
- [ ] Scan the delays of single-harmonic bunch rotation
- [ ] Build RL pipeline for RF manipulation tasks
- [ ] Think of state variables to change it into an RL problem
- Perform double harmonic bunch rotation: plot a few phase spaces
- Figure out the two cost functions relevant to RF manip: momentum spread + time structure
- Are the two figures of merit in conflict? Try out multi-objective optimisation
- 

## 202404, resources for Andrei and chat

Lecture "Intro to particle accelerators": https://cds.cern.ch/record/2229757
Longitudinal beam dynamics:
- Lecture I: https://cds.cern.ch/record/2235809?ln=en
- Lecture II: https://cds.cern.ch/record/2235753?ln=en
- Document by Holzer: https://cds.cern.ch/record/1693322

RF manipulations I: https://cds.cern.ch/record/2882194?ln=en
RF manipulations II: https://cds.cern.ch/record/2882196?ln=en

Wilson (nice intro): https://academic.oup.com/book/11694/chapter/160647274
Wiedemann (more advanced): https://link.springer.com/book/10.1007/978-3-319-18317-6

Notes:


## 20240316, email first contact with Andrei

Initial dates proposed by Andrei: 13 weeks: 1 July to 27 September
Final dates for Summer student: June 17th

Hi Andrei,
> 
I'm your future supervisor at CERN. Congratulations on making it into the Summer Student Programme, I was actually in your shoes as a summer student in 2018. It was one of my best summers and I hope you'll have a great time too :)
> 
Let me give you a bit of context for the project that I'd like us to work on. Our group specialises in designing extraction and injection systems for circular accelerators. To get the proton beam to the experimental users, particles go through a chain of accelerators of increasing size, each covering an energy range like the gears of a bike:

![[image_20240315.png]]

In particular, the experimental area located in CERN's North Area receives protons from the Super Proton Synchrotron (SPS), which is the second largest ring at CERN. Before extraction, we can perform a variety of electromagnetic manipulations on the proton beam by using the Radio-Frequency (RF) cavities in the accelerator. This allows us to prepare the beam of protons in particular ways that help us to extract it efficiently and deliver the desired beam properties to the experiments. These manipulations can be quite tricky to optimise and are usually computationally expensive to simulate.

In the last couple years, we have been playing around with a few of these manipulations that could be useful to provide beam to a future dark matter search at CERN: SHiP (https://ship.web.cern.ch/). Up until now, we have studied these manipulations with a physics-based simulator and optimised them mostly `by hand`. In your project, the goal will be to bring in tools from machine-learning/optimisation to speed up future studies and squeeze the maximum benefit out these manipulations. I think it could be a nice project, starting from the physics simulator, moving towards a more ML-based/automated approach, and perhaps even finishing with real measurements in the accelerator if we get lucky. You will always have plenty of freedom to focus on the parts that you find more interesting.

If this sounds interesting to you, please let me know if the dates you stated in the application are the correct ones (13 weeks: 1 July to 27 September) so that HR can start to prepare your contract.

Cheers,
Pablo


## 20240116, Chat with Francesco on SUMM

- Student project to explore the power of symbolic regression algorithms:
	- Start with analytical formula from EBC ripple suppression (both small offset and big offset may be used)
	- Generate synthetic data and test different algorithms to extract the back the formula
		- Perform the same with increasing levels of noise added to data
	- Use real simulation data to extract small offset and large offset formulas separately
	- Use real simulation data to extract general formula
	- Perform the same exercise for extracted intensity and bunch length

- [x] #task Meet up with Francesco to discuss summ 2024 projects 🔼 📅 2024-01-16 ✅ 2024-01-16