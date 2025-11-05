links:
tags:

# Studies
- Someone from ABP
- Someone from RF
- Discuss with ABT team about fellows to help IPFiT

# Resources

mandate: https://edms.cern.ch/document/3126419 "https://edms.cern.ch/document/3126419

ISOLDE: [https://codimd.web.cern.ch/yjTSOPUzQOyCX8v2uF-6IQ?both](https://codimd.web.cern.ch/yjTSOPUzQOyCX8v2uF-6IQ?both "https://codimd.web.cern.ch/yjTSOPUzQOyCX8v2uF-6IQ?both")

nTOF & EA: [https://codimd.web.cern.ch/3z_WRn5HRI-wGpcYsR0VXw?both](https://codimd.web.cern.ch/3z_WRn5HRI-wGpcYsR0VXw?both "https://codimd.web.cern.ch/3z_WRn5HRI-wGpcYsR0VXw?both")

AWAKE & HiRadMat: [https://codimd.web.cern.ch/YPxijzGOTXWQf9Y3X6o3tw?both](https://codimd.web.cern.ch/YPxijzGOTXWQf9Y3X6o3tw?both "https://codimd.web.cern.ch/YPxijzGOTXWQf9Y3X6o3tw?both")

AD/Elena: [https://codimd.web.cern.ch/W_0PMKwYTFa2HixEmilYTA?both](https://codimd.web.cern.ch/W_0PMKwYTFa2HixEmilYTA?both "https://codimd.web.cern.ch/W_0PMKwYTFa2HixEmilYTA?both")

SFT: [https://codimd.web.cern.ch/0xE-z-ggTPe5vo-DxjlM3g?both](https://codimd.web.cern.ch/0xE-z-ggTPe5vo-DxjlM3g?both "https://codimd.web.cern.ch/0xE-z-ggTPe5vo-DxjlM3g?both")

Beam sharing & integrated performance: [https://codimd.web.cern.ch/JR-I8QdKTZ6qlTFq_DDYQA?both](https://codimd.web.cern.ch/JR-I8QdKTZ6qlTFq_DDYQA?both "https://codimd.web.cern.ch/JR-I8QdKTZ6qlTFq_DDYQA?both")

# Meetings

## HiRadMat
- HiRadMat: no critical upgrades needed. Low-energy beam interesting, being tested.
- Could HiRadMat hand over days to MDs once they are done, i.e. tentative MDs.
- NuScope -> 1e18 protons per year, 4-10 s spills, 1e13 ppp.
	- Possible implementation for LS4

## Awake
- Want a single bunch with a very sharp rising edge distribution.
- Monitoring of beam parameters post-LS3.
- Investigate relaxing the overall beam parameters at the gain of reducing variability -> can we analyse the drifting of parameters over time?
- 1e16 protons per year requested.
- Ivan has MD scope for high-frequency measurement, but it is not connected to the technical network.
- AWAKE run length follows exponential distribution.
- AWAKE would prefer a dedicated period rather than low duty cycle.
- Set up could be made without the proton beam for most of the time -> re-evaluate setup procedure.


## ISOLDE target

- JP will communicate with EPC (C. Genton) the modifications needed on the BTY quads upstream of the targets -> probably need to increase limits (test performed in 2022)
Plan:
- First test to be performed with low-intensity, without accounting for overfocusing of beam.
- Second test with high intensity and constraint on overfocusing to avoid damaging target.

## EAST/nTOF

EAST
- Is it worth optimising the ears of the parasitic-tof spill?
- Explore quantification of losses in transfer line
- Could we save time by doubling the accelerated protons and doubling the spill length? -> Irms limited?

TOF:
- Losses at transition crossing in PS -> moving quad from 99 to 15 doesn't help too much
- transfer line upgrades already specified -> new BPMs and magnets with larger apertures (to keep orbit under control and reduce losses)

## Reliability and peak performance, 20250923

participants: P. Arrutia, F. Asvesta, A. Huschauer, K. Li, L. Felsberger, J. Heron, P. Zisopoulos, GP. Di Giovanni, P. Skowronski, T. Argyropoulos

- First study: correlate beam parameters to machine availability
	- Extracted intensity vs. Availability, Brightness vs. Availability
	- basic comparisons could be supported within "normal" RAWG activities -> Action: something to be provided by the end of the year.
- More advanced studies:
	- find more "fine-grained" correlations, e.g. relating to supercycle compositions or specific equipment fault rates.
	- Could be supported within RAWG only with additional workforce: minimum 1 GRAD, ideally 1 GRAD + student 
	- Action: Foteini and Pablo to follow up budget situation.
- Interesting to quantify operational complexity on top of availability. Possible metrics?:
	- Number of trims
	- Natural language analysis of logbook -> expert calls and interventions
	- variability of beam quality reported by users
	- ...
- Finally, include these factors into beam sharing model. Type of question we want to answer:
	- Do we deliver more protons per year to the North Area when running with lower protons per pulse but high availability, or with peak protons per pulse but lower availability?

## ISOLDE meeting, 20250827
- Increase in energy mainly helps for multi-neutron spallation, but not for most products (e.g. basically no impact on fission production)
- Increase in intensity is not fully linear, but is more useful across the board
- Running both targets in parallel will help with setup time and potentially with very low current users. Definitely very far from factor 2.
- Need to work on adjusting optics to focus the beam well on target -> cannot use optimizer because we risk damaging target if waist becomes too tight -> instead generate a few optics for a few emittances.
- SHiP will also run for 1 year during Run 4. This means that ISOLDE could aim to upgrade targets during LS4. Aim could be something like 5e13 ppp.
	- Need to study material limitations.
	- Could we reduce the stress on the target by stretching the pulse by offsetting the ring extractions?

- Airbone activation -> limitation at 2uA.
	- Better ventilation and a new chimney should mitigate this -> not limiting anymore
- Actionable already: go to 3.8e13 per pulse, instead of 3.2e13, so that 40% of the SC will give us 2uA
- Limit from PSB currently is around 5e13 ppp.

Overarching across CERN: need better scheduling tools

## Chat with Foteini, 20250805
- Help with proton sharing model
- Help with SOX and North Area
- 

## Kick-off meeting, 20250725

indico: [https://indico.cern.ch/event/1571961/](https://indico.cern.ch/event/1571961/ "https://indico.cern.ch/event/1571961/")

-  Are we really going to be physics coordinators?!
- I think we need to reduce scope


