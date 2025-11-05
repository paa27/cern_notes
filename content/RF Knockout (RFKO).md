links: [[Sloex]], [[Transverse beam dynamics]], 
tags: #theory 

# Concept

A transverse exciter is used to stochastically push particles into the unstable region of a third integer tune resonance. Typically an FM signal is used, which is swept across the stack in a chirp fashion.

Here is the paper I was looking for! Classic Noda paper introducing the idea of the diffusion equation, albeit not fully explicitly: https://reader.elsevier.com/reader/sd/pii/S016890020303331X?token=51C1D6A2393A9070A400D031688A5112D4A18DE61F50885F0CEB205AFEAFFDD26808C12D2F8F6DE06677F739260077ED&originRegion=eu-west-1&originCreation=20220817092926

They still don't analyse PC ripple within their framework and don't think in terms of the stationary functions, which are the Bessel functions of the first kind, but everything else is there. We can also add a drift term (quad ramp or cose).

Paper on modelling power converter ripple as variation in stable area plus variation in emittance growth coefficient: https://link.springer.com/content/pdf/10.1007/s41365-022-01038-6.pdf

# Ideas

#idea 

- Can we put a stronger noise close to the 1/3 integer so that particles that are on the verge of becoming unstable get a larger kick? A bit analogous to the speed up of [[Empty bucket channelling]].
- Interesting derivations of RFKO are done in: C O M P A R I S O N O F E X P E R I M E N T A L RESULTS W I T H T H E T H E O R Y
O F R A D I O - F R E Q U E N C Y ACCELERATION PROCESSES IN
FFAG A C C E L E R A T O R S (available on my zotero)
- Can we get the detuning with amplitude from the Kobayashi Hamiltonian or from the non-linear sextupole tune shift so that we can guess what the noise bandwidth should be? (instead of guessing with this 'difussion' and 'extraction' region formalism from Noda). I guess as a first approximation one can guess that the range will be from the zero amplitude tune to the resonant tune: $Q(J) \in (Q_0, Q_{res})$. From Lee the functional dependence to first order in action will be: 

$$Q_x = \alpha_{xx} J_x + \alpha_{xy} J_y$$

# Notes

- Noda et al. separate the frequency domain in two regions: the extraction region and the diffusion region. In my head I have them as the stable and unstable regions (?). The idea is to match a high-voltage narrow RF signal to the extraction region and a wider band signal to the diffusion region.
- In the case of chromaticity, it is not only the diffusive process that can dump particles into the extraction region. Synchrotron oscillations can achieve this purpose too. So in some sense we are extracting particles in amplitude and in momentum.


# Studies

## Paper

- Use paper here https://journals.aps.org/pre/pdf/10.1103/PhysRevE.109.054212
	- Asymmetry between arms -> bunched structure.
	- Careful: they use a cosine excitation instead of sine.

## ML

- [x] #task 📅 2025-01-26 🔼 use NN to predict bunch length (potentially bunch shape) and ripple suppression from the macro-parameters: gain, frequency, emittance and sextupole str. -> fit model to the data using MCMC ✅ 2025-05-23

## RFKO islands

I try to understand if RFKO will produce something very similar to EBC when plotted in phase-action space.

location: henontrack/notebooks/RFKO_islands.ipynb
new location: /1_Projects/rfko_fo_spill

I will use the SPS machine as my reference for this study
First I need to check the conservation of the Kobayashi hamiltonian for a non-ramping lattice:

![[image_20240228-1.png]]

![[image_20240228-2.png]]

It works nicely! I also show it normalised:

![[image_20240228-3.png]]

Check that exciter works with sextupole off...

Close to exciter frequency (de-bunched beam):

![[image_20240228-5.png]]

Far from exciter frequency:

![[image_20240228-6.png]]
To produce RFKO channelling, one simply executes COSE into a fixed frequency RF exciter. Let's see if this works at all...

Indeed it does work very nicely. Particles resonate with the exciter near dpp=0 and gain transverse amplitude:

![[image_20240228-8.png]]


![[image_20240228-7.png]]

Do they lock in phase with the exciter? No, this is the incorrect frame of reference! One also needs to account for the chromatic change in tune!

![[image_20240228-9.png]]
Now I will scan the gain of the exciter and look at the amplitude gain:
![[image_20240228-16.png]]

![[image_20240228-17.png]]

#idea : One can use this phenomenon to push particles safely into a large amplitude crystal (in a dispersion free region like we already have)!! Alternatively one could do the same with EBC in a region with large dispersion. 

### Combine with slow extraction

Different offsets w.r.t. the resonance (phase spaces):

![[image_20240719.png]]

#### Time structure:

- [x] #task Write paper on unconventional bunching methods, using either phase displacement techniques or rfko 🔼 📅 2024-09-22 ✅ 2024-10-07

![[image_20240722-1.png]]

If one adjusts the distance to the septum, we can indeed see that particles are slowly drifting away from the crest of the RF waveform. At some point, the growth in transit time due to increase in septum distance is negligible, which can be shown by re-hashing the legend in terms of extracted turn.

![[image_20240809.png]]
![[image_20240809-1.png]]

I also investigated the dependence on the phase advance between the sextupole and the exciter. It seems to be very small, but of course we see the drift w.r.t. the exciter phase:

![[image_20240809-5.png]]
Exciter on (sampled every 3 turns):

![[image_20241219-3.png]]
Exciter off (sampled every three turns):

![[image_20241219-2.png]]
Verification with xsuite (25 ns bunching):

gain = 1/1000 RMS 

![[image_20250808-4.png]]

#### Impact on ripple

Finally, we can try to combine this with actual COSE and see the impact on the ripple. It works and suppresses ripple nicely:

![[image_20240228-12.png]]

No suppression (exciter is not aligned):

![[image_20240228-13.png]]

Good suppression (exciter is aligned slightly away from resonance and away from beam):

![[image_20240228-14.png]]
Good suppression (exciter is aligned away from resonance by slightly into the beam):

![[image_20240228-15.png]]

I do a more detailed scan to finish it off. We essentially get the same curve as EBC:

Voltage 1

![[image_20240228-18.png]]
Voltage 2 (smaller than voltage 1)
![[image_20240228-19.png]]

The beam comes out bunched at the exciter frequency...

![[image_20240228-21.png]]

![[image_20240228-22.png]]


This can be reduced by moving away with the exciter...

![[image_20240228-23.png]]
#### Phase space contours

Hamiltonian taken from: https://journals.aps.org/pre/pdf/10.1103/PhysRevE.109.054212

$$H_{3n} = \delta J + \Omega J^2 + A J^{3/2}\cos 3\theta + \frac{\epsilon}{2}\sqrt{2J}\cos(\theta+\phi_0)$$
In reality, Federico Capoani gives me an extra term to add, which looks as follows

$$ \begin{split} H =& \delta J + A J^{3/2}\cos 3\theta \\ &+
\frac{\epsilon}{2}\sqrt{2J}\cos(\theta+\psi) + O(\epsilon J^{3/2}) \end{split}$$

$$\psi = \psi_0 + 2\pi \Delta_q, \ \ \Delta_q = q_{exc}-\frac{1}{3} - n$$

$$q_{exc} = n + \frac{1}{3} + \Delta_q, \ \  n \in Z $$


![[image_20250221.png]]
Added computation of flow lines:

![[image_20250221-1.png]]

Differences between henontrack and the paper:
- Linear rotations in opposite direction.
- Henontrack exciter uses sine and paper uses cosine
- Henontrack exciter uses as initial phase $2\pi \frac{f_{exciter}}{f_0}$

Fixes: 
- Reverse the rotation in the code.
- Modify the initial phase of the exciter in the code: $\phi \rightarrow \phi + \pi/2 - 2\pi\frac{f_{exciter}}{f_0}$

Comparison:
![[image_20250306.png]]
![[image_20250306-1.png]]
Indeed, the beam bunching can be explained because the stable area size is reduced when the exciter and the driving term are in phase:

![[image_20250306-2.png]]

We can plot the size of the stable area as a function of dpp and the exciter phase:

![[image_20250320-2.png]]

This also gives us a nice visual of what's going on: far from the resonance, there's no preferred phase, but as we get closer, the size of the stable area is reduced for the case where the particle is on phase with the exciter.



## RFKO for ripple suppression

- [x] #task Test quadrupole RFKO exciters instead of dipolar ones. 🔼 📅 2024-11-30 ✅ 2025-03-10

I run a scan on the RFKO frequency for a fixed gain of 1/30 sqrt(emit_x) for a 50Hz ripple:

![[image_20240314-1.png]]

Similar curve for 100Hz ripple, gain here is 1/40 sqrt(emit_x):

![[image_20240722.png]]

Same for 1/100th of sqrt(emit_x), 100Hz:
![[image_20240722-7.png]]

Other properties. The key difference is that RFKO does not leave particles in the ring!

![[image_20240722-2.png]]

The equivalence to EBC is almost perfect. There should be a way of (pseudo) equating them by using the change in Hamiltonian.

If we combine the manipulations, both effects do seem to add up in terms of ripple suppression:

![[image_20240314-3.png]]

But for very small exciter offsets, there is no ripple reduction... Is it possible that we can conceptualise a perfectly aligned exciter as an additional sextupole term? In this case -> higher sextupole strength -> less spread in transit times -> worse spill quality. The effect on other quantities remains unchanged:

![[image_20240314-4.png]]

- [x] #task Systematic study of mono-frequency RFKO on spill quality and beam properties. 🔼 📅 2024-04-14 ✅ 2024-10-24

### Implementation in the SPS

Chat with Kevin -> Talk to Tom Levens so that he can show us how to interact with the FESA class.

Access FESA class through NavPy

Device: SPS.BQ.CONT
- exMode: Pulse
- nbOfTurns: 200k
- nbOfMeas: 1
- exEnableH: excitation activated?

SPS AutoQ application:
- Setting -> advanced -> specify the start time and horizontal plane
- Set start tune and end tune to the same value
- the ramp time is probably in number of turns
- the excitation length is in number of turns

- What is the max gain in number of H-sigma at flattop (400GeV)?

At injection/extraction:
$$n_{i, e} = \frac{\sqrt{\beta_x}}{\sqrt{\epsilon_{i, e}}}\frac{BL}{B\rho_{i, e}}$$

Take ratio and use kinematic relationships:

$$n_e = n_i \sqrt{\frac{\beta_i\gamma_i}{\beta_e\gamma_e}} \approx \frac{n_i}{5}$$



#### Test 20240717

- We have more gain in V due to the plates being closer together
- betx 70 m , bety 30 m

TFB off:
50Hz: 1.005, 1.041, 1.047, 1.151, 1.036
100Hz: 0.15, 0.13, 0.197, 0.222, 0.168

TFB on:
50Hz:
100Hz:

Logbook: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/4108039

- [x] #task Perform analysis on TFB scan 🔼 📅 2024-07-31 ✅ 2024-07-26

We can clearly see exciter on vs. off difference. In this shot, there seems to be a lot of added noise at some frequencies between 20-1000Hz:

![[image_20240723.png]]

The structure seems to be at multiples of 25Hz

![[image_20240723-1.png]]

But it is not present on all shots that have the exciter on:

![[image_20240723-2.png]]

However, it does seem like we always add some low frequency noise.

We can very clearly see the bunch structure introduced by the exciter. The beam is almost fully bunched:

![[image_20240723-3.png]]
![[image_20240723-4.png]]

![[image_20240723-5.png]]

Slow structure:

![[image_20240723-6.png]]

The sent signal has all kinds of structures:

![[image_20240724.png]]

![[image_20240724-1.png]]
#### Test 20240724

scan at around 15:37
end test 15:50

the problems with the signal setting still persist. It seems to be related to the fact that the digitalised signal is not played as a perfect sinusoid by the exciter plates.

![[image_20240725.png]]

- [x] #task Ask Kevin about setting pure sinusoid signals on SPS damper. 🔼 📅 2024-08-09 ✅ 2024-08-12

#### MD 20241007

- [x] #task Create MD request for transverse excitation and inform Tom Levens 🔼 📅 2024-08-19 ✅ 2024-08-12
- [x] #task Prepare for TFB MD 🔼 📅 2024-08-28 ✅ 2024-10-07

MD request: https://asm.cern.ch/md-planning/injectors-requests?mode=b&query=transverse%2520noise

Pre MD:
- [x] Prepare monitoring script:
	- Beam quality from OTR PMT
	- Beam position in transfer line
	- Beam loss at ZS
- [ ] Make sure operators have correct MD cycles.

During MD:
- [ ] Put sem grids in
- [ ] Disable EBC
- [ ] Freeze controllers
- [ ] Make sure TED is in
- [ ] Change gain of BLMs in LSS2
- [ ] interlocks wrt Sara's instru
- [ ] rotation sextupoles
- [ ] extraction sextupoles
- [ ] ZS alignment
- [ ] Crystal alignment
- [ ] Masking of BLMs on ZS


Log:

up to 9:55, gain scan
freq scan

I was acquiring some shots from Alex's cycle until 10:10. I start a new folder freq_scan. -> be more patient with the get!

Bunched beams:

![[image_20241018-1.png]]
Time arrays (the peak just comes from turning on the RFKO at that instant):

![[image_20241030-1.png]]

FFTs:

![[image_20241018-2.png]]

Duty factors:

![[image_20241018-3.png]]

50/100Hz:

![[image_20241030.png]]

TT4 was probably steered here, but oh well:

![[image_20241018-5.png]]

![[image_20241018-6.png]]

## RFKO for emittance reduction

By placing the RF exciter on the correct momentum offset, all particles are roughly extracted with the same emittance:

![[image_20240722-4.png]]

![[image_20240722-3.png]]

On the contrary, for the nominal extraction, we have:

![[image_20240722-6.png]]

![[image_20240722-5.png]]

For a signal of 1/100th sqrt(emit_x) we can clearly see the reduction in separatrix width:

![[image_20240722-8.png]]

## The bandwidth curse

It is common in transverse exciters to utilise chirp function to excite the entire transverse spectrum of the beam. Let's say this is done with a repetition frequency of $f_{FM}$ ( #eureka : This is fundamentally analogous to [[RF Phase Displacement]]). If one averages the dynamics over such a period, a diffusion equation-like behaviour should be seen, as the situation becomes completely analogous to the [[RF Noise Stochastic Sloex]] in the longitudinal plane. However, for integration times shorter than that, $f_{FM}$ will clearly be visible in the spectrum (shown by Noda et al.). This begs the question: Why not input a noise signal directly? What we will see is that the transverse bandwidth is typically much wider than the longitudinal one, at least for low harmonic numbers. 

In the longitudinal plane we have:

$$\frac{\Delta f_L}{f_L} = - \eta \delta$$, where $\delta$ is the momentum spread of the beam and $\eta$ is the slip factor (see [[Longitudinal beam dynamics]]). $f_L$ can be expressed as $hf_0$, where h is the harmonic number of the cavity, yielding:

$$|\Delta f_L| = |hf_0\eta\delta|$$

In the transverse plane we have:

$$\Delta Q = Q' \delta$$, where Q is the tune and Q' is the chromaticity (see [[Transverse beam dynamics]]). The tune is expressed in units of $f_0$ and so we need to multiply through by this quantity to make it easy to compare:

$$|\Delta f_T| = |f_0 Q' \delta| $$. So we can compare these two quantities with a ratio $R=|\Delta f_T  / \Delta f_L|$:

$$R = \frac{Q'}{h\eta}$$. This formula is exact, but not very illuminating. Taking a machine like the SPS, where we are far above transition and the lattice is not 'too funky' (close enough from FODO), the following approximations are justified: 

$$Q'\approx Q, \ \ \eta \approx \frac{1}{\gamma_{tr}^2}\approx \frac{1}{Q^2}$$. So we can get the simple expression:

$$R = \frac{Q^3}{h}$$

That's where we see the curse of the transverse phase space... Our bandwidths are much much wider for large-ish machines. Although for the SPS h=4620 and thus $R=26^3/4620 \approx 4$ 


## Heat equation

[[Heat equation for RFKO]]
## CHIMERA studies

![[Pasted image 20220711152113.png]]

# Specs

## PS

- Transverse exciter in the PS (TFB): https://indico.cern.ch/event/624196/contributions/2519449/attachments/1428704/2193342/TFB_injectors_FB_Section.pdf

At maximum power it can damp 65 um per turn at injection energy of 1.4 GeV. (https://cds.cern.ch/record/1595733/files/CERN-ACC-2013-0215.pdf), which is 31 mm/ms.

In this other paper the quoted rate is 20 mm/ms: https://cds.cern.ch/record/1212911/files/we5pfp075.pdf

# Meetings

## 20250320, Massimo shares overleaf on sloex with exciter

Document created on Feb 10th: 
![[image_20250320.png]]

After I share idea with Massimo and Dora on Jan 31st, after this meeting: https://indico.cern.ch/event/1509974/

Conversation with Dora: 
![[image_20250320-1.png]]

## 20250314, Meeting with RF

- [x] #task Check with RF if the SPS TFB firmware can provide sinusoidal excitations 🔽 📅 2025-04-04 ✅ 2025-08-27

## Corrections on Thomas' thesis

Overleaf link: [https://www.overleaf.com/7679833474xmwpbjrzzhbz](https://www.overleaf.com/7679833474xmwpbjrzzhbz)

- [x] #task 📅 2023-08-10🔽 Give corrections to Thomas on his thesis. ✅ 2023-08-01
- [x] #task Contact Ben Wooley about RFKO 🔼 📅 2025-02-05 ✅ 2025-01-31

## Chat with Tom Levens and Gerd Kotzian

- BBQ allows for 
	- Linear ramp in tone (frequency)
	- Amplitude function exists from chirp to chirp
	- AC dipole can also be programmed for amplitude in each chip, i.e. linear up, constant, linear down.
	- Max rep rate is 1 ms, but Tom will check if this can be increased.
	- Standard to PS and SPS.
	- Quadrupolar excitation can be added instead of dipolar (with this I guess we could run a half integer resonance! Any better?)
	- Max voltage is roughly 1 kV? 5kW running through a 50 Ohm (Look at OASIS)
- ADC allows for
	- Injection of arbitrary signal to be amplified.
	- 7 frequency, amplitude channel pairs.
	- 


# Links

Lots of work from the Japanese (e.g. Noda)
- https://accelconf.web.cern.ch/e02/PAPERS/MOPRI089.pdf
- https://cds.cern.ch/record/928536?ln=en
- Theory of diffusion constant: https://www.sciencedirect.com/science/article/abs/pii/S0168900202013189
