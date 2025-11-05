links: 
tags: #project 


# Resources

[CodiMD](https://codimd.web.cern.ch/s/RcTxAI1Y4)
[Action from last WS](https://cernbox.cern.ch/files/spaces/eos/user/c/chpasqui/JAPW22%20-Actions%20follow-up_IEFCdistribution?items-per-page=100&view-mode=resource-table&tiles-size=1&sort-dir=asc&sort-by=name)
[JAP WS last year](https://indico.cern.ch/event/1194548/)

# Presentation

TODO: start/end each presentation with one sentence in bold that summarises all points.

- EBC
- Non-local shadowing
- Losses at splitter

Actions:
- SOX WG: 
	- Make a survey of East and North Areas user requirements and rate limitations
	- Test of multi-user operation for the North Area destination on the SPS flat top
- Spill ripple 
- EBC:
	- Evaluate the technical requirements to allow the operation of the SPS 800MHz RF system for empty bucket channeling at flat top
	- Establish a procedure to re-align emtpy bucket in view of automation
- Crystal
	- Evaluate possibility and perform operational test of non-local shadowing in LSS4 for loss reduction
- TT20 splitters
	- Crystal shadowing for splitting efficiency improvements and reduced losses on TCSC?

# Studies

## EBC

- [x] #task Provide details about EBC global vs local optimum ⏫ 📅 2023-11-09 ✅ 2023-11-21

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/jap_ws2023.ipynb

Global:
![[Pasted image 20231102155208.png]]

Local:
![[Pasted image 20231102155309.png]]

The problem with the global optimum is that it seems to affect the macro-structure in the operational implementation.

## Linear ramp shots

I am curious whether the autospill correction is introducing noise at the 12.5Hz range. For this, I use one of my MDs where I linearised the momentum ramp.


First look:

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD_OP/MD20230712.ipynb

There might be a difference but it's quite small:
![[Pasted image 20231102131716.png]]
![[Pasted image 20231102131742.png]]

Second look: GTK data from 14/06/2023

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/operations/jap_ws20223.ipynb

There is still quite a bit of crap in the GTK even when the momentum ramp is linear:


![[Pasted image 20231102140310.png]]

## Vertical emittance

Resources: 
- [CODI](https://codimd.web.cern.ch/NhUV6ec6S8-fWvx2Sr8mxQ)
- [IPP](https://indico.cern.ch/event/1164869/contributions/4891799/attachments/2480155/4257440/sx_losses_ipp_22.pdf)
- 

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/TT20/notebooks/plots_japw_2023.ipynb

- The point: Losses at splitter were bad in 2023. The reason: when we run with small vertical emittance the losses at the blade increase.
- Look at the high-emittance run, losses were comparatively lower in 2023 at that given splitting ratio.
- Make it very clear that this has been an issue since 2021.
- Vertical emittance should be blown-up at the SPS if needed. Booster operators should not be called to increase the emittance on their side!
- Losses in 2022 were low because we ran at high intensity -> high vertical emittance by default.
- Future strategies will involve increasing the beam size in the transfer line using the optics, instead of blowing up emittance
- Longer term advanced non linear manipulation inside the SPS ring using resonances, to make a larger but also more square distribution.

- [x] #task Sort out francesco's resources from mattermost for jap talk ⏫ 📅 2023-11-17 ✅ 2023-11-21

## High intensity

- [x] #task contact Luke on JAP WS and pass him Claudia's resources 📅 2023-11-17 ✅ 2023-11-17



- H*(10): ambient dose equivalent at 10 mm 
- Losses in P42: shielding, beam pipe, collimator, residual gas, upstream losses mostly in bends.

- [Radiation on bridge towards ECN3](https://edms.cern.ch/document/2924384/1) too high (limit of 1mSv) -> monitor with interlock under bridge, blm interlock, loss reduction in this region
- [Radiation on EHN1 ramp](https://edms.cern.ch/document/2931419/1) -> activation levels measurement, consistent with ~ 1pct losses in the tunnel. Fenced area above ramp, reduced losses in collab with BE-EA, removed SEM instru, removed unused beam line magnets, improved beam instrumentation P42, improved shielding P42
	- RP survey along ramp: dose rate reduction of factor 8 wrt 2022
	![[Pasted image 20231116141307.png|300]]
- 
- No shielding downstream of collimator XTCX.X1010003 (?). [Different shielding solutions](https://edms.cern.ch/document/2815402/2) studied.
	- Scenarios: 1 pct losses or accidental beam loss
	- Ramp shielding: entire Fe (much better for losses on shielding), shielding around beam pipe (much better for losses on collimator), no shielding with removed collimator (unacceptable for accidental beam loss or even 1 pct. losses during extraction)
	- Bridge shielding: 1.5 m soil to water, 5 meter river to bridge, 50 cm concrete bridge -> increase bridge shielding: concrete only (factor 80 reduction), concrete and iron (factor 2000 reduction)
- Dose rates due to interaction with residual gas ([vacuum degradation studies](https://edms.cern.ch/document/2959844/1)):
	- Main dose rate reduction of ~40% from 10 → 1 mbar, ~20% from 1 → 0.1 mbar and ~3% from 0.1 → 0.01 mbar
	![[Pasted image 20231116135705.png]]
	![[Pasted image 20231116135737.png]]
Summary for my understanding:
- P42 activation studied. Main focus on EHN1 ramp and ECN3 bridge. RP surveys performed for both. Activation in ramp consistent with ~ 1pct beam loss.
- Vacuum degradation studies performed. Biggest improvement from 10mbar to 1mbar (40 pct) and 1mbar to 0.1mbar (20 pct). After that, marginal.
- Loss reduction needs to be pursued in these areas.
- Possible shielding strategies studied if needed: iron, iron+concrete. Improvements quantified against 1 pct beam loss, accidental beam loss on shielding/collimator.
- Shielding improved in P42 line + loss reduction -> factor 8 improvement in dose rate compared to 2022
- Improvements: vxss removal (air now, needs to be replaced), removed SEM devices, removal of p6 dipoles, survey campaign, collimators were offset (opened in 2023),  
- Next steps: 

![[Input_plenary_HSE_2024_CA - Copy.pptx]]
# Notes

Title: Progress and remaining issues with slow extraction in SPS

- PC ripple issue since May 2022
	- Explanation of problem
	- Analysis of spill, both on acc side and collaboration with NA62
	- Iterations with EPC and outcome in terms of measurement.
    
- Empty bucket channeling: commissioning and experience in operation & future plans
	- Conflict with Francesco on empty-bucket channelling
	- Add EBC on ions?
	- EBC monitoring tools
	- Compatibility with future proposals
    
- Update on spill ripple controller (ABO)
	- TODO: contact Verena and Michael
    
- Autospill impact on spill shape
	- Analyse data with linear ramp vs data with custom momentum ramp
	- [x] #task Do the linear ramp shots still have the low frequency noise at around 12-25 Hz 📅 2023-11-13 ✅ 2023-11-02
    
- Impact of higher intensity on radioactivation
	- Contact Claudia, Matthew
	
- Progress on hysteresis compensation?
	- Contanct Anton and Verena
    
- RF gymnastics improvements (DP/P)
    - Check with Giulia
    - R&D on sweeping buckets (link with Eliott’s talk)
    
- LSS4 (TECA) crystal shadowing test operational
	- Contact Francesco
    
- Ions topics (tbc)
    
- R&D plans:  
    - improvement of DP/P distrution,
    - longitudinal noise
    - Low-density ZS development
    - Crystal R&D (inc. ZS replacement)
- Other topics?   
    - Barrier bucket implementation
    - Vertical emittance and impact on splitting?
    - Check with Francesco for other transfer line issues






# Meetings

## 20231207, workshop

- [x] #task Follow up on ISOLDE EPA 🔼 📅 2023-12-14 ✅ 2024-01-29
- Is the HRS mass separator underperforming?
- Cooler-buncher might be moved to specific transfer lines that need it.
- So are we in for LSA or not?


## 20231201, feedback eliott


- slide 12: The ZS is the electrostatic septum of the SPS. For the PS it's SE? 
- slide 13-14: You will be tight on time, perhaps you can shorten pulse extraction to one slide, focusing on the main points: 
	- show pulses achieved in PS and expolain they are compatible with tests beams for ENUBET, 
	- same method being tested in medical machine for FLASH therapy through MedAustron collaboration and NIMMS (Next Ion Medical Machine Study)
	- general theory and simulation approach outlined in paper. 
	- You can move other stuff to extra slides. 
- slide 19: In phase displacement blow-up the distribution can be uniformised by tailoring the sweep. Only demonstrated in simulation.

- A few acronyms should be explained, at least verbally but maybe also in writing just in case: TFB, RFKO, AM...
- Some axis labels are tiny!

## 12102023, Chat with Matt

- [x] #task Structure JAP talk and talk to relevant people involved ⏫ 📅 2023-10-27 ✅ 2023-10-23

SPS:
- Issue with power converters: outline problematic, studies, and limitations of DCCT measurement
- EBC commissioning, op experience, future plans
- ECN3 intensity limit: RP activation tool from Francesco, impact of intensity increase
- Update on 50, 100 controllers. Integrate them in the controls system
- Autospill impact: 12 Hz and spill shape
- Ions? Spill quality
- RF gymnastics improvements
- Crystal? Check with Francesco (TECA test in LSS4)
- R&D plans: sweeping buckets (show MD in PS), longitudinal noise, crystal extraction (ZS replacement), low-density ZS replacement, crystal R&D
- Barrier bucket and larger vertical emittance

