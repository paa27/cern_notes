links:
tags: 

# Tasks

- [x] #task 📅 2023-08-11 Talk to Nicola Magnin about using IPOC to measure the first kick 🔼 ✅ 2023-09-05
- [x] #task 📅 2023-08-01🔽 Arrange meeting with Luis and Nicolas for KFA alignment ✅ 2023-07-31

- [ ] Luis is back on 21st. Let's try to measure a few modules and align them. Schedule a test where we adjust the delays at least for a few modules.
- [x] Compare voltage waveforms at intermediate voltages 54 to 80 kV: Perhaps only do min and max
- [ ] Swap timings PEX and PE2X as sanity check. Cable lengths should be the same.
- [ ] Compute V -> BdL calibration curve using the optics
- [x] Integrate over all phases using a gaussian distribution whose standard deviation increases in time linearly. How to integrate cos x gauss: https://math.stackexchange.com/questions/216966/how-to-do-integrals-involving-gauss-function-and-cosine-function
- [x] #task Set up Felix on the PS OP weekly meeting. 🔼 📅 2023-08-07 ✅ 2023-08-02
	- [ ] Test dependence on voltage. Felix will implement this variable in his script.
- [x] #task Collect info on Felix's project to pass to PS OP 🔼 📅 2024-02-07 ✅ 2024-02-08

# Meetings

## 20230811, Saule correlations

Eliott's example: https://gitlab.cern.ch/eljohnso/acc-models-tls-eliott-fork/-/blob/EliottBranch/ps_injection/kick_response_injection_tracking/kick_response_BTP_injection_loop_transfer_matrix.ipynb

Gave Saule the task to extract the linear correlations from a beam of particles.

## 20230807, Saule presentations

- Can you send me an invite for the exact location and time of the presentation?
- Try to understand why modelling is challenging
	- Could you show a visual example of fringe fields
	- Particle energy variation: change in velocity, change in rigidity
- Electrostatic is not necessarily different from dipole to quadrupole
- Careful with the way you explain taking the thin lens approximation
- Too much intro (?)
- Focus maybe on the elena example

## 20230807, PS coordination meeting

- [ ] Contact Michele for BPMs
- [ ] Modules 10, 11, 12 have new magnets
- [ ] Ask Luis/Christophe if he did any interventions (?)
- [ ] BPM raw signal

## Discussion with Luis and Christophe, 01082023

Plan: 
- Luis will measure the delays locally with a scope
- Felix will present next week in OP meeting and motivate a re-measuring of module delays (minimal perturbation)
- Christophe says that there's a way of changing delays in software
- Luis will remove the drift-compensator and we will re-measure the delays
- Luis will apply the corrections proposed by Felix and re-measure the delays
- TODO: test the dependence on the voltage

# Notes

Cycle: MD9623_LHCINDIV_KFA71SYNC_22
New cycle: MD9623_KFASYNC_1BP_23
logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3755024
logbook, whole cycle in 1 bp: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3768781
logbook, all tools needed in the ccc: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3773633
Access to the TN: https://rog.cern.ch/session/

My summary of Felix's project in PS Coordination meeting (includes link to code): https://indico.cern.ch/event/1329185/

# Resources

Wilson textbook: https://academic.oup.com/book/11694/chapter/160644604
Repo: https://gitlab.cern.ch/parrutia/kfa71_kick_response

# emails

Hi Felix,
> 
> 
> 
> I'm your future supervisor at CERN. Congratulations on making it into the Summer Student Programme, I was actually in your shoes as a summer student in 2018. It was one of my best summers and I hope you'll have a great time too :)
> 
> 
> 
> Let me give you a bit of context for the project that I'd like you to work on. Our group specialises in designing extraction and injection systems for circular accelerators. To get the proton beam to the Large Hadron Collider, particles go through a chain of accelerators of increasing size, each covering an energy range like the gears of a bike. 

The acceleration process can be summarised as follows: (i) particles are injected into a circular trajectory defined by bending magnets, (ii) particles are accelerated to the machine's top energy using electromagnetic fields, (iii) particles are extracted and transported to the next machine. Wash, rinse, repeat.

Extraction is performed using a kicker magnet, which quickly switches on and kicks particles out of their circular trajectory into a transfer line that transports them to the next machine. Kickers are very tricky to engineer, having to reach ~100kV in matter of nanoseconds and produce a very flat waveform since we don't want different particles to experience different kicks. Your project would develop and implement a method to measure the waveform of a particular extraction kicker in the CERN Proton Synchrotron, and study the consequences on the beam.
> 
> I think it could be a nice mix between automation, data analysis and simulation work, with plenty of freedom to put your focus on the parts you find more interesting. If this sounds interesting to you, please let me know if the dates you stated in the application are the correct ones (13 weeks: 5 June to 1 September) so that HR can start to prepare your contract.
> 
> 
> 
> Stay in touch,  
> 
> 
> 
> Cheers
> 
> 
> 
> Pablo

# Student

Felix Klose
felix.f.klose@gmail.com


![[02_klose.pdf]]

# Candidate search

List after Matt's feedback:


on: rafael nunes

turkish
sadler
vlasenko
warford right down
niels down
price up
keep nisa
aliza down
seha alposoy meh
klose up (top few)

List:
- andoni chiu 1
- ahmet seha alpsoy 1
- sarah price 3
- abdullah Furkan Uresin 2
- Nisa Nur Çölmek 2
- aliza 2
- felix klose 1
- thomas warford 0
- Atakan cavusoglu (no python) 1
- johannes sadler 0
- niels bouwman 0
- viktoriia vlasenko 0


#funny
- aesthetic vision, systematic thinking, and analytical skills.
- Become acquainted with laboratory etiquette
- soft skills: modesty
- Talented in presenting naturally.
- Applications of statistics and machine learning to phyiscal data
- Excursion to CERN with AEG : Developed enthusiasm for particle physics and the research at CERN
- I plan to do a PhD in astrophysics, but you never know exactly 🙂 Physics of particles is also a very existing thing.
- Spontaneous application looking for an internship

# Project

## with corrections

Project Title: Characterisation and optimisation of extraction kicker waveforms for improved fast extraction from the Proton Synchrotron

Project Proposal:

Fast extraction from the CERN Proton Synchrotron relies on the pulsing of the KFA71 kicker magnet system, pushing the beam over the septum blade and into the transfer line. Suboptimal synchronisation of the individual magnets comprising the system and ripple on the field pulse can lead to beam loss and degradation of beam quality. The goal of the project is to develop and implement a method to measure the waveform of each of the 12 kicker modules to assess the scope of the work needed to consolidate the kicker in the future.

Project Training Value:

The student will learn the basics of accelerator physics and have the opportunity to apply it to a practical problem in the characterisation of beam extraction from a synchrotron. The student will become acquainted with relevant hardware and measuring techniques commonly applied for accelerators, as well as the necessary theory and modelling tools. The student will get a feel for what is like to work at a large-scale accelerator laboratory in a truly international environment. The student will be able to work with experts in different fields including beam physics, accelerator operation and engineering. There is plenty of freedom for the student to take initiative and make a significant contribution to CERN.


## my draft

 Project Title: Characterisation and optimisation of KFA71 kicker waveforms for improved fast extraction from the Proton Synchrotron

Project Proposal:

Fast extraction from the CERN Proton Synchrotron (PS) relies on the pulsing of KFA71 kicker magnet, pushing the beam over the septum blade and into the transfer line. Suboptimal control of the KFA71 waveform's rise time and flattop can lead to beam loss and degradation of beam quality, while its fall time can perturb the circulating beam in certain operation schemes. The goal of the project is to develop and implement a method to measure the KFA71 waveforms (for each of its N modules) characterising the ripple flatness, among other features. Then, this information could be exploited align module delays to minimise the summed kicker rise time, and to quantify the impact of post-pulse ripple on the circulating beam.


Project Training Value:


The student will learn the basics of accelerator physics and have the opportunity to apply it to a practical problem in the characterisation of beam extraction from a synchrotron. The student will become acquainted with relevant hardware and measuring techniques commonly applied for accelerators, as well as the necessary theory and modelling tools. The student will get a feel for what is like to work at a large-scale accelerator laboratory in a truly international environment. The student will be able to work with experts in different fields including beam physics, accelerator operation and engineering. There is plenty of freedom for the student to take initiative and make a significant contribution to CERN.


