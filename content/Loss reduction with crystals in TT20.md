links: [[TT20]]
tags: #project 

# Table of contents



# Resources

#image of [[TT20]], [[Crystal]], [[Optics]]:
https://docs.google.com/presentation/d/1SybD8MSa9mL92cRyJHPNmJgLEGFULxtVlsU8uAOe15M/edit#slide=id.g74d2d5e07b_0_5

#slides on [[TT20]] [[Crystal]] loss reduction: https://docs.google.com/presentation/d/1gA60WU4RCrwCxsD3Q5sb4QVGLEW-uxx-xGTLGQQCEC4/edit#slide=id.g75cdfcc0e5_0_0

#slides SLAWG [[Crystal]] beamlet tansport [[Optics]]: https://docs.google.com/presentation/d/1YqWuqvnnCpZOuTQpFDHcS7E9VzLf3bGs8gQ2gx8RKNw/edit#slide=id.g75cdfcc0e5_0_0

ECN3 crystals presentation: https://docs.google.com/presentation/d/1Lmty81P8tfmzJFZxlmM30n_U4tpEwfH0EIxr_FukOcg/edit#slide=id.g14d120df5c7_0_9

Martin Tat, link: https://gitlab.cern.ch/abt-optics-and-code-repository/misc/student-projects/tt20-beam-loss-reduction/-/blob/master/Report.pdf ,codilog: https://codimd.web.cern.ch/n6CxAMsuSJOMrrx-Ucfopw#

# Notes

![[Pasted image 20230116104024.png]]
![[Pasted image 20230116104038.png]]
![[Pasted image 20230116104055.png]]


If we rotate the goniometer by 90 degrees, we would have up to 35 mm of vertical half aperture available for the beam ([https://edms.cern.ch/document/2377622/1.0](https://edms.cern.ch/document/2377622/1.0)):

![[Pasted image 20221228144104.png]]

Looking at this sche 

![[Pasted image 20221228144546.png]]

We know that the channelling efficiency is around 50-60% with an acceptance of 20urad. With this in mind, we can conclude that the max. loss reduction will be around a factor 2. We study this a bit more in detail in notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/TT20/notebooks/crystal/crystal_tt20_analyze.ipynb

- The crystal currently available has a thickness of 0.8 mm. The next one CERN will attempt to build will be 1.8 mm.
- The teca longitudinal length is around 0.9 metres. There is only one long 10 m location that would respect this constraint. Still. I think it's worth trying to scan in the forbidden locations.
- For the tecs the longitudinal length is 200 mm (from francesco).
- There's something blocking the beam pipe before the wall:
- Panorama: https://edms.cern.ch/panoramas/viewer?fov=90.00&id=53782833&lat=-7.80&lon=252.48
- ![[Pasted image 20230414092220.png]]
![[Pasted image 20230524133614.png]]
- After the wall it seems like there is space:

![[Pasted image 20230414092308.png]]

The local region is quite packed otherwise:

![[Pasted image 20230414092414.png]]

Default portrait at splitter without crystal:
![[transverse.png]]

# Studies in 2024

Working directory: /1_Projects/TT20/splitter_loss_reduction

The goal here is to compile the basic characteristics of the beam at the first splitter in TT20 to get a feeling of the goniometer, holder and crystal dimensions. Then, we build a more complete simulation model in xsuite and look for loss reduction opportunities.

- [x] Step 0: Characterise current optics 
- [x] Step 1: Play with optics to find local region where: 3sigma_y < 30 mm, core divergence < 10 urad, with emit_y=4.5mm.mrad normalised.
- [x] Step 2: organise analytical tools 
- [x] Step 3: Incorporate crystal from xsuite into tracking and account for the losses properly
- [ ] Step 4: Re-do scans including the crystal losses
- [ ] Step 5: 

### Step 0: Characterise current optics

notebook: nominal_optics_and_tracker.ipynb

rms vertical emittance: 5mm.mrad
rms horizontal emittance: 20 mm.mrad
Baseline optics near the splitter:

![](./Attachments/Pasted-Image-20240117-2.png)

![[Pasted-Image-20240117-3.png]]

Current beam size at splitter (3 sigma):
Horizontal: 4 mm
Vertical: 50 mm

Beam parameters at start of line:

~~~
{'x': -4.196375889948728e-06, 'px': -1.588367397682232e-06, 'betx': 25.61140961850796, 'alfx': -1.8182631713549153, 'epsx': 4.657618792035529e-08, 'y': 1.680456357705187e-05, 'py': 5.882542374923143e-07, 'bety': 114.56054217720835, 'alfy': -3.1783897247478685, 'epsy': 1.1730741050303605e-08, 'dx': -0.021165911564035134, 'dpx': -0.0021057750438990865, 'dy': -0.03858431645938961, 'dpy': -0.0006951067500343904}

~~~
Beam parameters at splitter:

~~~
{'x': -5.48815856636152e-07, 'px': 6.541748082261943e-07, 'betx': 21.84884393059383, 'alfx': 0.43265773561793525, 'epsx': 6.730774195787098e-08, 'y': -0.0013445548386326824, 'py': -8.744500389388947e-08, 'bety': 10598.680844256098, 'alfy': -0.10270736827946682, 'epsy': 2.7071917240299914e-08, 'dx': -0.32942348571785696, 'dpx': -0.03626005121259723, 'dy': -1.7680540772130386, 'dpy': -0.0015563278460281466}
~~~


Conclusion: 
- To use the same holder (30 mm) we need to reduce the beam size by 40%
- This increases the losses by 40% and the improvement for the crystal will be ~50%... Doesn't seem like a good deal.

If one moves upstream, at some point a good location in terms of aperture can be found. The vertical line shows the door, which is pretty much the limit between less than or more than 30 mm with current optics:
![[Pasted-Image-20240118.png]]

## Step 1: Scaling of beam size

notebook: scale_beam_size_at_splitter.ipynb

Fortunately, Yann already created a knob like this in the past [here](https://gitlab.cern.ch/ydutheil/splitter-md/-/blob/master/Optics_and_knobs.ipynb?ref_type=heads):

![[Pasted-Image-20240118-1.png]]

The new settings scale the vertical beam size at the splitter to half the nominal size. I have constructed a linear mapping that I can use:

![[Pasted-Image-20240118-2.png]]
We can now use this knob to construct optics where the beam does not surpass the bender aperture (let's say 3 sigmay < 30 mm):

![[Pasted-Image-20240118-3.png]]

The vertical angular spread is 1.214606540384588e-06 (1 sigma).

Conclusions:
- Yann's knob works very well to scale the optics to a level where the beam fits in the current bender (when 50/50 sharing).
- Putting a local crystal requires a massive kick (~500 urad) because there's not enough phase advance to dodge the blade otherwise.
- On the other hand, the beam divergence there is tiny (1.2e-6 1 sigma), which means that such a large kick would probably cause the beam to be lost somewhere else downstream (I's 400 sigma!!).
- In my opinion **this discards the fully local option**

## Step 2: analytical considerations

notebook: analytical_considerations.ipynb

![[Pasted-Image-20240119.png]]

I compute all the relevant metrics for a variety of beam sizes. It looks like for the nominal case (1x), the beam is just within the 30 mm constraint given by the holder.

![[Pasted-Image-20240119-1.png]]


## Step 3: Redo tracker in xsuite (with real crystal)

notebook: construct_track_crystal_xsuite

1. Beam generation and tracking (will need to go back to pandas df for the splitter):

Initial:

![[Pasted-Image-20240124-1.png]]

Final:

![[Pasted-Image-20240124.png]]
After splitter:

![[Pasted-Image-20240124-2.png]]

2. Tracking through crystal, especially with non-zero tilt

![[Pasted-Image-20240124-3.png]]

Tilt: pi/2

![[Pasted-Image-20240125.png]]

Tilt: -pi/2

![[Pasted-Image-20240125-1.png]]

3. Construct angular alignment routine for beam w.r.t. to crystal. i.e. we will put at px=0 the centre momentum of the portion of the beam that interacts with the crystal.

Activated:

![[Pasted-Image-20240125-2.png]]

Deactivated:

![[Pasted-Image-20240125-3.png]]

It works!


![[Pasted-Image-20240125-4.png|500]]
![[Pasted-Image-20240125-5.png]]

I will re-centre the splitter blade roughly at zero to make computations easier.

I will use multi-crystal array for larger kick angle on volume reflection:

![[Pasted-Image-20240125-6.png]]



TODO: optics rematcher to test different beam sizes

I check the location found with the old routine:

![[Pasted-Image-20240126.png]]

![[Pasted-Image-20240126-1.png]]

I compare it to the nominal (no cry) losses:

![[Pasted-Image-20240126-2.png]]

The loss reduction is 2.23/2.88 = 0.774


## Tracking different methods (possible bug?)

The three tracking methods (cpymad 1.14.0) give similar outputs at the splitter. Although it seems like the linear tracker misses some kind of y-py-pt non-linear coupling?

![[Pasted-Image-20240117-7.png]]

For cpymad 1.15.0 the output of ptc does not match the thin output indeed (Running with less particles, hence the discrepancy):

![[Pasted-Image-20240117-6.png]]
From this I conclude that my studies with the linear matrix tracking are fine, regardless of the cpymad method, except for the coupling term! Let's have a look at the T matrix to confirm my suspicion... Indeed there is a 346 coupling:

![[Pasted-Image-20240117-8.png]]

It might therefore be recommended to perform the tracking with an actual tracker.

# Studies in 2023

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/TT20/notebooks/crystal/crystal_local_2023.ipynb

- [x] #task Prepare slides for Laurent R&D 📅 2023-08-30 🔼 [here](https://docs.google.com/presentation/d/1KCHJBMG2Uw2FWlphOPqXEfsvPd7UGpgjQiNN5qIFU-U/edit#slide=id.p) ✅ 2023-09-05
## Upstream locations eps_y scan

- Let's just stick to tilt -pi/2 (into bottom hole)
- For negative tilt we need to scan negative vertical offsets (move the crystal upwards in this rotated frame)
- We will also give up on volume reflection, the kick is way too small for a single crystal

A very much location option (2.5 m upstream of TCSC) can lead to significant loss reduction if the channelling kick can be multiplied by 2

![[Pasted image 20230818114056.png]]

There seems to be no difference between the channelling efficiency at eps_y = 1x and eps_y = 0.2x , suggesting that the angular spread is coming solely from the momentum spread:
![[Pasted image 20230818114155.png]]
![[Pasted image 20230818114204.png]]

I will recheck what momentum spread I'm using, bc it might be the total dpp of the beam, which is in fact corrected by COSE. Indeed, I'm using the total momentum spread of 1.5e-3. What happens when I reduce this by 1 order of magnitude? The instantaneous stopband is actually more like 1/50th of the total, which plays in our favour.

No, it's actually the tilt of the beam distribution, since the beam is diverging... Changing the emittance will of course have no effect on this.



## Upstream locations and channelling angle scan

- [x] #task 📅 2023-08-18 Implement the option to vary vertical and horizontal emittances (scaling factor) and run scan 🔼 . ✅ 2023-08-15
- [x] #task 📅 2023-08-18 Run scan with different channelling angles 🔼 . ✅ 2023-08-15
- [x] #task Run scan with different vertical emittances 🔼 📅 2023-08-18 ✅ 2023-08-16

Absolute value of kick needed to open a 1.5 mm gap at the splitter, which is roughly the effective thickness (90% percentile thickness).

The single crystal in volume reflection is clearly not enough (unless one goes will back in the transfer line) to open a substantial gap. Luigi says that they can potentially fabricate a crystal with a 300 urad kick. I see two strategies:
1.  Use the larger kick crystal closer to the splitter. Since angular spread at beam centre is smaller, efficiency will be higher.
2. Use the nominal crystal at roughly TCSC - 10 m but reduce vertical emittance to see if this helps with the efficiency.

![[Pasted image 20230815113827.png]]

If one wants to go non-local with vr, the space at s=553 might be exploited:

Panorama: https://edms.cern.ch/panoramas/viewer?id=55608332

![[Pasted image 20230815114923.png]]

Best setting near the door:
![[Pasted image 20230816104139.png]]
Reduction of 25% seems to be the achievable limit

![[Pasted image 20230816104421.png]]


## Upstream locations (fixed)

- [x] #task 📅 2023-08-20🔼 Re-run crystal scans with fixed crystal configuration ✅ 2023-07-28


![[Pasted image 20230811175316.png]]


## 2 fixed locations (broken)

I choose two locations: one where the yellow block is and one directly after the wall. These can be specified with respect to the element

Observations:
- For the thick crystal it seems like it makes no difference to be aligned with vr or ch, because the angular spread is large enough to sample both domains.
- When one moves to positive offset, the downwards kick from ch will kick particles into the blade.
- When one moves to negative offset, the upwards kick from vr will push particles into the blade

Detailed phase-space best case:

![[Pasted image 20230524150812.png]]

Detailed phase-space for worst case:

![[Pasted image 20230524150820.png]]


### thick:

![[Pasted image 20230503175221.png]]

![[Pasted image 20230503175244.png]]

### thin:

![[Pasted image 20230503175301.png]]

![[Pasted image 20230503175320.png]]



## Aligned scan

In this scan I align the crystal to the mean py of the beam within the range that will impinge on the crystal. Then, I apply the desired angular alignment to fit it with the chosen regime, i.e. channelling or vr.

It becomes clear that kicking down is somewhat better, which makes sense intuitively due to the wedged shape of the splitter:

Down (broken): 
![[Pasted image 20230428144758.png]]

Up: ![[Pasted image 20230420093516.png]]

Down with the thinner crystal: ![[Pasted image 20230428144912.png]]




## Not aligned scan

### kick up

![[Pasted image 20230419152137.png]]
![[Pasted image 20230419152149.png]]
![[Pasted image 20230419152212.png]]



### kick down (broken)

![[Pasted image 20230419151047.png]]

![[Pasted image 20230419151631.png]]

![[Pasted image 20230419151639.png]]

![[Pasted image 20230419151649.png]]
# Meetings

- [x] #task Set up a discussion with STI on crystal investigations 🔼 📅 2024-02-23 ✅ 2024-04-04
	- Show beam parameters at crystal (they fit with 50/50 sharing or less)
	- Show the concept from Matt to have two gonios
	- Show the results with xsuite crystal


## 20240124, Resources for Matt in Chamonix

- Martin Tat's summer report, 2019: https://cds.cern.ch/record/2690251 (diffuser, crystal, short septum)
- My masters thesis, 2020: https://cds.cern.ch/record/2749240 (mostly MVR array)
- SPS-CASE WG, 2023: https://indico.cern.ch/event/1288962/ (single crystal, channelling)
- JAP 2023: https://indico.cern.ch/event/1337597/contributions/5634845/  (summary of strategies: optics changes, nonlinear folding, crystals)





## 20231130, Discussion with STI

- [x] #task Check if the beam size can be made small enough for half the beam to fit in one holder from SPS (3 sigma 30 mm) 🔼 📅 2023-12-14 ✅ 2024-01-24
- [x] #task Incorporate crystal losses in modelling 🔼 📅 2023-12-14 ✅ 2024-01-09

- Can we agree on small sy project?
- vertical goniometer for tests in tt20 after ls3
- crystal development required, since the bender is incompatible with current bender
- Goniometer would have to be extremely long to hold the crystal at the center of the beam
- Action: Provide beam dimensions and vacuum chamber dimensions for crystal setup
- Action: Perform parametric scan where the losses in the crystal itself are taken into account.
- few mS/h dose rate with new tcsc, handling should be much simpler
- From RP point of view it is probably better to install the crystal upstream of the door, but from access point of view it's easier to install it after the door.

From pen and paper calculation, the beta function needs to be at most 10k m to fit within the current holder that we have for the SPS:

![[Pasted image 20231206115509.png|500]]


## 20230926, Feedback to Philippe

- [x] #task Give feedback to Philippe Schoofs on paper and find out why I'm included 🔼 📅 2023-09-22 ✅ 2023-09-22

- Section 3.1 ship experiment is mentioned as the motivation for high-intensity facility. I suggest you instead mention ECN3 high-intensity facility in general, since other two competing experimental proposals (SHADOWS and HIKE) are also on the table. You may reference this report: https://cds.cern.ch/record/2847433

![[Channeling2023_manuscript_pa.pdf]]

## Goniometer meeting 25072023

Luigi, Marco, Matt, Francesco
- Matt: follow up on small SY project (multi-year)
- Plan A would be to develop goniometer for LS3
- Plan B would be to develop goniometer for 2024-2025
- Pablo: look for a different location with smaller divergence
- Pablo: specify constraints such as vacuum pipe diameter

## ABT/STI meeting 24/05/2023

- TCSC specs: 
- Are the splitters equally radioactive?
- Do we have blms to distinguish between tcsc and mssb losses? We could do  a beam-based alignment procedure.
- How much would we gain in terms of space by making the TCSC shorter?

## SPS-CASE meeting 26/05/2023

- Luigi: Maybe by putting the crystal downstream of the door we don't have to worry about the local losses generated by the crystal since the area is already activated.

## Chat with Yann 2023

Discussions on splitter: [https://indico.cern.ch/event/938863/](https://indico.cern.ch/event/938863/)

Martin Tat finds best location at s=580, in agreement with my scans. It also agrees in that a single crystal gives around 2x loss reduction in that location. His crystal width is 0.6 mm and mine 0.8 mm so it should be quite close. The name of the elements is mbe.211550. Unfortunately, there really is no room between main bends!

![[Pasted image 20230420133940.png]]

He scans both drifts and elements, we have to be a bit careful. 