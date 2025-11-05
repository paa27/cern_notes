links: [[Empty bucket channelling]], [[SPS]], [[Sloex]]
tags: #idea 

The non-linear acceleration of the empty-buckets can be used to add a sort of focusing term to the $A_x$ of particles as a function of $\delta$, which effectively reduces the extracted separatrix width and extracted emittance. Here shown for the h=4620 system in the SPS

![[Pasted image 20230704151041.png]]

The mechanism can be understood in longitudinal phase-space:

![[Pasted image 20230704153313.png]]

![[Pasted image 20230704153323.png]]

And the density plot clearly shows this thinning of the momentum distribution:

![[Pasted image 20230704151420.png]]

In order for this phenomenon to occur, the bucket height must be roughly a factor 2 the size of the stopband, it seems empirically. Also the bucket must be aligned so that the edge of the bucket touches the edge of the 1sigma stopband ($\Delta_{RF} = 1 + d_{rms}$).

# Experimental observation

 EBC with 200MHz cavity. Ideal $\Gamma \in [0.04, 0.06]$ , which means approx. 0.1 MV (observed in meas.):
 obtained from: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/0_thesis/losses_MD27072022_simulation_to_data.ipynb
 
 ![[Pasted image 20230725112103.png]]

Separatrix width and height: 

![[Pasted image 20230726090829.png]]

Expected landscape as a function of $\Gamma$:
obtained from: https://swan-k8s.cern.ch/user/paarruti/notebooks/0_thesis/nonlinear_appendices.ipynb

200 MHz:

![[Pasted image 20230726091005.png]]
800 MHz:

![[Pasted image 20230726153751.png]]


Bucket height vs. voltage vs. Gamma table (average Gamma used):
computed in: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/RF_channelling_first_numbers.ipynb

200 MHz

![[Pasted image 20230726105833.png]]


# analysis MD20230802

Change in width (computed using BSG with correct phase advance) between EBC optimal and EBC off:

![[Pasted image 20230802141741.png]]

Initial broad scan with 0.08MV:

![[Pasted image 20230803112849.png]]

Finer scan with 0.08MV:
![[Pasted image 20230803113039.png]]
Broad scan with crystal in with 0.08MV:

![[Pasted image 20230803113505.png]]

Broad scan with 0.16 MV:

- [x] #task Post-mortem analysis of EBC for separatrix overlapping 🔼 📅 2023-10-05 ✅ 2023-09-14


![[image_20240131-9.png]]


![[image_20240131-10.png]]


# Analysis of MD26072023

notebook: 1_Projects/SPS/empty_bucket_channelling/MD_OP/MD20230731

- [x] #task 📅 2023-08-01 ⏫ Check if the reduction in extracted intensity and the BSG signals match with what we expect from simulation. ✅ 2023-07-31
	- [x] Fix NXCALS fetcher so that it preserves column name: device/property#field
	- [x] Fix NXCALS fetcher so that `selector` column is not repeated several times

The increase in losses coincides with taking the TECS out at 17:25pm:

![[Pasted image 20230731162552.png]]

Towards right: beam capture. Towards left: beam too fast

![[Pasted image 20230731161734.png]]

During the critical part of the scan (region of intensity reduction), we had some shots at lower intensity!

![[Pasted image 20230731161700.png]]




# Simulation study with lossy septum

notebook: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/0_thesis/losses_MD27072022_simulation_to_data.ipynb

I will perform a proper simulation scan without the crystal where I compute septum losses for different EBC configurations

- [x] #task 📅 2023-07-28 ⏫ Implement septum with losses on henontrack slow extraction. ✅ 2023-07-28
- [x] #task 📅 2023-07-28 🔼 Set up simulation for EBC with loss estimation ✅ 2023-07-28
- [ ] #task Incorporate local shadowing on simulation 🔼
- [ ] 

Extracted phase space with phase advance:
![[Pasted image 20230728112439.png]]
Extracted phase space without phase advance:
![[Pasted image 20230728112558.png]]

We can see the difference but it is small. Anyway, let's keep it like this.

## Spiral step study

- Second, we will do a calibration of the spiral step and the losses by changing the bump height. In the henontrack module this is done by adjusting `x_septum` in the `utils.machines['sps']` dictionary.

SPS spiral step v. SPS bump size:

![[Pasted image 20230728160330.png]]
A bump size of 0.024 m gives the closest value to a 15 mm spiral step (nominal). Still, the losses at this value seem to be too high:

![[Pasted image 20230728160432.png]]

One of the reasons for this will be that the septum is has not be aligned in angle for these simulations. Still, let's see the loss profile of EBC when using this model

Bug fix: I was not scaling the outer aperture of the septum, that's why the losses increased after spiral step 0.015 m.

## Impact of EBC on losses, study








