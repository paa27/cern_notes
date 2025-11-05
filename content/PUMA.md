links: [[ISOLDE]]
tags: #project 

- [x] #task Talk to Wolfgang on how to handle MR-ToF tracking in PUMA 🔼 📅 2025-07-23 ✅ 2025-08-21
- [x] #task Share with Mark from PUMA the beam distributions at the MR-ToF 🔽 📅 2025-07-30 ✅ 2025-09-05
	- Try to implement shoot through with deceleration and acceleration
	- Provide output of shoo-through method
- [ ] #task Use the voltage curve provided by Lukas Nies to simulate PUMA transport 📅 2025-10-07 🔼 
# Studies

## Deceleration in PUMA line

dir: 1_Projects/le-isolde/puma/puma_decelerate.ipynb
dir: 1_Projects/le-isolde/puma/acc_tube.py

We try to create a basic implementation of the cylindrically symmetric accelerating tube to do some basic particle tracking for the PUMA line. The theory is taken from https://cds.cern.ch/record/1005034/files/p27.pdf

I set the voltage to a very low amount and benchmark against a drift of the same length:

![[image_20250903-3.png]]

It looks like the longitudinal transform is correct to first order, but it is missing some contribution from the transverse plane. Good enough for now. I test decelerating the beam to a from 30 keV to 5keV:
![[image_20250903-4.png]]

Added a decelerator and accelerator on PUMA line:
![[image_20250903-5.png]]

Emittances also track deceleration quite nicely:
![[image_20250903-6.png]]

## Irises for improved vacuum

Look for email exchange with Lukas and Jose.

- [x] #task Look at installing irises in PUMA line. 🔼 📅 2024-12-18 ✅ 2025-01-16

**Simple study**

dir: 1_Projects/le-isolde/studies/puma_line_five_quads.ipynb

![[image_20250107.png]]
![[image_20250108.png]]

**Medium study**

dir: 1_Projects/le-isolde/studies/puma_line_irises.ipynb

Initial optics conditions:
```
'epsx': 1e-06, 'epsy': 1e-06, 'betx': 0.4, 'bety': 2.8, 'alfx': -0.23, 'alfy': -1.76,
```

MOGA on iris radii:

![[image_20250114-1.png]]

Varying initial conditions and non-circular irises.

![[image_20250116.png]]

Best transmission:

![[image_20250114-2.png]]

Independent control of x and y radii:

![[image_20250114-3.png]]

![[image_20250114-4.png]]

**Advanced study**

Idea to construct differentiable surrogate model of the beam loss as a function of the free parameters:
- Beam: eps_x, eps_y, bet_x, bet_y, alf_x, alf_y
- strengths: 10 str
- total: 16 inputs
- output: beam loss

## Optics study of 3 elena quads

dir: 1_Projects/le-isolde/studies/puma_line_three_quads.ipynb

Conclusions:
- The quadrupole arrangement set up by Wolfgang seems to be enough to transport the beam up to 3 sigma within pm 30 mm.
- In general, the optimiser wants to put doublet 1 and 2 a bit closer to each other than in Wolfgang's solution. I see no showstopper to move quad 2 slightly more upstream or quad 1 slightly more downstream.

![[Pasted image 20240130171730.png]]

By looking at the strengths from the elena line, I see that we can go to max. K~50 m^{-2} (assuming that the scaled down power converters can provide similar normalised strength).

First, I play a bit by hand to get a reasonable transmission:

![[image_20240131-1.png]]Strengths and positions are:

~~~
'kf1': 11.859329208651788, 'kd1': -12.552423843600002, 'kf2': 29.16, 'kd2': -31.755240000000008, 'kf3': 39.6, 'kd3': -44.0, 'offset_q1': 0.05, 'offset_q2': 2.05, 'offset_q3': 3.55, 'ds_dv': 0.0985, 'ds_dh': 0.1455, 'ds_qd': 0.244
~~~

I now let the optimiser do the work, allowing it to change all quad strengths and the position of the first two quads. It seems like it likes moving the second quad closer to the first, which makes sense to me since the beam had a lot of time to grow otherwise:

![[image_20240131-2.png]]

I would like to run the same routine with a few different initial conditions and then make a decision:

![[image_20240131-3.png]]

The optimiser converges no problem (but here I am allowing the quad locations to change)... Some examples:

![[image_20240131-6.png]]
![[image_20240131-7.png]]


Let's fix the quad locations to Wolfgang's choices and re-run the routine:

![[image_20240131-8.png]]

The beam sizes do become a bit larger, but it's still not a problem to transport the beam.

I will now re-run the routine exchanging the polarity of the doublet, i.e. defocus first, focus second. Indeed, the output is quite similar:

![[image_20240312-1.png]]

- [x] #task Add previous quads to opti and specify polarity of quads for PUMA 🔽 📅 2024-03-26 ✅ 2024-04-04

## Optics study of entire line (5 doublets)

dir: 1_Projects/le-isolde/studies/puma_line_five_quads.ipynb

I repeat the same exercise as above with the additional quads at the beginning of the line.

It works really well:

![[image_20240405.png]]
Instead of choosing a range of "reasonable" alphas and betas, I simply take the initial ellipse shapes in phase space and rotate them. I.e. I always keep the ratio between the semi-axes constant.

Initial:

![[image_20240715-1.png]]

All seeds:

![[image_20240715-2.png]]

These can be shown in (alpha, beta) space as well:

![[image_20240715-6.png]]

Then, I ask the optimiser to find the solution. All fall within less than 10% losses:
![[image_20240716.png]]
The losses are distributed as follows:

![[image_20240715-5.png]]

1!
## Cabling proposal

Oui, je propose cette assignation:

Nom des electrodes ("perspective du faisceau", i.e. en regardant vers la fin du ligne.)
- L: Left
- R: Right
- T: Top
- B: Bottom
- H: Horizontal
- V: Vertical

Polarite:
- P: positive
- N: negative

- YRC6.ZQP.0100 (focus) -> H:P, V:N
- YRC6.ZQS.0200 (defocus) -> L:N, R:N, T:P, B:P

- YRC6.ZQP.0300 (focus) -> H:P, V:N
- YRC6.ZQS.0400 (defocus) -> L:N, R:N, T:P, B:P

- YRC6.ZQP.0600 (focus) -> H:P, V:N
- YRC6.ZQP.0700 (defocus) -> H:N, V:P

- YRC6.ZQP.1000 (focus) -> H:P, V:N
- YRC6.ZQP.1100 (defocus) -> H:N, V:P

- YRC7.ZQP.0300 (focus) -> H:P, V:N
- YRC7.ZQP.0400 (defocus) -> H:N, V:P


# Resources

## Operation modes

Good intro to PUMA operations [here](https://indico.cern.ch/event/1408349/contributions/5918934/attachments/2864959/5014240/20240528_WP6_Beam_optics_elements.pdf)

![[image_20250114.png]]

## General line

Height from ground: 1260 mm
- Cad design: [https://cernbox.cern.ch/index.php/s/P1GnuRCqLYnmQ3x](https://cernbox.cern.ch/index.php/s/P1GnuRCqLYnmQ3x)

Layout proposal from Simon:

![[image_20240312.png]]

![[image_20240327.png]]
Contact: Frank Wienholtz (obtained via email)

![[20231106_RC6_Transfer_Beamline_Slides.pdf]]

Integration drawings 20240712
![[CAD002264270.pdf]]
![[RC6_08_07_2024_proposition.pdf]]
![[_HV_beamline_v04_elements.pdf]]

![[image_20240715.png]]
## ZQNA

Prices: 10kCHF per quad when producing 64.
Price for a single one ~25kCHF (in reality it will be closer to 15kCHF)

Alignment studies from Daniel: https://edms.cern.ch/document/1410617/1.1

![[image_20240405-1.png]]

Minimum separation between electrodes: 60 mm -> half aperture 30 mm?

Geometry of assembly:

![[ad_zqna_0003-vAC.pdf]]

## Vacuum

- Advice from Antoine: ZQAs should be installed when vacuum pipes are ready to go in, unless there is some pressure from survey to measure positions asap. Ideally:
	- Install ZQNAs
	- Measure survey
	- Close vacuum pipes (within a day or two)

## Power converters

[Overleaf doc for specs](https://www.overleaf.com/5722243199pxtcrysxmhrx#885b3b) , should go out when layout reasonably fixed.
Cabling request: https://cern.service-now.com/service-portal?id=ticket&table=u_request_fulfillment&n=RQF2287880 
Cabling and power converters: https://cernbox.cern.ch/s/plv2Irp6pTflxNc

HV Feedthroughs:

![[offre traversees MDC LQ17-0452.pdf]]

# Meetings

## 20250312, PUMA update

- [x] #task prepare slides for PUMA meeting ⏫ 📅 2025-03-12 ✅ 2025-03-10
	- [ ] Ask if we should start the fabrication of the ZQNA spare. Do we have the budget? We will launch it together with the ZQNA for TELMAX

With our DPO Katarina we revised the 2023! budget and moved the spare production of the ZQNA to consolidation (which we did not request yet)

At that time we were not sure about the quantities and considered a few spares, so 25 kCHF for one seems coherent?

![[image_20250310.png]]


## 20241120, PUMA update

- [x] #task prepare slides for PUMA meeting (including personnel allocation) ⏫ 📅 2024-11-20 ✅ 2024-11-20



## 20241106, Antoine about ZQNA situation

- We do not have the transitions. ABT does not typically manufacture these.
    
- The quads were conditioned and stored "cleanly", but not under vacuum.
    
- We currently have 7 assemblies in storage. After giving 3 to PUMA, we will have 4 spares in total (both for the 57 ZQNAs in ELENA and the 3 ZQNAs in PUMA).
    

- Antoine proposes that ABT keeps the spares, which could be used for either machine.
    
- Antoine points out that the main risk component is the High Voltage connection, for which he was over 10 spares. It's a standard component, so he can pass you the reference if you want.
    

- The assemblies are almost ready for installation. Some final discussion remains about the supports and the metrology -> Antoine and I are following it up.
    

- IMPORTANT: The assembly is not symmetrical, so there is a correct direction for installation. The movable flange goes upstream. The long gap in the supoprt goes upstream.

## 20240805, Update on optics Lukas Nies

Quentin and Lukas

- [ ] Action: How to define non-standard elements on layout DB (einzel lense and electrostatic quad bender in particular).

## 20240528, PUMA@ISOLDE day

indico: https://indico.cern.ch/event/1408349/#10-puma-and-miracls
slides: https://docs.google.com/presentation/d/1xcW4K4cdKBiC9LG7M-uZHdfbfRIM6roRadfZzyzgzEc/edit?usp=sharing

- [x] #task Address points from PUMA@ISOLDE day ⏫ 📅 2024-06-04 ✅ 2024-06-11

To ask:
- Who's taking care of the bender? Joaquim Vollaire
- What is the timeline to provide the ZQNAs? 
- Is bender limitation in both planes? No, only in bending plane and could be increased.

Notes:
- Goal: inform other WPs
- timeline for miracls to be moved from LA2 to RC6? Original timeline was May/June
- Action: Include RC2 scan on discussion with Hanne and Alberto
- Action: Will receive optics requirements from Frank Wienholtz
- Discuss with Lukas about enizel lenses and how to implement
- Discuss with Lukas exit parameters when miracls is on
- Action: Look at transmission for VITO.
- Compare notes with Lukas on Allison scan
- Confirm the voltage of the power converters for zqna
- Baseline seems to be 30 keV
- Action: Look at bender for for larger aperture. Is the aperture restriction in both planes?

- Action: what vacuum signal do we need for the ZQNAs?
	- We are only responsible for the ZQNAs. Confirmed.
	- Ask Erwin for their vacuum signals. We can probably do the same. Confirm with Antoine some reasonable limits before breakdown.  -> Vacuum interlock following ELENA benders (1e-7 mbar)
- Action: Pass info to Antoine and Wolfgang

Timeline from Oliver: 
![[image_20240528.png]]


![[image_20240527-1.png]]

![[image_20240527.png]]

## 20240126, chat with Antoine

- Do not forget the cables
- He will send the cst drawings on Monday
- The current magnet supports move slightly due to the weight of the magnet?
- [x] #task Remind Antoine about the drawings 🔼 📅 2024-01-31 ✅ 2024-01-31

## 20231116, Puma instrumentation

- 3rd instrument box will be added just after miracls (faraday cup and scanner)
- Do elena quads have their own support or are they in girders?
- [x] #task Remind Wolfgang to go see Anton for elena equipment 🔼 📅 2023-11-24 ✅ 2023-11-28

## 20231115, Puma vacuum

- ABT usually orders the seals for kickers and septa
- CF vs ISO standards?
- ABT has responsibility for the elena quads, but nothing else, right? Yes, elena quads and optics
- They will use a spare uhv kicker, so no need to get involved from ABT


# People

- Lukas Nies: fellow, technical
- Oliver Aberdale: project leader
- Magdalena Kowalska
- Jose
- 