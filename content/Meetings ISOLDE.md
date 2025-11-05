links: [[ISOLDE]]

- Is it possible to code the quad polarity somewhere in the controls? E.g. negative voltage for vertically defocussing quads?
- INCA server transient trim?
- [x] #task Send renaming proposal to Pascal and Simon 🔼 📅 2024-02-14 ✅ 2024-02-15
- [x] #task Construct a simple quad scan script for ISOLDE ⏫ 📅 2024-02-26 ✅ 2024-02-21
- [x] #task Contact Niels about the emittance meter measurements used by Lukas. The plan is to backpropagate 🔼 📅 2023-11-16 ✅ 2023-11-13
- [x] #task Send with Magda progress on ISOLDE low-energy lines ⏫ 📅 2024-01-18 ✅ 2024-01-18
- [x] #task Arrange meeting with Pascal and Simon 🔼 📅 2024-03-14 ✅ 2024-03-11
- [x] #task Pass by Federico's office to talk about the ISOLDE diagnostics 🔼 📅 2024-04-11 ✅ 2024-04-09
- [x] #task Arrange meeting to follow up with Alexandre and Antje about low-energy ISOLDE lines ⏫ 📅 2025-01-06 ✅ 2025-02-11
- [x] #task Send Sean description of the required resources from ABT to continue current activity in ISOLDE, independent of Quentin 🔼 📅 2025-05-27 ✅ 2025-05-27
- [x] #task Coffee with Chiara and Wolfgang about ISOLDE situation ⏫ 📅 2025-06-18 ✅ 2025-06-16

## 20250522, email to Sean about ISOLDE Grad

Starting in July 2023, the SY-ABT group has been supporting the ISOLDE team on optics modelling of the Low-Energy (LE) transfer lines. The current resources include 0.3 FTE (P. Arrutia) since July 2023 and 1 GRAD (Q. Vuillemin) since May 2024. We list below the activities performed so far, as well as the proposed tasks on the pipeline, with approximate resource estimates. To complete all the tasks described, we estimate the need for 3 additional GRAD-years, with the same 0.3 FTE participation primarily for supervision responsibilities. 

- Construction of optics models for LE transfer lines.
	- Compilation of technical specifications for relevant optics components into version-controlled repository (Completed).
	- Construction of xsuite optics model for central beamline (CA0 to RC6) (Completed).
	- Development of measurement scripts for optics modelling (quad scans + kick responses) and benchmarking with optics model (Completed).
	- Construction of optics models for remaining lines and separators (To do, 1 year).

- Storage, maintenance and exploitation of models conforming to CERN standards (Layout DB + Survey + LSA)
	- Definition and documentation of how to construct optics models from survey measurements (Completed).
	- Storage of element positions for central beamline (CA0 to RC6) in Layout DB following appropriate conventions (Completed).
	- Storage of element positions for remaining lines and separators (To do, 6 months).
	- Definition of reference optics for beamlines and integration with standard platforms and tools*, e.g. gitlab optics repo, YASP (To do, 1 year)
		*Partially relies on LSA deployment for LE ISOLDE. Planned post-LS3

Sean & Alberto:
- They rather fund 1 year Quentin + 2 years another fellow.
- Ideal timeline would be 2027, so that fellow can be present during ISOLDE commissioning (Feb 2028), with plenty of time for beam.
- Sean will leave spokesperson position in 2 months.
- Aim to talk to collaboration in October this year or Feb next year.
- If no support for additional fellow provided, ABT should wrap up work and decide how to transfer it.

## 20250508, Pascal on child of personnel

Hi Simon, 
I had a quick chat with Pascal. We are good for the student. The summary is:
- Pascal, Pablo, Simon and student will sit together at beginning of internship. We will have a small "Layout DB tutorial".
- Pascal will be available for some assistance during July, but will be on leave for most of August. 
- The student will have two main tasks:
	- Add missing "non-optics" elements to the new LDB lines: vacuum valves, tape-station, etc. 
	- Compare relative distances between ISO-OP excel sheet and new LDB lines.
- The actual creation of the new lines in LDB will remain Pascal's responsibility (Pascal's request).
	- Currently, CA0 to RC6 is already available.
	- Pascal has a few other lines sent by Pablo to input. He will do it in the upcoming weeks.
	- Pablo should send the rest of missing lines to Pascal to keep progressing on this task.

## 20250415, Separator modelling

- Focus on frontend
- Automatic quad scan that could be launched by OP during setup.
- [ ] Model of the front-end
	- Vincent Barrozier: ? 
	- Quadrupole voltage: \pm 3.5 kV
	- Polarities: 
- [ ] information of the grid
	- resolution is 2.5 mm
- [ ] information on the spectrometers
	- Magnets on Norma DB
		- Alberto will look into pole angles. Here? https://cernbox.cern.ch/external/eos/project/i/isolde-operation/Magnets/140625_magnet_parameters.xls?app=MS%20365%20on%20Cloud&fileId=newproject-i%2147341715&contextRouteName=files-spaces-generic&contextRouteParams.driveAliasAndItem=eos/project/i/isolde-operation/Magnets


## 20241107, Pascal and Simon

name, type, optic length, s , angle, tilt, 

## 20241028, Discussing LDB and building of ISOLDE lines

- [x] #task Schedule meeting mid-October with Simon and Pascal ⏫ 📅 2024-10-12 ✅ 2024-10-02

Survey:
- [ ] Add flanges to survey DB. Or position of active elements -> More work
	- Come up with reference tilt from the drawing.
	- Assume all other quads are the same.
	- Action: mechanical fidu of quad using electrodes and pins.
- [ ] Measure flanges that were not measured or moved after 2013.
- [ ] Strategy for alignment for PUMA and future?

Layout DB/OP:
- [x] Element naming convention OK? Need to formalize further?
- [x] Sequence naming convention OK? Need to formalize further?
	- Yes, follow with Pascal. Optic middle should be enough
- [x] Minimum required info? Optic middle ready to go.
	- [x] Can Simon input this for YCA0 to YRC6 lines?

OP:
- [x] Schedule meeting to inform rest of team about current status?
- [x] Rewire steering quad?
- [ ] Use YASP for steering with Quentin's model?
- [ ] Use LSA for settings management?

Tasks
- [x] #task Follow up with survey about ISOLDE after meeting this week with integration 🔼 📅 2024-11-04 ✅ 2024-10-31


## 20240528, Measurement scheduling

- Interesting for PUMA to perform quad scan at end of RC2.
- Magda asks about transmission to VITO (Mark is here?) -> Interesting to do quad scan in YRB0. Quentin can help with this task.
- Survey data from 2013 being compared to madx sequence obtained from Simon.
- Quentin is helping me with data management.
- Direction: Perform local measurements line by line towards RC6.

- Perform measurement on experiment that is installed.
- Will receive an email and we have to give the green line.
- Can we concentrate on IDS target with good transmission?
- The power supplies will have different calibration factors? Can we do some dedicated measurements of the voltages that go into the plates.
- 

## 20240403, re-steer with Chiara and Pascal

- [x] #task Check with Wolfgang about bringing ISOLDE to the IEFC to request resources. 📅 2024-04-10 ✅ 2024-04-09

## 20240314, layout db

- Simon will add the switchyard elements as finally agreed.
- [x] #task Meet with Pascal and Chiara to re-steer 🔼 📅 2024-03-21 ✅ 2024-04-02

## 20240202, Quad scans

- What beam to choose?
- What elements to choose?
- Fellow coming in May. How to involve him?
- E2A ongoing?
- V to field curves?
- Efficient particle accelerators?


Will need:
- Time to debug gets and sets (this can be done without perturbing the beam, but need to connect to devices)
- If the BSC does not post information, I will need to also use it a few times.
Notes:
- vacuum available starts on 26th of feb
- march 1st hardware commissioning
- 18 March stable beams
- 4-5 days after beam in cb0
- beam from 22-26 beam available from gps.
- beam from hrs 
- 28 march sem grid test, stop a day before
- Physics starts 8th of april, with hope to send some beam on the Friday


We could measure the magnetic field integrated along the magnet axis.

## 20240131, Pascal's first draft

- There is an inconsistency between Pascal's and my coordinates, since I subtract the distance to the first element at the beginning of the line.
- [x] #task Choose how to define the beginning of a line and the end of another one 🔼 📅 2024-02-07 ✅ 2024-02-15

Naming proposal: 

![[Layout definition proposal-1.pdf]]


## 20240116, BTY visit

- Pretty much the points mentioned by Matt were discussed
	- Conflict with SEM grid
	- Conflict of moving back the BHZ corrector
	- Possible upgrade of BTV to the new ones? They are more compact
	- 

## 20231211, survey

- Layout db is missing elements with respect to geometry files
- Survey data is available from 2013 in this document: https://edms.cern.ch/document/1281872/1 Are these data in geode? Are the data from the geometry sheet coming from these measurements?
- Naming conventions for magnets not consistent? We could use the additional 'expert names' attributes to handle alternative names
- 

## 202311, modelling of ISOLDE electrostatic elements

- [x] #task Set up coffee chat with Louise, Bruno, Matt and Wolfgang on how to model ISOLDE magnets (Dani comsol) ⏫ 📅 2024-03-14 ✅ 2024-03-11

[Comsol in Python](https://mph.readthedocs.io/en/stable/limitations.html)



## 20231107, ISOLDE Technical

- Hanne Heylen, Separator course (End of November)
- Can you use fcups as blms?
- [x] #task Prepare a simple kick response test for commissioning in the ISOLDE facility and talk to Alberto how to fit it in the schedule ⏫ 📅 2024-02-26 ✅ 2024-07-08
- ask simon about niels' report


## 20231106, ISOLDE CC

- [x] #task Contact Simon to get an instant in time with stable beam and nice optics ⏫ 📅 2023-11-13 ✅ 2023-11-07


Beam size:
Quad scan of YHRS.QP540. Initial value: 342 V

Steering:
- YHRS.XY200-DVT-V (Good phase advance in V) 
- YHRS.XY120-DHT (Good phase advance in H).
- Using YHRS.BSC6800

Observations:
- putting in the adjacent faraday cup to a scanner has a strong impact on the beam profile acquisition.

Applications:
- iso beam diagnostics
- 

Ideas:
- Faraday cup current measurement script. They are removed one by one and give you the text reading in the end.
- Live fitting of beam size. Quadrupole scan using pyjapc?

Lukas:
- What is magnet tof measurement?
- electrostatic elena quadrupoles are from abt?  elena quadrupole supports are available? are they the same height as the isolde line?
- Add BPM after MIRACLS.
- 

## 20231106, chat with Niels

- Niels uses the inspector interface with a script that calls different python functions to run scans.
- pyjapc saturates the history buffers of their servers
- Even though they do not use LSA, their devices are LSA compatible. In fact, they use pjlsa to make transient trims (they don't leave a history)
- Emiliano and Niels are using geoff optimising on transmission or on additional observables on the scanners.
- 

## 202310, Passing some time in ISOLDE control room

Outcomes:
- Ask Simon for a moment in time with useful beam
- The stable beams are DC and no timings are used. The speed at which a measurement can be performed in mainly limited by the measurement (~10 s for wires) and the speed at which we may change the voltage (fraction of s).
- [x] #task Contact Niels for the quadrupole scans 🔼 📅 2023-11-15 ✅ 2023-11-06


- [x] #task Organise ISOLDE meeting to show progress on optics model (gitlab) and spend time in control room ⏫ 📅 2023-10-25 ✅ 2023-10-23

- [x] Ask Simon where he got the geometry coordinates from (GEODE, survey?). Mateuzs Boruchowski on EDMS or ask Antje (you can copy me in the mail) for measurement data of the low energy lines.
	- Zero points in excel sheet are from survey, but then everything else is done by Simon
- [ ] Can we have a model of the magnetic separators?
	- Simon doesn't know about models
- [ ] How do the timings/users work in ISOLDE? LSA would be very useful here
	- There are no timings in the low-energy line. The high energy line pulses at 20Hz.
	- In the past, there was a feature to operate synchronised with the proton pulse, but this is quite useless if the diffusion out of the target is slow.
	- Instrumentation is also asynchronous
- [ ] How can we use the frontend to measure the emittance if we have all kinds of species in the beam? We can do it because in a non-relativistic electrostatic case the rigidity is given by the kinetic energy, which is the same for all species.
- [ ] Can we use LSA logicals to go from V to K using Erho and magnet dimensions?
- [ ] Should I invert the sign of the dipolar correction on the bending quads?
- [ ] There are missing signs in some quadrupoles in the excel sheet, but they seem to be available in the drawings. I add them by hand to YRC4 so that I can continue developing the optics

## 202310, Chat with Vitorio about tools for non-reproducible initial conditions

- [x] #task 📅 2023-10-20 Chat with Vitorio about how to handle and characterise non-reproducible initial conditions at ISOLDE ✅ 2023-10-23

- Francesco mentioned that the challenges in ISOLDE are very similar to those in AWAKE

## 20230921, ISOLDE ccc strengths and voltages

- [x] Can we get a logging of voltages? Perhaps into nxcals or some other platform that I can retrieve remotely?
- [x] Do you have access to the simion/cad models from Elisa Rapisarda?

-  Power supplies are logged in timber. Keep in mind that any tool developed should be compatible with the power-converter upgrade during LS3
- [x] #task Develop a tool to fetch the power converter acquisitions from pytimber. Test it, validate it and present results by next update meeting with ISOLDE operations team (and move them to the MADX model) ⏫ 📅 2023-10-27 ✅ 2023-10-11
- [ ] 
- There could be a model of the first triplet (Em modelling). Available in optics website ISOLDE. Then one could use this triplet to estimate the initial conditions at the beginning of the line with a quadrupole scan. In fact, we could get fancy and do some efficient sampling with machine learning (virtual quad scan)
- /acc/java/data/isoop/appData/equipmentArray (eleftherios Fadakis, emiliano piselli)
- [x] #task Send access request for Isolde files 🔼 📅 2023-09-27 ✅ 2023-09-21
- isoldeop.web.cern.ch
- Limitations of instrumentation
- Line scales well with energy
- Alberto believes that it is not worth it to make 3D models of the quadrupoles and switchyards, since nobody knows what's in there.

## September 2023, meeting with SU

- [x] #task Prepare progress update for Survey 🔽 📅 2023-09-08 ✅ 2023-09-13

## 20230814, meeting with Stefano

- [x] #task Prepare the electrostatic device questions for Stefano 🔼 📅 2023-08-14 ✅ 2023-08-14

- The idea is to get the design of the installed switch-yards so that we can simulate their electromagnetic fields
- 

## 01082023, visit with Matt

- [x] #task Create a gitlab repo and incorporate the resources. Also add names of useful people to this page. 🔽 📅 2023-08-04 ✅ 2023-08-07
	- [x] Contact Stefano the designer
	- [x] Get a versioned software for spreadsheet of elements
	- [x] Obtain cds documentation (yellow report on ISOLDE)
	- [x] What is in these switchyards?
	- [x] Get folders from Matt
	- [x] Organise git repo
	- [ ] get an AutoCad-like program (will need a good windows setup)
- [x] #task Ask for all necessary accesses for ISOLDE docu 📅 2023-08-20⏫ Missing: The Layout ✅ 2023-08-02