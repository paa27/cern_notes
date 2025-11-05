 links: [[ISOLDE]]

- [x] #task Check in with Quentin. Tell him about my absence, CERN account and resources to read 🔼 📅 2024-01-30 ✅ 2024-01-29

# Resources

## Induction goals

**Construct an optics model of the ISOLDE low-energy transfer lines [OPTICS].**
- [x] Explore current working repository, execute most relevant scripts, propose improvements, and summarise current status **(06/24, 2 months)**.
    - [ ] Include measurement uncertainty (e.g. shot-to-shot jitter, device resolution)
    - [ ] Develop automatic pipeline to compute CA0toRC6 beam envelopes for a given moment in time.
- [x] Investigate and improve measurement scripts in current working repository, and contact ISOLDE OP to discuss timeslots for Machine Development shifts **(07/2024, 4 months)**.
    - [ ] Execute quadrupole scan script for 4 quads in YCC0.
    - [ ] Construct and test kick response script for ISOLDE.
- [ ] Establish communication with the xsuite team and propose a strategy to update the current scripts, exploting state-of-the-art simulation tools (09/24, 5 months).
- [ ] Benchmark optics simulations with measurements in one transfer line and propose follow-up (02/24, 10 months). 
- [ ] Define and execute consistent approach to extend optics model to all low-energy transfer lines in ISOLDE (12+ months).


**Develop an approach to model electrostatic elements and integrate them within an optics framework [ELECTRO].**
- [ ] Review existing CST models available in current repository: execute relevant scripts, propose improvements, and summarise current status **(07/2024, 3 months)**.
    - [ ] Compute quadrupole gradients along x=y curve.
    - [ ] Develop a more sophisticated method to integrate the quadrupole gradient. Compare to current hard-edge model.
-  [ ] Implement additional electrostatic elements: electrostatic bender (kicker) and switchyards (12+ months).
-  [ ] Develop procedure to extract transfer maps from field/potential maps.
-  [ ] Collaborate with xsuite team to integrate developed procedure in a clear and maintainable way.


**Develop automation routines and advanced algorithms towards optimising measurement campaigns, beam commissioning and operation [AUTO].**
- [ ] Review literature on machine-learning/optimisation topics relevant to ISOLDE: efficient sampling during measurements, optics optimisation, tomography... (11/2024, 7 months).
- [ ]  Propose ML/optimisation study, develop required code-base and conduct simulation/measurement studies. *Initial idea: efficient-sampling quad scan (employing Bayesian methods)* (12+ months).
- [ ]  Monitor and report on the status of operations software tools at ISOLDE (e.g. LSA, YASP).
- [ ]  Follow the discussions in the Efficient Particle Accelerators (EPA) project on topics relevant to ISOLDE.


**Support ISOLDE & ABT in gathering documentation, liaising among teams (e.g. operations, integration, survey) and verifying consistency across CERN databases [ADMIN].**
- [x]  Complete all required training to access relevant areas at ISOLDE **(7/24, 3 months)**.
- [ ]  Present the summaries from [OPTICS] and [ELECTRO] in ABT Engineering Forum **(7/24, 3 months)**.
- [ ]  Gain access to layout DB and discuss workflow with BE-CSS and ISOLDE OP to stay consistent with Engineering to Alignment (E2A) good practices (09/24, 5 months).
- [ ] Fill out Layout DB for ISOLDE's low-energy transfer lines based on ISOLDE OP geometry sheet (10/24, 6 months). 
- [ ]  Follow up with survey on best way to gather data and benchmark Layout DB.
- [ ]  Liaise with the PUMA experiment to understand their needs from SY-ABT
- [ ] Take responsibility to help with coordination of necessary activities identified for LS3/YETS.


## 2. Training and development objectives

- [ ]  Learn the foundations of Machine Learning and Automatic Optimisation that can be leveraged for optics studies at ISOLDE -> Intro to ML
- [ ] Gain a holistic understanding of accelerator physics that can be leveraged to develop solutions and propose new studies aimed at improving the operation of ISOLDE transfer lines. -> CAS intro or adv (to be assessed)


## Codimd

https://codimd.web.cern.ch/Lad34vRSTb21lJnT-qt5xw?both

![[Daily Feedbacks-2.pdf]]

![[Daily Feedbacks-1.pdf]]

![[Daily_Feedbacks_20240618.pdf]]

## Induction interview

- [x] #task Define induction objectives for Quentin 🔼 📅 2024-04-17 ✅ 2024-04-18

key phrase for safety: Mainly office work, occasional access to underground areas and laboratories for visits and follow-up of installation works.

Could you please write a 2-3 lines of work area and connection points to other sections and projects adress to SLs/dSs

my example: https://codimd.web.cern.ch/v4q-A5H8QDiApk1wtOx5xg#

example from Yann: https://codimd.web.cern.ch/FDwfIkGqQ_2dXzzLu6Osiw#
example from Matt with deadlines: https://edh.cern.ch/Document/Personnel/InductionFellows/9960757
example from Matt (lacking objectives and deadlines): 

![[image_20240417-1.png]]

![[image_20240417.png]]

## Concept

- Research fellow
- November 2023 board
- Start date: early 2024
- Initial notes from matt: https://indico.cern.ch/event/1212694/
- Key topics for ISOLDE beamlines: develop electrostatic simulations, benchmark MADX to measurements, integrate with CERN standard optics models & tools (YASP, LSA…), detailed documentation of installed elements, support implementations in Layout DB & GEODE DB, plan operation strategy and support ISOLDE experimental requests

- [x] #task Prepare ISOLDE fellow position ⏫ 📅 2023-09-20 ✅ 2023-09-29

	- [x] Email Wolfgang about next steps
	- [ ] 

![[MFraser_ABT_FELL_request.pdf]]

## Preparing Job application

Job description: 

Certainly, you can include the details about the full scope of the Research Fellow's work, from building models to deploying them and utilizing automation and advanced algorithms in the introduction. Here's the updated introduction:

**Job Title:** Research Fellow - Transfer Lines for ISOLDE Experimental Facility

**Location:** CERN, Geneva, Switzerland

**About CERN:**
CERN, the European Organization for Nuclear Research, is one of the world's largest and most respected centers for scientific research. Its mission is to explore the fundamental forces and particles of the universe, enabling groundbreaking discoveries in the fields of particle physics, astrophysics, and biomedicine. At CERN, we collaborate with scientists from around the world to push the boundaries of human knowledge.

**Job Description:**

Introduction: 

[[Job description ISOLDE fellow 2023]]

Are you looking for an opportunity to combine physics, engineering and computation to develop solutions to accelerator-physics challenges? Our group, the Accelerator Beam Transfer (ABT) Group, is in charge of developing, operating and improving CERN's beam injection, extraction and transport systems. We are currently seeking a Research Fellow to join our team.

In particular, you will play a pivotal role within the ISOLDE (Isotope Separator On-Line Device) experimental facility, a unique and world-renowned facility that produces a diverse range of radioactive nuclides for research in fundamental physics, astrophysics, biomedicine, and more. Your contributions will have the potential to substantially improve experimental yield and automate many aspects of machine operation.

You will participate in a broad range of activities that span the entire spectrum of accelerator physics: building multi-physics simulation models, developing automation and optimisation algorithms, conducting measurement campaigns, and performing data analysis. 

**Functions**

As an accelerator physicist, you will participate in

1. **Physics-Model Development:**
   - Create a comprehensive physics model of the transfer lines for the ISOLDE facility.
   - Utilise accelerator codes and electrostatic simulations to optimise and refine the model.

2. **Collaboration Across Disciplines:**
   - Work closely with a team of experts in beam dynamics, instrumentation, machine operation, and more.
   - Foster a multidisciplinary approach to problem-solving and innovation.

3. **Benchmarking and Optimisation:**
   - Benchmark models against beam measurements to ensure accuracy and reliability.
   - Optimise critical aspects of operation by exploiting automation algorithms and modelling tools.

4. **Operation Strategy and Support:**
   - Contribute to the planning of ISOLDE's operation strategy, in close collaboration with the accelerator physics team.
   - Provide support for experimental requests, helping to facilitate groundbreaking research in various scientific domains.




## Selecting candidate

![[1_Resume_QV_2023.pdf]]

- [x] #task Contact selected candidate for a starting date (ISOLDE) ⏫ 📅 2023-11-25 ✅ 2023-11-22

Shortlist after looking at CVs
- [ ] Quentin Vuillemin (33 years old)
	- Connections: Alex Lasheen
	- RF topics, beam dynamics
- [x] Paul Lagabbe
	- Graviational waves Virgo (optics, python)
	- Connections: Nicky
	- No experience with accelerators
	- Experience with big collaboration. Travel, setting up tests, dealing with hardware constraints.
	- Modelling experience. Linear transfer functions, actuators
	- Data analysis experience in python
- [ ] Eva al hajj Sleiman
	- No linkedin
	- E&M modelling, antennas
- [x] Emanuela Carideo (CERN, ABP-CEI)
	- Very eager to start (too eager?)
	- No experience with real hardware issues or difficulties of interacting with real systems
	- Good knowledge of electromagnetic modelling (but got the models from other people, no model building?)
	- Fluent in python
	- Collective effects
	- Connections: Vittorio, Seb, Eugenio, Andreas, Gunn

Second round:
- [ ] Djunes Janssens
- [ ] Desislava Kalaydjieva
	- 
- [ ] Konstantin Stoychev
- [ ] Arwin Esmaylzadeh
	- Familiar with tandem accelerator
	- Familiar with python scripting
- [x] Atacan KILIÇGEDİK
	- Quite a bit of experience with EM design (RFQ)
	- Experience with measuring techniques
	- No experience in operational side of things
	- Basic experience in beam dynamics
	- English proficiency limited
	
- [x] Oleksii Poleshchuk
	- Tons of experience with hardware and collaboration
	- Experience with 3D electromagnetic models
	- No beam physics background
	- Easy to get along with
	- Experience with python scripting
	- Experience with detectors
	- Can start February/March
- [ ] Joonas Ojala
- [x] Christian Dreisbach
	- Experience with COMPASS/AMBER
	- Experience with GEANT4 and basic lattice elements
	- Sociable and keen to learn
	- Experience with python and root
	- Asked good questions in terms of beam size and lattice parameters
	- 37 years old
	- No french
	- 
- [x] Daniel Harryman
	- Mostly electronics engineer knowledge
	- Would like to participate in more hardware related tasks
	- Basic understanding of electromagnetism
	- Good coding practices in python: unit tests, git...
	- Start time March-April (3 month notice to employer)
	- Worked on Cherenkov difraction, knows Andreas
	- 

Email:

Subject: Research Fellow at CERN (Accelerator Physics)

Dear ___ ,

I work at CERN as a Staff Accelerator Physicist in the Accelerator Beam Transfer (ABT) Group.  I saw your profile in the pool of applicants for the upcoming Research Fellowship position and think you could be a good fit in our team. 

We are looking for someone who is motivated to work on the transfer lines for the ISOLDE experimental facility as an accelerator physicist. The project would combine physics, engineering and computational tools to improve the facility's performance. I have attached a pdf with a detailed job description.

If you find the project interesting, I suggest we set up a short chat in the upcoming days. I'm also happy to answer any questions you may have via email.

Cheers,

Pablo

Relevant questions:
- In our group we try to follow a holistic perspective on projects. Is this something you are interested in?
- In ISOLDE you will need to build computational models of physical systems. 
	- Do you have experience with this? 
	- Do you have experience with programming in python?
	- Do you have experience with basic git workflow? 
	- Do you have experience with electromagnetism and simulations
- In ISOLDE you will have to collaborate with people from different areas of expertise and different areas of CERN.
	- Are you interested in this environment?
	- Are you familiar with multi-disciplinary projects
- Do you have experience with accelerator physics?
- ISOLDE will also involve performing real tests in the machine. This means that you will have to deal with real systems, with their constraints and interfaces. 
	- Have you performed tests on complex systems?
	- Have you set up tests that depend on other people and run on a schedule?

Academic prospects:
- Multi-physics modelling of a low-energy facility, extracting optics from electrostatic devices.
- Automation/Optimisation schemes to perform control tasks in a sample efficient fashion. Large variety of setups and initial conditions
- Measurement schemes that utilise machine learning for sample efficiency.
Industry prospects:
- Integrating ISOLDE within the CERN standard infrastructure of computing tools
- Collaboration with variety of experts and learning to have a basic understanding across a variety of disciplines
- 3D modelling of electromagnetic devices
- Development of data pipeline for machine settings

Relevant papers from the section:
- [Optics](https://accelconf.web.cern.ch/ipac2023/pdf/MOPA103.pdf)
- [EM Modelling](https://cds.cern.ch/record/2845836/files/document.pdf)
- [Automation](https://accelconf.web.cern.ch/ipac2023/pdf/THPL017.pdf)


# Meetings


Tasks:

- [x] **Submit IPAC abstract** !!!!!! -> Create Jacow account

- [x] TODO: email weekly updates among us to keep all the documentation
- [x] Ask Quentin for weekly summary on Fridays -> Either email or just stick it in a codiMD.
- [x] Ask Quentin to check the effect of x pct errors on the quads.
- [x] Ask Quentin to check if all kick responses are off by the same amount (scaling factor or offset)
- [x] Ask Quentin to keep the presentation a bit more concise, focusing on the main points and, especially, on the parts that he would like feedback on.
- [x] No need for brute force scan -> get a feeling on how quads change etc.
- [x] Can you build the transfer line for vito by using a similar approach to that I used to build ca0torc2
- [x] Prepare a simple kick response script
- [x] Add element positions from excel python to layout database for ca0 to rc2
- [x] Can you check the effect of the sw focusing term on the optics?
- [x] #task Schedule mid probation meeting with Quentin 🔼 📅 2024-07-19 ✅ 2024-07-26

- [x] Update presentation for ISOLDE.

- [x] #task Talk to Wolfagang about JUAS for Quentin 🔼 📅 2024-10-18 ✅ 2024-10-14

- [x] Create Jira for ISOLDE.
- [x] Create database of initial conditions, all at the same location (beginning of the line)
- [x] Encourage Quentin to be brave and take initiative with the parts of the work he finds most engaging.

## Chat with Quentin after 1 year

- Good IPAC report, but most of work presented is mine! Need a stronger contribution from you.
- Review of objectives
	- need to re-direct focus: layout DB. Repetitive but very important
	- need to become more organised. Jira has not worked well.
- teleworking discouraged for days linked to weekend (Monday and Friday)
- not very responsive on email or mattermost.
- not always attentive during section meetings.
- Opportunity during my leave in IPAC to demonstrate diligence and make progress on sending LDB lines to Pascal
- Opportunity during the summer to effectively supervise.

Examples:
- Several months to follow up on tomography
- Dropped opportunity for measurements with ISOLDE
- Did not study bayesian quad scan before applying it
- Do not follow up emails with Vincent Barrozier
- 

## Week 41, 2024

- [x] Add aperture to kicker magnet based on drawings (40, 110 full width).
- [x] Particle tracking model?
- [x] Move to particle tracking in xsuite: remove apertures and do sanity check between optics envelope and xsuite envelope.
- [x] Sign up for JUAS.


## Week 40, 2024

- [x] Add aperture to kicker magnet based on drawings (40, 110 full width).
- [x] Correct formulas for kicks based on voltage in the model.
- [x] Develop slicing routine for bending quadrupoles.
- [x] Look into Juas
	- [x] Talk to Wolfgang about Juas. Attend weeks 2 and 4.
- [x] Arrange meeting to discuss objectives

## Week 35, 2024



## Week 29, 2024

- [x] How to quantify losses?
- [x] #task Test acquisition from nxcals on isotools ⏫ 📅 2024-07-25 ✅ 2024-07-26

## Week 28, 2024

- [x] propagate optics from different initial conditions.

## Week 25, 2024

- [x] Debug quads scan, negative emittance for some of the measurements (Still a problem)
- [x] Download the full line CAO to RC2 and propagate optics from my previous measurement,

## Week 24, 2024

- [x] Optimise divergence of beam at end of the line
- [x] Feed data from yesterday into the quad scan analyse
- [x] Correct for initial condition offset and angle (No full scan, taker a few settings relative to the beam sigma)
- [x] Plot the optics propagation down the line as a sanity check

## Week 23, 2024

Notes:

To do:
- [x] Ask Quentin about Wednesday for beam tests.
- [x] Run the quad_scan script

Actions:
- [x] Quentin: Solve the same problem with Nelder-Mead optimiser and plot the solution in contour maps.
- [ ] Pablo: Create script to capture all beam scanners in a certain line.


## Weekly check up 2

Notes:
- Asked Quentin to be more organized with notes.
- To establish daily meetings.
- [x] Windows machine and CST

To say:
- Establish daily meetings in the morning to help him get the rhythm.
- Expected to work 8 hours + 1h lunch break.
	- Running errands in the middle of the day -> exceptional, inform supervisor

To do:
- Send written email after discussion with points (and daily invite)
- CST form

## 20240529, Weekly check up 1

- Let me know if leaving early/late. Came in at 9:40 and left at 4pm to go with wife for tour. 
Actions:
- Focus on optics in MADX
- Ask Yann for help about xsuite problem
- ask Francesco to be added to ABT computing group

## 20240521, intro

- Induction period of 6 months, checking in after 3 months
- Safety form
- Induction objectives
- gitlab repo
- trainings
- Weekly meeting

Follow up:
- [ ]  CAS advanced school 2024 (Deadline October 10th)

Discussion for end of probation period:
- Machine Learning training

### Tasks for Quentin

- [x] #task prepare list of tasks for Quentin ⏫ 📅 2024-04-29 ✅ 2024-04-30

Computing resources (ask help from Yann, Francesco or Eliott if needed):
- Quickstart: https://gitlab.cern.ch/abt-optics-and-code-repository/misc/quickstart
- Set up cernbox
- Request linux machine in technical network (to control accelerators directly)
- Request access to Francesco's ABT computing group.
- Use ABT computing group to create powerful windows machine.
- Request CST installation in windows machine.
- Pull le-isolde repository and set up necessary python virtual environment.

Theory:
- My slides from ISOLDE meeting: https://indico.cern.ch/event/1365168/
- MADX guide: http://mad.web.cern.ch/mad/releases/5.06.01/madxuguide.pdf
- cpymad: https://hibtc.github.io/cpymad/getting-started.html#basic-mad-x-commands
- Familiarise yourself with ISOLDE facility: mode of operation, acronyms (HRS, GPS, RILIS...): See 'Resources' section 
- Familiarise yourself with linear optics: beta function, emittance, normalised strength
	- Textbooks: Chao, Wiedemann, Lee (available in ABT library)
	- Cern Accelerator School lectures.
- Familiarise yourself with electrostatic elements (read Theory section in ISOLDE note).

Technical tasks:

- ycb0toyrc0.ipynb 
	- Run and understand the code.
	- Task 1: Can you set up a routine to adjust the H and V beam sizes at the end of the line to reach a target value? The line has 4 quads. Try using a different number of them.
	- Task 2: Can you additionally control the H and V beam divergences?
	- Task 3: Introduce and offset in position and/or angle into your initial conditions. You will observe an offset at the beam scanner position when you propagate the optics. Can you use the bending in the  Bquadrupole and/or the kicker to steer the beam into the centre of the beam scanner?

- quad_scan_analyse.ipynb
	- Run and understand the code.
	- Task 1: Can you find a way of estimating the error on the procedure that goes from measured beam sigma to estimated initial conditions eps, alf, bet? 
		- The beam sigma is estimated by fitting a Gaussian. What is the uncertainty on this and how can we propagate it all the way to the estimated initial conditions?
		- The initial conditions are obtained by fitting a curve (thin and thick estimate) or by using an optimiser to minimise a cost function. Some residual error will still remain. Can you quantify it?

