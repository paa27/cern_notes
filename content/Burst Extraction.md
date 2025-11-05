Links: [[Projects]], [[Longitudinal beam dynamics]], [[Sloex]], [[PS]]


- [x] Feedback from Matt
- [x] Feedback from Phil
- [x] Feedback from Francesco
- [x] Once you have their feedback I would send it also to Gianluigi Arduini, Brennan for approval with Chiara and Wolfgang in copy before submitting it to NIM A.
- Half-integer and integer resonance schemes were also used in the SPS for similar experiments in the past [].
- Instead of using Fourier decomposition to study the structure of the spill, use [[Wavelets]] to do so. We expect a dynamic feature to be present in the spill
- #idea : Compute the time a particle needs to go from the top of the bucket to the bottom of the bucket. Basically need to integrate the differential equation of the pendulum from p=2 to p=-2 (where p is the normalized momentum coordinate). See remarkable burst extraction notebook.
- #idea : Compute the stretching factor caused by the area restriction of the channels. This is given by the ratio of area of the channel w.rt. total area. It will give an indication of the ripple suppression. See remarkable burst extraction notebook.
- #idea : Compute the Fourier transform of the probability density function shown in the scattering theory of [[RF Phase Displacement]]. This way we can see how far it is from a Gaussian.
- #idea : mention that spice models might be needed to assess the viability of the method.
- #idea Compute kick before entering unstable region somehow. Probably need to do some computation with the emittance and the steinbach.
- #eureka  : with a Hardt condition setup, we can align shots of different energies without a problem! (As long as the dispersion function is still mostly linear). How much multi-energy does this mean?

# Abstract

## Version 1

Within the context of the Physics Beyond Colliders ([[PBC]]) initiative, novel methods of beam extraction from synchrotrons have been explored to satisfy the requirements of fundamental physics experiments. One of such methods aims at providing quick O(ms) bursts of particles relying on a technique known as phase displacement acceleration combined with resonant slow extraction. The technique was already employed in the 1950s for beam acceleration and in the 1980s for extraction, due to its capacity to suppress intensity fluctuations in the extracted beam. In this contribution, a conceptual outline of this burst extraction mechanism is presented. It is shown that millisecond spills of particles with a further MHz structure can be extracted, which could be used for single-energy FLASH therapy treatment. Furthermore, a scheme for changing the beam energy is described, opening the possibility for multi-energy therapy too.

## Version 2

Within the context of the Physics Beyond Colliders ([[PBC]]) initiative, novel methods of beam extraction from synchrotrons are being explored to satisfy the requirements of fundamental physics experiments. One of such extraction methods aims at providing quick millisecond bursts of particles. The technique relies on resonant slow extraction and an acceleration scheme known as radiofrequency [[RF Phase Displacement]]. Similar procedures were already employed at CERN to accelerate antiprotons in the Intersecting Storage Rings ([[ISR]]) and to extract protons in the Proton Synchrotron ([[PS]]). Unlike the standard slow extraction methods employed in current medical synchrotrons, this burst extraction technique is well suited for a delivery of fast pulses potentially applicable to [[FLASH]] therapy. Firstly, this contribution presents the basic theory of the concept within its historical context. Secondly, the beam dynamics and spill characteristics are explored via simulation tools. Finally, the potential of the technique for [[FLASH]] therapy is discussed and the main technical challenges are outlined. It is shown that millisecond spills of particles with a further MHz structure can be extracted, which could be used for single-energy treatment. Furthermore, a scheme for changing the beam energy is described, opening the possibility for multi-energy therapy.

## Final version

**Title**: Slow extraction spills in the millisecond range via rf phase displacement acceleration in synchrotrons

#### Background and aims

Within the Physics Beyond Colliders (PBC) Study Group at CERN, novel methods of slow extraction of proton and ion beams from synchrotrons are being explored to satisfy the requirements of future fundamental physics experiments. Recent studies for Enhanced NeUtrino BEams from kaon Tagging (ENUBET) investigated the extraction of millisecond bursts of particles by pulsing the resonant slow extraction using the main quadrupole circuit [1]. In a similar approach, an acceleration scheme known as radiofrequency (RF) phase displacement [2,3] is studied to control the bursting of the slow extraction.

[1] Pari, M. (2020) Study and development of SPS slow extraction schemes and focusing of secondary particles for the ENUBET monitored neutrino beam. [Ph.D. thesis]

[2] Henrichsen, K. N., and de Jonge, M. J. (1974) Acceleration by phase displacement in the ISR.

[3] Cappi, R., and Steinbach, C. (1981) Low Frequency Duty Factor Improvement for the CERN PS Slow Extraction Using RF Phase Displacement Techniques.

  
#### Methods

Particle tracking simulations are used to explore the characteristics of the extracted beam for application to FLASH therapy.

  
#### Results

It is shown that millisecond spills of particles with a MHz substructure can be extracted, which could be used for single-energy treatment. Furthermore, a scheme for changing the beam energy is described, opening the possibility for multi-energy therapy.

  
#### Conclusions

This technique is well suited for the delivery of fast pulses potentially applicable to FLASH therapy, with the additional benefit that the RF time structure is imprinted on the extracted beam. Nevertheless, technical challenges must be further addressed.

# Paper

Example NIMB paper: [Slow beam extraction from a synchrotron using a radio frequency knockout system with a broadband colored noise signal](https://www.sciencegate.app/document/10.1016/j.nimb.2019.10.005)

Tracking of the manuscript: https://track.authorhub.elsevier.com/?uuid=d47a9326-5d4f-4ef5-ab54-caa3e53c9e54

## Reviewers comments 
  
Reviewer #1: Parameters of the phase displacement acceleration technique were investigated by the analytical and tracking simulations  
to derive targeted single or a few bursts of the resonantly extracted beam.  
The proposal of the burst-slow extraction using the phase displacement acceleration  
 is new and the optimization procedures can be convinced.  
  
I have some questions and comments before recommending the publication.  

Dear reviewer,

Thank you for your questions and comments. We have tried to address all of them to the best of our knowledge and have edited the manuscript accordingly. Please find our responses and edits below, where we work on each point one by one. We'll be happy to address any further questions and comments.
  
**1. Is there any possibility to ramp (not by pulse) the main focusing quadrupole strength at the speed of  
nominal acceleration or fall-down to derive the burst beam instead of the phase displacement acceleration?  
 You are worried about the optics change by the ramping. Is that so serious?**
 
 Response:
 
 The PS is a combined function magnet machine and it is not possible to ramp the focusing units independently from the defocusing ones because they are all connected to the same control system. This is to keep the dipole field constant across the entire machine. However, there is a dedicated pair of quadrupoles that could be used. We have never tested the maximum dI/dt of these quadrupoles and could be a test to add in the future. However, we know from MADX and measurement that they strongly perturb the optics due to the fact that the correction is very localised. For other machines with different hardware, the quadrupole ramp could be a feasible approach.

The impact of the optics will be specific for each machine. In the case of the PS and the PIMMS machine it is important to consider that with quadrupole extraction the entire momentum spread of the beam will be extracted, but with RF Phase displacement only the stopband-width is extracted. The reason why this is important is that both machines have large dispersion vectors at the septum. Losses during extraction and transport in transfer line would become more challenging. The SPS does not have this issue due to small dispersion vector at the septum. However, for the SPS case, changing optics during the extraction would decrease the efficacy of certain loss reduction techniques such as octupole folding or crystal shadowing, as orientation of the extraction separatrix would not remain fixed. For these reasons, we believe that a constant optics alternative to quadrupole sweep is interesting.

Edit:

Added, latex 162, pdf 21'''
...avoiding magnet ramp rate limits and optics perturbations that could render certain loss reduction techniques such as crystal shadowing [citation] or octupole folding [citation] inefficient
'''

Added, latex 162, pdf 22'''
For machines with large horizontal dispersion at the septum, RF phase displacement would have the additional benefit of only extracting the momentum stopband-width instead of the full stack-width, preventing an increase in losses during extraction and transport
'''
  
**2. The extraction rate is 90% level.  Does not the beam remaining in the ring cause any problem in the FLASH medical machine? ** 

Response:

For low energies such as the medical facilities (~250 MeV kinetic energy protons) the beam is lost in the aperture by ramping the dipoles at the end of the cycles. Facilities like MedAustron already dump around 10% of their intensity in this manner in nominal operation. For higher energies like the PS an internal dump can be used. However, if much higher intensities or energies were needed this could become an issue and further studies on radiation protection would be important. 

Edit:

Added, latex 374, pdf 188"""
Further considerations about RF hardware limits and radiation protection issues concerning the beam remaining in the ring are also important to operationally realise the scheme.
"""
  
**3. The frequency ramping speed for the phase displacement acceleration  
should be mentioned for the single and multiple bursts.  
  What is the time interval between the multiple bursts in the multiple burst simulation?  It is better to show the frequency ramp patterns for three bursts simulations. ** 
  
  Response:
  
  We have now added the formula to get the frequency ramping speed df/dt in the 'relevant parameters' section. The proportionality factor F between $\Gamma$ and df/dt has been computed for all machines and has been added to Table 1.  In the PS cavities the hardware expert believes that a ramp rate in the order of 1 kHz/ms would be achievable, but future hardware tests will test this limit. 
  
  Edit:
  
 Added'''
 In practice $\Gamma$ will have a maximum value for a given $V$, since the RF frequency cannot be ramped arbitrarily fast. The ramp rate $\frac{df_{RF}}{dt}$ is given by,

$$\frac{df_{RF}}{dt} = \frac{\eta f_{RF}^2 e V}{\beta^2 E} \Gamma = F(V) \Gamma$$,

where $f_{RF}$ is the RF frequency and $F(V)$ is the proportionality constant between $\Gamma$ and ramp rate in physical units. This establishes a maximum $\Gamma = \Gamma_{max}$ given by,

$$\Gamma_{max} = \frac{1}{F(V)}\frac{df_{RF}}{dt}\bigg|_{max}$$,

where $\frac{df_{RF}}{dt}|_{max}$ is the maximum RF ramp rate. This directly sets a minimum $r=r_{min}=r(\Gamma_{max})$.
 '''
 
 Added: F(V) row in Table 1.
  
**4. In Figure 3, the n-crossed bars are drawn just to the higher n-out direction.   
Does this indicate the n-crossed beam is extracted from the ring?  
If correct,  is the n-crossed beam included in the peaks In Fig. 7?  **

Response:

n-crossed beam remains in the ring. It is the portion of particles that cross the 3rd integer resonance too quickly to be extracted. This happens because as they gain betatron amplitude to reach the septum their tune is dynamically changing due to the voltage kicks from the RF (through chromaticity the change in energy gives the change in tune). If they change tune too fast they will become stable again before reaching the septum and they will stay circulating in the machine at higher betatron amplitude than before.

The reason why n-crossed only points to the higher n-out direction is because theoretically one could extract (n-out + n-crossed) if particles left the machine as soon as they became resonant. This serves as an assymptotic limit but in practice it cannot be realised because tau_T is bigger than 0 and particles will need some time to reach the septum. 

Edit:

Added, latex 294, pdf 125'''
This fast change in tune has the potential to increase the transverse emittance of the extracted beam \cite{javier} and some particles $n_{crossed}$ even cross the resonance region too quickly to be extracted, becoming non-resonant again and remaining in the machine. This reduces the efficiency of the scheme but could be combated by shortening $\tau_T$, as particles would then need less turns to reach the septum. These effects are included in all simulation results. Nevertheless, the simulated dependence of $\bar{\mu}(n_{out})$ remains approximately a linear trend...
'''

Added, latex 301, pdf figure 3'''
The grey vertical lines ($n_{crossed}$) only point upwards since they indicate the additional percentage of particles that would have been extracted if the extraction would happen instantaneously when entering the resonance (i.e. $\tau_T = 0$)
'''
  
**5. In Fig. 8, N has been definitely improved by the optimization,  
on the other hand, n-out seems to be not so clear. You can have a comment on that.  **

Response:

Yes, this is a good observation. In fact, n-out has become slightly worse with the mean relative error rising from 5% to 9%. On the other hand, the mean relative error for N has decreased from 37% to 12%. Our choice of cost function weighs both equally and therefore the latter is deemed preferrable from the optimiser. It is likely that running a different optimiser or the same one with more degrees of freedom (e.g. non-linear frequency sweep), would produce a decrease in both parameter errors, but we decided to keep the procedure conceptually simple since the real-world implementation will likely involve somewhat different boundary conditions anyway. For example, the shot to shot jitter will play a key role in the optimisation.

Another interesting approach would be to express the optimisation as a multi-objective problem with two cost functions C_n-out and C_N, where one solves for the pareto front of solutions, i.e. one solution for each possible weighted sum of both cost functions. In this way one could see the trade-offs of giving more importance to one parameter or the other. We did not want to put too much emphasis on the optimizer part of the paper, but this procedure could be interesting to try in the future.

Edit:

Removed, latex 352, pdf 167'''
Both settings produced intensities within \qty{5}{\percent} of the target for all three bursts.
''' This referred to extracted percent intensity (n-out) absolute error, but we have now expressed it in terms of relative error, which we think is more clear.

Added, latex 352, pdf 170-'''
The optimised settings brought the extraction time down reducing the average relative error in N from \qty{37}{\percent} to \qty{12}{\percent}. The average relative error in $n_{out}$ increased from \qty{5}{\percent} to \qty{9}{\percent}, but since the cost function weighs both errors equally this solution is preferred. A different cost function could be more suitable depending on the specific operational requirements. Furthermore, the solution to this cost function is likely to be non-unique and further optimisation could be possible (e.g. by including more sophisticated control on the voltage and frequency programs). This particular implementation is a simple showcase of the flexibility of the scheme.
'''
  
  
Reviewer #2: The paper shows simulations of fast slow extraction bursts from PS at CERN. The motivation is clear, idea is promising and the paper is generally well written. However, the main deficit of this paper is that the content does not look complete. The most obvious objection is that "proof of principle" is performed in simulations. Simulations are typically an approximate model of the machine and should not be used as proof of principle when complex dynamics near resonances are involved. It would have greatly helped if some measurements were performed and added to the manuscript. Authors have themselves mentioned that the technique is easy to implement.  




  
**1. On line 47, authors say,  "Proton-Ion Medical Machine Study (PIMMS) [7] considered RF phase displacement as a potential mechanism for slow-extraction spills of around 1 s, but it was ultimately discarded due to the strong modulation it would introduce. Longitudinal beam dynamics simulations of the MedAustron synchrotron confirmed this result [8] and concluded that a smooth 100ms spill could be extracted with the operational RF system." Which result? The context and consequence of this statement is not clear. Maybe a reformulation is needed.  **


Response:

The longitudinal dynamics studies showed the presence of strong modulations when using a single-frequency RF, like PIMMS predicted.  We have made the formulation more compact and hopefully more clear.

Edit:

Added'''
In 1999, the Proton-Ion Medical Machine Study (PIMMS) \cite{pimms} considered RF phase displacement as a potential mechanism for slow-extraction spills of around \qty{1}{\second}, but it was ultimately discarded due to the strong modulation it introduced \cite{ma}.
'''

Removed'''
Longitudinal beam dynamics simulations of the MedAustron synchrotron confirmed this result  and concluded that a smooth \qty{100}{\milli\second} spill could be extracted with the operational RF system.'''
  
2. On line 74, What is the difference between "RMS emittance" and "geometric RMS emittance" ϵG,R.M.S?  

They refer to the same quantity. The adjective 'geometric' has been added to distinguish it from 'normalised' emittance (accounting for adiabatic damping) more explicitly, but the terms are equivalent.
  
3. On line 97 Authors mention "This relationship provides an intuitive interpretation: to push a fraction 1/n of the beam into the resonance, the sweeping bucket must have approximately a factor 1/n of the stack area. However, one must additionally account for the diffusive contribution, which makes the relationship less straightforward." Which diffusive contribution, the reduction in ratio of  bucket area to momentum spread? What is the minimum and realistic value of parameter "r"? Can that be controlled and in what range? Some hints on how much can the diffusive effects change the overall results in this manuscript will certainly be helpful.  

The diffusive effects make reference to the fact that the beam distribution does not displace as a rigid body but also experiences a blow-up proportional to $\Gamma$. The phenomenon is parametrised by the parameter $\bar{\sigma}$ defined in Eq. 1. This is what the PIMMS calls 'scattering', but we avoided this nomenclature since it is typically associated with particle-particle scattering in accelerator physics. The blow-up effect is already included in simulation. We believe that the term 'blow-up' could be more clear, so we have decided to use this in the manuscript instead of 'diffusion'.

The reduction in ratio of bucket area to momentum spread is also included in simulation. This is thanks to the fact that the longitudinal dynamics kicks are added in energy first, then converted to dpp. For a single burst or a handfull of bursts we did not see a large impact, which agrees with the PIMMS comment 'These effects are small, but become evident after a large number of sweeps.' For this reason we chose to leave it out of the discussion.

To calculate a minimum r and its control, knowledge of the RF hardware is needed, namely the maximum df/dt and the stability of both voltage and frequency programs. We have added a paragraph outlining how one would compute r from df/dt, so that the minimum r and its range can be easily obtained. For the particular PS implementation we are in contact with the RF hardware team, who are pushing to make this scheme implementable and asses its limitations from a hardware point of view. However, from other RF manipulations they believe df/df=1kHz/ms would be reasonable, which would allow us to have r=0 at maximum voltage. 

Edit:

Added'''
..., requiring numerical simulations to account for this effect.
'''

Replaced: diffusion -> blow-up

Added'''
In practice $\Gamma$ will have a maximum value for a given $V$, since the RF frequency cannot be ramped arbitrarily fast. The ramp rate $\frac{df_{RF}}{dt}$ is given by,

$$\frac{df_{RF}}{dt} = \frac{\eta f_{RF}^2 e V}{\beta^2 E} \Gamma = F(V) \Gamma$$,

where $f_{RF}$ is the RF frequency and $F(V)$ is the proportionality constant between $\Gamma$ and ramp rate in physical units. This establishes a maximum $\Gamma = \Gamma_{max}$ given by,

$$\Gamma_{max} = \frac{1}{F(V)}\frac{df_{RF}}{dt}\bigg|_{max}$$,

where $\frac{df_{RF}}{dt}|_{max}$ is the maximum RF ramp rate. This directly sets a minimum $r=r_{min}=r(\Gamma_{max})$.
'''

Added: F(V) to Table 1.


4. On line 120, "Dynamic effects faster than tau_L will limit the extraction process, e.g. certain particles could cross the resonant region too fast to be extracted." What are these dynamic effects, perhaps some details could be added? Similar to diffusion effects, how detrimental is the assumption of no dynamic effects to the conclusions of the paper?  

Response:

The dynamic effect makes reference to the fact that particles keep changing momentum as they are gaining betatron amplitude due to the RF kicks. They are included in the simulation. The main consequence is that certain particles cross the resonance without getting extracted ($n_{crossed}$). 

Edit:

Added, latex 259:'''
In RF phase displacement the coherent kicks from the RF could make the tune speed of certain particles too large, transporting them back to a stable tune before they can reach the septum. Numerical simulations quantify the severity of this effect.
'''

Edited, latex 319:'''
This fast change in tune has the potential to increase the transverse emittance of the extracted beam \cite{javier} and some particles $n_{crossed}$ even cross the resonance region too quickly to be extracted, becoming non-resonant again and remaining in the machine. This reduces the efficiency of the scheme but could be combated by shortening $\tau_T$, as particles would then need less turns to reach the septum. These effects are included in all simulation results.
'''
  
5. The legend in Fig. 3 is not clear.

Response:

We have added a few sentences to the caption of Fig. 3 to explain the legend in more detail. We hope this makes the plot more understandable.

Edit, latex 326, figure 4 caption:'''
Extracted particles $n_{out}$ v. $\bar{\mu}$. The dashed lines show linear fits to the simulation data. The horizontal lines ($\bar{\sigma}$) indicate the size of the momentum blow-up effect calculated from Eq.~\ref{eq: mubar_sigmabar}. The grey vertical lines show the portion of particles $n_{crossed}$ that crossed the resonance but did not get extracted. They are only added in the higher $n_{out}$ direction since they indicate the additional percentage of particles that would have been extracted if the extraction happened instantaneously when entering the resonance (i.e. they express the asymptotic limit when $\tau_T = 0$).
'''



## Version 1

**Title**:  Resonantly extracted spills in the millisecond range via RF phase displacement acceleration from synchrotrons

### References

FFAs using phase displacement: Jones and Pruett - COMPARISON OF EXPERIMENTAL RESULTS WITH THE THEORY.pdf

FFAs unstable modes of acceleration (beam goes on and off crest): Mechanisms for nonlinear acceleration in FFAGs with ﬁxed RF

-  There are two ways in which the true difference equations can deviate from their approximate differential counterparts: by exhibiting instability and stochasticity.

Marco Durante in [[FRPT 2021]]:

- In cyclotrons, 3D conformal scanning doesn't work because one period is in the order of a few seconds (This is also applicable to synchrotrons!) -> Alternative: transmission beam and sacrifice the bragg peak, rely only on the flash effect.

- Their alternative is to use 3D range modulators.

From Anna Subbiel in [[FRPT 2021]]

- It is not clear what are the necessary delivery parameters to achieve flash effect -> Motivate the use of variable timescale RF systems like barrier buckets to test this.

### Simulations

Script: \henontrack\scripts\flash\flash_spill_in_Gamma_Delta.py

- ps_flash_dpp_scale_1_v0p2MV_Deltam0p6to0p6_Gamma1em3to0p25: The condor time was too short and some of the jobs were aborted.
- ps_flash_dpp_scale_1_v0p2MV_Deltam0p6to0p6_Gamma1em3to0p25_bis: I had the ramping in the wrong direction which caused the beam to be captured by the buckets and carried to the resonance, like in unstacking but without reducing the voltage.
- ps_flash_dpp_scale_1_v0p2MV_Deltam0p6to0p6_Gamma0p1to0p5: first really useful simulation! I learned that it is not necessarily true that ramping the bucket faster will give you a shorter extraction, although I thought this was the case from my poster... In the poster I was using gaussian distributions, maybe that's why? In any case I need to push the beam closer to the resonance to start with and also explore smaller gammas and vary the sextupole strengh S (this I will do for the next next scan)
- ps_flash_dpp_scale_1_v0p2MV_Deltam1p2tom0p6_Gamma0p01to0p5: The real deal, I will base the paper on this one!
- flash_spill_optimise_in_Gamma_Delta.py Multi-shot optimisation. I will create an example for 3 bursts of 30000 turns each. Already the parameters computed from my analytical estimations give quite impressive results!
	- The measured intensities were [0.375, 0.317, 0.21], measured time were [29126, 34040, 28043]
-  A good guess: [3.00892346e-05 3.44753011e-05 4.77527715e-05], the current Gamma guess is [0.20182252 0.22789334 0.20065622], better guess Current voltage guess is [3.00891869e-05 3.44754672e-05 4.77526814e-05], the current Gamma guess is [0.20182237 0.22789337 0.20065621]. Solution: Solution xmin = [3.00891814e-05 3.44754705e-05 4.77526847e-05 2.01822368e-01 2.27893365e-01 2.00656212e-01]
- Best guess: [3.01171571e-05 3.51888543e-05 4.76403580e-05 2.02229274e-01
 2.27691761e-01 2.19554427e-01]
 - Guess with very good intensity and turns: [2.72438282e-05 3.60440027e-05 6.68650583e-05], the current Gamma guess is [0.21332157 0.23414664 0.23632547]
![[spill.png]]

![[Pasted image 20220126150244.png]]

![[Pasted image 20220126205230.png]]

# FRPT plots

SWAN: https://swan001.cern.ch/user/paarruti/notebooks/PS/flash/frpt_plots.ipynb

#images 

![[Pasted image 20211117132129.png]]
![[Pasted image 20211117132137.png]]
![[Pasted image 20211117132207.png]]

![[burst 1.gif]]

# Links

sRF system in the [[MedAustron]] machine (includes transfer function): https://accelconf.web.cern.ch/ipac2016/papers/mopoy001.pdf

All data and plots are generated in notebooks in: https://swan001.cern.ch/user/paarruti/notebooks/PS/flash/


# Choice of parameters

We have requirements coming from two sides:
 - [[FLASH]]: A few bursts, O(1). Spills O(3 ms) for a small machine. If we take [[MedAustron]], with a revolution frequency around 400 ns we get something O(10k) turns.
 - [[ENUBET]]: Several bursts, O(10), Spills O(10 ms) for a big machine. If we take [[SPS]], with a revolution frequency around 23 us we get something O(1000) turns.

I will be studying the [[PS]] implementation, since it's the one I will have most available for MDs. I will settle for a middle ground of 5 bursts at 5k turn duration.

# [[RF Phase Displacement]]

## Voltage and Frequency program

Very simple initial program:

The frequency is swept across the beam's frequency spread linearly. This procedure is repeated as many times as bursts are needed, leaving the desired gap between bursts.

The voltage is turned on during the sweep and turned off while waiting between sweeps:

![](https://codimd.web.cern.ch/uploads/upload_7558efd102d071058665b5424882d176.png)

1 kHz variation in 1 ms is reasonable but we would need to look at the specs of the system to know.

### Optimized program

I try to use an optimizer to find treatment solutions of multi burst, single energy extraction. The main script is in henontrack/scripts/flash/flash_spill_optimise.py

![[Pasted image 20211115210021.png]]

First attempt by hand already looks promising!

Powell found this set of voltages for a one third optimisation: x: array([4.21627439e-05, 4.21627439e-05, 1.28060096e-04]). It works quite nicely!

![[Pasted image 20211115230436.png]]
![[Pasted image 20211115230452.png]]

#### Looking at ps_rf_displacement_spill_optimise_1to6_bursts_corrected

I used the Powell algorithm and an initial guess of 4e-5 GV.

Best 3 shot with h8:

![[Pasted image 20211116103205.png]]

Best 3 shot with h16:

![[Pasted image 20211116103249.png]]

Best 6 shot with h16:


![[Pasted image 20211116103404.png]]





## [[Spill]]

I choose a burst of 5000 turns (10 ms) and a scheme of 2 bursts for the [[PS]] (these numbers are somewhat arbitrary) We get the following spill:

![](https://codimd.web.cern.ch/uploads/upload_2d6aded5df76d5d579d7ea2e4f42a417.png)

The frequency domain shows the peaks at the RF frequency and its harmonic (this is unavoidable):

![](https://codimd.web.cern.ch/uploads/upload_5501e30320f9d25e5cd04b78c6603e25.png)

Some preliminary stuff (burst 10k turns, voltage 100kV, h8):

![[pspace_map.png]]

![[spill_in_freq.png]]

![[spill_in_time.png]]

![[pspace.gif]]

### Lessons so far

- We need to keep $\Gamma$ well below 1 for a sizeable extraction.
- The fact that we specify x turns doesn't really mean that the spill will take that long, specially if we only need part of the beam to get out.
- We have scanned between 2kV and 2000kV so far.
- Shots with high voltages had massive capture rates and the beam should probably be started farther away in simulation.
- Beam trapped in the bucket will lead to a slow small drip in the extraction over time
- Let's run a simple and quick simulation with longish burst turns, but specially moving the beam further so that no beam is trapped when turning on the RF.
- **We can push part of the beam to the other side of the resonance! This is one way for multishot slow extraction (ping-pong scheme)**
- Thought: maybe smaller momentum spread allows for easier execution of this technique.
#### Taking a look at /eos/project-s/sloex/paarruti/henontrackData/ps_rf_displacement_spill_50to1000kV_100to100kturns_3to3000stopbands

- Good example of potential for multishot: 52 (10 ms spill, 50% of particles leave)
![[Pasted image 20211115192936.png]]
- Good example for single shot: 58 (very linear, 30 ms), 57 (most particles leave, but slow 80 ms)
![[Pasted image 20211115193004.png]]
- 80 ms spill, 1 shot: 45
- SHot 8, for multishot too
	![[Pasted image 20211115192843.png]]
- Shot 30, quite good for multishot:
![[Pasted image 20211115193354.png]]

#### ps_rf_displacement_spill_Deltam0p9to0p9_Gamma1em3to0p25

- Shot 23. THE single shot?

![[Pasted image 20211115193304.png]]

#### ps_rf_displacement_spill_dpp_scale_0p25_Deltam0p5to0_Gamma1em2to0p25

Smaller momentum spread really makes it work! My guess is that since the speeds are high and the distribution is stretched during extraction we will be ok even with small dpp (to be checked)


![[Pasted image 20211116000404.png]]

#### ps_rf_displacement_spill_dpp_scale_0p25_Deltam0p9to0_Gamma1em2to0p1

The single shot example:

![[Pasted image 20211116105001.png]]

#### ps_rf_displacement_spill_nocorr__dpp_scale_0p25_Deltam0p9to0_Gamma1em2to0p1

Longer shot:

![[Pasted image 20211116210635.png]]

Shorter shot:

![[Pasted image 20211116211049.png]]

Even shorter shot:

![[Pasted image 20211116210839.png]]


## Scattering

#theory:  https://cds.cern.ch/record/1256629/files/ISR-73-31.pdf
#simulation:  https://cds.cern.ch/record/1255381/files/cern-isr-rf-72-28.pdf

After each sweep, the beam's dpp width grows. This scattering comes from the fact that different particles get accelerated by different amounts by the RF. The difference is larger the more the bucket is fish-like. In fact the scattering is proportional to $\Gamma$ and can be found in [[RF Phase Displacement]].  Here, with $\Gamma \sim 0.5$ (quite big):

![](https://codimd.web.cern.ch/uploads/upload_b1baa20e186007ba8701d471ab92b17f.png)

, where the legend shows the number of sweeps. We can also see that some particles cross to the other side of the resonance and are not extracted.

The standard deviation grows and the mean drifts away from the resonance, as the stack gets 'eaten' only on one side. Each point represents one extra sweep of the bucket:

![](https://codimd.web.cern.ch/uploads/upload_a4114c44fe4e02e29652c11dd0f805a0.png)

where the orange line is the blow up from theory.

![](https://codimd.web.cern.ch/uploads/upload_9fbe3b8726054b8d8b6efa004bd005eb.png)


Also, due to this widening of the stack, the same voltage and frequency program extracts less and less particles:

![](https://codimd.web.cern.ch/uploads/upload_c3a9a66ba7b448b04db855986e1addcd.png)

This can potentially be compensated by adjusting the frequency and voltage programs from burst to burst by some factor (maybe feed-forward scheme).

### Simulations

- One sweep, scan $\Gamma$, initial stack-width $\delta_{0}$: Turn cavity on, no magnetic ramp. Let beam adjust to the new phase space. Sweep

## Voltage limitations

For a given voltage and RF harmonic, we have some limitations on the burst extraction we are allowed to do. Here I show this limitation (computed from theory) for the PS equipment V=200kV operating at h=8 and beam energy of 24 GeV. The orange line is 200kV, while the blue and green lines are one half and twice this amount, respectively:

![](https://codimd.web.cern.ch/uploads/upload_aaa395cb74c034bb56fa325e02b59e1e.png)

We can see that the more intensity we want to extract in a burst, the slower we must go with the sweep for a fixed voltage. This is simply because the area of the bucket decreases the faster we accelerate.

The dashed black line shows the average number of turns that a particles takes to leave the machine, calculated from [[Cornelis formula]].

This establishes another limit for the burst, since a burst that is too fast won't allow enough time for particles to leave the machine and they will end up on the other side of the resonance.

## Chaotic or not?

- Look at section in [[Longitudinal beam dynamics]]

## Adiabatic or not?

- Look at section in [[Longitudinal beam dynamics]]

 - Can we quantify the adiabatic nature of the process. 
 - The quicker the sweep, the less adiabatic the process will become. 
 - We should compare the speed of the process to the synchrotron tune. In fact we can make a plot of the synchrotron tune as a function of amplitude and compare it to the timescale of the sweep.

## Combined with quad sweep

The RF displacement can be combined with a quadrupole sweep similar to that used by M. Pari, to achieve even larger tune speeds:

$$\frac{dQ}{dt} = Q' \frac{d}{dt}\Delta p / p + \sum_i \frac{\beta_i}{4\pi} \frac{dk_i}{dt}$$

## Numerical optimization

Can we have an algorithm that plays with the frequency program and the voltage program to deliver the best pulsed extraction?

The main parameters: start frequency, end frequency, length of ramp, voltage (voltage ramp too, but we could fix this to start with).

## Time structure

We know that the time structure is changing over time, so maybe we can use something like this: https://tftb.readthedocs.io/en/latest/quickstart/intro_examples_1.html to show the evolution of the harmonics over time.

# [[Unstacking]]

We can use an RF to pick up part of the stack from the waiting beam and drop it at the resonance. The opposite technique, stacking, has been previously used to build a large unbunched stack from several injections.

Multi-energy extraction seems even easier with this technique, as long as the machine has enough aperture and the[[ RF]] has enough frequency range.

Could we exploit several resonances instead of needing to move the [[quadrupole]] circuits and the [[tune]] around? This sounds like a complicated scheme, but not impossible.

# [[Quadrupole pulsing]]

Technique used by M. Pari for 

# Debunching in transfer line

The short bunches extracted will naturally debunch due to their different momenta. The beam debunching in a drift is given by:

$$\Delta t = t_M - t_m = t(p_m) - t(p_M)$$,

ignoring the added transverse path length. The momentum range is determined by the extracted stopbandwidth, which is no more than $\Delta p / p = \delta = 1%$ for typical machines. We define the minimum and maximum extracted momenta as:


$$p_{m, M} = p_0 (1 \pm \delta/2)$$

The time for a particular momentum is expressed as:

$$c t_i = L/\beta_i = \frac{E_i L}{c p_i} = \frac{L E_0 (1+(cp_i/E_0)^2)^{1/2}}{cp_i}$$


The plot below shows the debunching as a function of distance for a 24 GeV beam and a 250 MeV beam. The different curves illustrate the stopbandwidth:

24 GeV

[image here](https://codimd.web.cern.ch/uploads/upload_0e5d7ed73855ce6b6e023dcc099703c4.png)


250 MeV

[image here](https://codimd.web.cern.ch/uploads/upload_80facc2fe9a1b0cddf99dcaa9a70ebd1.png)

In fact, there is no real need to compute the exact solution, as the first order transport map for a [[drift]] gives pretty much an identical answer. The black crosses here illustrate the o(1) calculation for the 250 MeV case:

![](https://codimd.web.cern.ch/uploads/upload_7bfb0caf210dd3d7d476c377d8995a9a.png)

It can be seen that the debunching effect will be greater for lower energy machines (roughly like $1/\gamma^2$).

# Meetings

## Michelangelo, 02022022

Questions: 
- For the SPS transfer function, did you take a single PC measurement and used it as input or did you average?
- Half integer

Bursts of 2-10 ms, every 10 or 100 ms (10 Hz)








