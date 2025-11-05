links: [[Sloex]], [[BDF]], [[Longitudinal beam dynamics]], [[Transverse beam dynamics]]
tags: #paper

[[Notes on DPhil corrections]]


# JAI note



In my research, I worked on the delivery of 400 GeV protons from the CERN Super Proton Synchrotron (SPS) to the experimental users in CERN's North Area. Specifically, I explored a new slow-extraction scheme to provide a one-second proton spill to the recently approved SHiP experiment. SHiP will search for feebly interacting long-lived particles, requiring unprecedented yields achievable only with an increase of protons on target per year and optimised spill quality. My work investigated the use of radio-frequency manipulations to address some of the beam-dynamics challenges arising from such a request . My findings were additionally leveraged to improve the current performance of the SPS and have sparked interest in the medical community, where similar techniques are used in the context of cancer therapy.


# Notes for viva

- Understand SHiP, HIKE and SHADOWS better
- Giuliano Francetti

## Giuliano Franchetti

- Space charge
- Non-linear beam dynamics


## CERN accelerator complex

- LINAC4 energy: up to 160 MeV


## General particle physics

![[image_20240304.png]]

K+ = u sbar
pi+ = up dbar

## SHiP

- Combinatorial background: If I need to find the daughters b,c such that a=b+c, which b and c do I choose from the sea of options?
- Veto: discard the events that are considered as noise by applying cuts on timing, momentum, energy
- Occupancy: how often a pixel/part of detector is being triggered, which might lead to not counting some events -> pile-up.
- Reconstruction: in order to reconstruct a track, one needs to have a time-resolved 2D or 3D measurement of a particle track.

![[image_20240303-2.png]]

Searches are conducted via two main modes:
- Scattering signatures on the scattering detector: here it's mostly light dark matter and neutrino physics
- Decay modes by tagging particles after the decay volume. This is used to reconstruct the vertex coming from the HS particle.

SHiP and the associated SPS Beam Dump Facility is a new general-purpose experiment proposed at the SPS to search for "hidden" particles as predicted by a very large number of recently elaborated models of Hidden Sectors which are capable of accommodating dark matter, neutrino oscillations, and the origin of the full baryon asymmetry in the Universe. The experiment is design to search for any type of very weakly interacting long-lived particles, among which are found e.g. heavy neutral leptons, dark photons , dark scalars, axion-like particles, and light supersymmetric particles - sgoldstinos, etc, as well as different types of Light Dark Matter.The high intensity of the SPS and in particular the large production of charm mesons and photons with the 400 GeV proton beam allow a comprehensive search at the MeV-GeV scale over many orders of magnitude in coupling. The detector incorporates two complementary apparatuses which are capable of searching for hidden particles through both visible decays and through scattering signatures from recoil of electrons or nuclei. Moreover, the facility is ideally suited to study the interactions of tau neutrinos.

![[image_20240303-1.png]]

## NA62

link: https://na62.web.cern.ch/Home/NA62Detector.html

NA62 initially proposed to measure the very rare kaon decay K+-> pi+ nu nubar at the CERN SPS to extract a 10% measurement of the CKM parameter |Vtd|.  
The experiment aims to collect about 80 K+-> pi+ nu nubar events at the SM prediction with a signal to background ratio of 10:1 in two years of data taking.  
 

We are using 400 GeV/c protons from the SPS to perform the experiment.  
There are several challenging aspects for this experiment. They include:

- Performing tracking at 1~GHz total rate, 40 MHz/cm2, within a minimal material budget, minimal detector dead-time, and excellent time resolution ( 150 ps).
- Achieving positive kaon identification in a high rate environment by means of a differential Cherenkov counter insensitive to pions and protons with minimal accidental mistagging.
- Constructing and operating hermetic photon vetoes to provide a pi0 rejection of 108.
- Achieving a muon rejection of at least 105 using a magnetised iron/scintillator detector.
- Achieve a two or more standard deviations pi/mu separation up to 35 GeV/c momentum by means of a RICH counter.
- Performing redundant measurement of the momentum of the incoming K+ and outgoing pi+ for suppression of the tails in the reconstruction of the missing mass for two body decays.
- Vetoing the charged particles coming from three and four body kaon decays.
- Minimizing the accidental activity from non-kaon decays (e.g. muons from the proton dump and tracks coming from pion and kaon decays occurring upstream of the decay region).

![[image_20240303.png]]

## HEARTS/CHIMERA

- LET is essentially $dE/dx$ and will trace out the same curve as those shown for medical therapy with the Bragg peak.
- In radiation to electronics it is usually expressed in units of MeV cm^2/mg :The units of measurement arise from a combination of the energy lost by the particle to the material per unit path length (MeV/cm) divided by the density of the material (mg/cm³)


# Acknowledgements

- Phil, Matt
- ABT: francesco, yann, eliott, rebecca, elli, 
- Friends: ali, victor, soph, 
- Flatmates: hannah, anabel, jess, 
- Flatmates: Karl, Alex, Paula and Joelle

I would like to start by thanking by supervisors Philip Burrows and Matthew Fraser. Phil gave me the opportunity to join the programme at Oxford and was onboard with the project I proposed. I particularly appreciate his trust during my stay at CERN, while still efficiently giving me the necessary resources and feedback. Matt essentially taught me all I know about doing research. I am extremely grateful for his guidance,which always struck the perfect balance between encouraging crazy ideas and converging on impactful applications.

I would also like to thank my colleagues from CERN. From the ABT-BTP section, Francesco Velotti and Yann Dutheil helped me a lot in setting up simulations and measurements, my office-mates Eliott Johnson and Rebecca Ramjiawan always had time for discussions (often enhanced by unreasonably strong coffee), and Elisabeth Renner gave me tons of practical advice about work, life and how to escape from pumas. Additionally, I'm grateful for all the people from operations and the equipment groups, who supported me during the long shifts and operational tests. In particular, I thank Giulia Papotti for her readiness to troubleshoot issues related to RF, and Roberto Piandani for his patience to collect and provide data.

Both in Geneva and Oxford I've had incredible flatmates: Annabel, Jess, Hannah, Alex, Karl, Joelle and Paula. Thank you all for taking such good care of me. I am also grateful for my friends back in Getxo and around the world, who welcomed me with open arms even if we don't see each other too often. I thank Victor, Sof and Ali for the wisdom and warmth that made this journey worth all the trouble. Finally, I would like to thank my family, to whom this thesis is dedicated. I am blessed with loving parents and siblings, and I do not take that for granted. 




# Typical figure captions:

 - slow-extracted particle distribution in longitudinal phase space ... 
 - 


# Layout

## Slow extraction at the CERN acc complex, present and future

## Theory

- [ ] Coordinate system, optical functions

- [ ] Introduce phase space model of slow extraction. Talk about transit time and impulse response when separatrix recedes.
-  [ ] Introduce ripple model of slow extraction in Steinbach-like space. Talk about ripple as wave (or diffusive wave propagating from the boundary inwards). See derivation in [[Bernoulli slow extraction, random model]], [[RF Noise Stochastic Sloex]]

- [ ] Longitudinal phase space:
	- Delta/Gamma space

## [[The challenge of ripple, EBC with 800 MHz]]


### After-thought: losses

- [ ] Meas: loss and beam profiles in transfer line
- [ ] Simulation: transverse phase spaces as function of Delta/Gamma

## [[Bunched beams for the BDF, SHiP]]



## Moving the bucket, RF phase displacement: pulsed extraction + momentum blow-up

### theory/semi-analytical

- [ ] Blow-up and displacement formulas
- [ ] One can think of using the displacement mainly as driving mechanism and the blow-up as momentum blow-up mechanism
- [ ] Show reproduction of curves with simulation and cite original paper.

### Leading results

- [ ] Sim shown in NIMA paper

### Stellar result  1

- [ ] Meas: single/3 pulse extraction from PS
- [ ] Sim: reproduction of 3 pulses from PS


### Stellar result 2

- [ ] Meas: momentum blow-up in the PS
- [ ] Sim: reproduce and try to take it one step further with uniform blow-up


## Future steps, appendices, conclusion

- [ ] Noise techniques
- [ ] RFKO diffusion equation
- [ ] Multi-harmonic bunching (using the 800 MHz cavity to bunch even better)
- 


# Notes

- Mention in the introduction to my thesis the complexity of simulating the process I'm looking at. We must combine effects on timescales of MHz (RF frequency, less than one turn) and effects in 10s of Hz (ripple, hundreds of thousands of turns).
	- Basically slow ripple -> many turns
	- Fast time structure -> Many particles per turn

For EBC in the SPS we could motivate the installation of 80 MHz cavities by combining it with the LIU application to reduce losses: [https://indico.cern.ch/event/733745/contributions/3025938/attachments/1662525/2664075/SPSU24avril_2018_lowerHarmonicSPS_update_joelrepond.pdf](https://indico.cern.ch/event/733745/contributions/3025938/attachments/1662525/2664075/SPSU24avril_2018_lowerHarmonicSPS_update_joelrepond.pdf)

~~~
Alex Lasheen:

hey Pablo!

no I think this was mostly a study in case we couldn't reduce the losses in the SPS

we aren't yet sure that we'll be able to reduce the losses in the SPS so maybe it will re-surface some day, but it's not really something that is active :wink:

nonetheless nothing prevents you from combining the ideas in a paragraph! that would actually be interesting in the context of a PhD!

[9:29 PM](https://mattermost.web.cern.ch/abpcomputing/pl/c5hkpgmgj7g9myttbou9uz8e1o)

because an 80MHz RF system in the SPS "only" to do capture is probably a bit overkill, if it can have multiple applications (like so many systems in CERN accelerators) it makes it more interesting

~~~

- Quote for epigraph: 'gotta bob and weave and hope it works out'

# Directories




# Proposal

Proposed Project Title:

  

file: phdMDspersonal

  

Project description:

  

In view of promising experimental proposals for Dark Matter searches using slow extracted hadron and lepton beams at multi-GeV energies from the SPS, and in the context of the Physics Beyond Colliders initiative, this thesis shall comprise of beam dynamics design and optimisation studies for slow extraction schemes tailored to meet specific experimental requirements. The scope of the research proposed in this thesis will not only help prepare the machine for future physics programmes, but it could also help the present-day extraction scheme with the potential to apply the knowledge learnt improving the spill quality to the operational beam.

  

There will also be opportunities to apply the research or carry out additional studies at other machines at CERN, such as LEIR and the PS, or outside CERN at institutes within the collaboration established through the Slow Extraction Workshop series.

  

The thesis will focus on two novel extraction techniques to facilitate new experiments in the SPS North Area. The first requirement is to provide an option for bunched 400 GeV proton beams with MHz time structure whilst maintaining the extraction efficiency and spill uniformity as in the de-bunched case. It is likely that an optics setup with zero chromaticity will be required to suppress the increased extraction losses induced by the perturbation from synchrotron motion. RF noise excitation using the transverse feedback system could be applied to stabilise the uniformity of the spill in time against the low chromaticity. Studies of longitudinal and transverse noise excitation would be a core part of the thesis, both from a theoretical standpoint and experimentally, with studies foreseen in order to improve the spill quality of the operational beam. The feasibility of more exotic extraction techniques to deliver spills with RF structure will also be investigated. For example, methods based on RF phase displacement have been shown to provide stable spills at lower frequencies (<= kHz). Moreover, the use of barrier buckets with arbitrary potential wells will be explored as an innovative way of incorporating time structure into a slow extracted spill.

  

The second requirement is for low intensity spills of electrons slow-extracted in an energy range between 10 – 20 GeV, which will involve a novel study of slow extraction in a regime of strong synchrotron radiation damping. Understanding the sensitivity of the spill to power supply ripple at very low extraction rates will be of particular interest and an extension of the analytic formalism to include the quantum excitation of the beam from the emission of synchrotron light will be needed in combination with RF noise excitation.

  

In both requests, the most appropriate slow extraction scheme will need identifying based on the findings from theoretical and experimental studies, and their feasibility investigated before their performance reach is assessed for potential future fixed target experiments at CERN. 

Moreover, the studies of future beams will shed light on ways of improving current operation. A topic of interest is the use of advanced algorithms to improve spill quality. Possible implementations of optimization and machine learning techniques are within the scope of this research, attempting, for example, to model the expected spill harmonic content from a given machine configuration via Artificial Neural Networks.
# Meetings

- [x] #task Perform minor corrections on thesis ⏫ 📅 2024-03-21 ✅ 2024-03-22

## 10032023

- No reply from Phil yet.
- Summer students?
- AOB for SLAWG?



## 11012023

- MDs: 
	- Bunched extraction: we could measure slow quantities like losses, emittance in transfer line and ripple suppression. For fast measurements we would need NA62, but not sure how to get them on board (?)
- Courses: controlled area rp and breathing mask?
- Progress EBC: ripple and bunch model working quite well, some things not understood for 800 MHz scans of 27072022.
- 

## 17102022

- Check if crystal was in during MDs. It was!!
- Submit abstract on EBC in SPS.
- Aim for EBC paper mid-2023 in PRAB.
- Talk about IEFC presentation on wednesday (5 min). Main points: results, needed features, push for operational.
- Chat with Giulia about probable causes of the RF.
- Send ebc paper to matt

## 15062022

I am trying to figure out the outcomes of [[MD01062022 log and analysis]]. Matt suggests:

- Build a model for normal chromatic bunched extraction.
- The slow modulation could be an effect of not being fully debunched and positioning the beam between buckets. Please start with a beam that has finite 'time' spread and try to do a scan in phase and momentum displacement.
- Try to find the synchrotron frequency in the spill.
- Do a duty factor calculation every few milliseconds to compensate for the random noise when the spill is in reality finished.
- Keep in mind fellowship opportunities.

## 12072022

### IPP presentation

- Concept 1: Empty bucket channelling
	- Explain Delta and Gamma
	- Results in PS (reference IPAC note)
	- Results in SPS (mention upcoming MDs)
	- Limitations: 
		- losses & emittance blow-up
		- Time structure introduced at high frequencies
- Concept 2: RF phase displacement blow-up
	- Results from simulation
	- Potentially easier to set up (?)
	- Compatible with upcoming MD this friday on the PS
- Concept 3: Noise techniques
	- Longitudinal excitation
	- Transverse excitation (CHIMERA, static optics)


- Make list of things to discuss with Francesco before MD. I put them in [[MDs 2022]]

  