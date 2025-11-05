tags: #experiment  
Links: [[RF]], [[Empty bucket channelling]], [[Projects]], [[Sloex]]

# Concept

# Notes
- Guideline: Δt = 25 ns, Bunching efficiency = 1-σ/Δt -> 1, Protons per year = 4e19

-   Is different bunch spacing acceptable? 5 ns (200 MHz) or 1.4 us (barrier buckets achieved in the SPS at this time structure) Yes, provide some specific numbers and we’ll see
    
-   Can the synchrotron frequency be tolerated (if the frequency is well characterised) for bunched extraction? Yes, bunched we give no shits on slow ripple
    
-   Can higher harmonics 1.25 ns (800 MHz) be tolerated (if the frequency is well characterised) for spill smoothing (RF rippling)? No, unbunched we really care about all ripple 
    
-   Should bunched and debunched mode have similar frequency spectra? (except for the bunching harmonics of course)
    

-   Bunched we give no shits on slow ripple
    
-   Unbunched we really care about all ripple (but mostly the fast one)

# Experiment explanation

from: https://arxiv.org/pdf/1504.04855.pdf

A dedicated beam line extracted from the SPS will convey a 400 GeV/c proton beam at the SHiP  
facility [34, 35]. The beam will be stopped in a Molybdenum and Tungsten target, at a center-of-  
mass energy ECM = √2Ebmp ' 27 GeV. Approximately 2 ×1020 proton-target collisions (PoT)  
are foreseen in 5 years of operation.  
The target will be followed by a hadron stopper, intended to stop all π± and K mesons before  
they decay, and by a system of shielding magnets to sweep muons away from the fiducial decay  
volume.  
A neutrino detector consisting of OPERA-like bricks of laminated lead and emulsions, placed  
in a magnetic field downstream of the muon shield, will allow to measure and identify charged  
particles produced in charged current neutrino interactions. It is followed by a tracking system and  
muon magnetic spectrometer.  
An upstream tagger, together with the muon spectrometer of the neutrino detector, will allow  
to detect and veto charged particles produced outside the main decay volume. The fiducial decay  
volume begins approximately 63.8 m downstream of the primary target, and is contained in a  
60 m long cylindrical vacuum tank with elliptical section of x and y semiaxes 2.5 m and 5 m long,  
respectively.  
An straw tagger is placed in vacuum 5 m downstream of the entrance lid of the vacuum tank.  
Its purpose is to help reducing background arising from interactions in the material upstream of  
the decay volume.  
An additional background tagger surrounds the fiducial decay volume, which walls enclose  
30 cm of liquid scintillator.  
The tracking system aimed at measuring the decay products of hidden particles is located at  
the end of the decay volume. It will consist of 5 m long straw tubes organized in 4 stations, with  
a magnetic field of 1 Tm between the first and the second pair of stations. The high-accuracy  
timing information provided by a dedicated detector following the straw tracker will be used to  
discriminate combinatorial background.  
The particle identification system is placed outside the vacuum tank, and it features an elec-  
tromagnetic and an hadronic calorimeter, followed by a muon system made of four active layers  
interlaced with iron.

# Why bunched beam

email from Richard Jacobsson:

One way to detect hidden sector particles and light dark matter is through scattering against atomic electrons or nuclei in a heavy detector medium. The signature consist of no incoming particles, and seemingly out of nowhere the formation of an electromagnetic showers started by the electron that is "kicked" in  the interaction with the hidden particle. It's a bit more involved if it kicks nuclei, but again you would detect a shower provoked by the 'kick" against a proton or a neutron, and nothing else.

  

Only neutrinos could produce similar signatures since they will enter the detector with no signal in the veto systems, but they could interact elastically or quasi-elastically with the atomic electrons or nuclei. The signal would be essentially identical. So neutrinos give rise to an irreducible background this way.

  

However, there is a difference.  Neutrinos are so light in mass that they basically travel at the speed of light. This means that knowing the time of the interaction in the proton target by using a bunched beam and knowing the distance to the detector, plus being able to determine very precisely the time of the signal in the detector, I can tell when there is a risk that the event will have been produced by a neutrino. If I simply veto out a time window around the nominal arrival time, where the window correspond to the longitudinal length of the bunch (e.g. 4 sigma), anything that happens outside of that time window and coming from the interaction point will have been travelling at a speed slower than the speed of light (or faster but it doesn't seem to happen... :-) ), that is, it will be more massive than neutrinos (with a certain significance of some xx %, where xx should be >99%...)

  

Of course, a very light dark matter particle which is given a lot of momentum in its production in the target will travel at a speed which is close to the speed of light making it difficult to distinguish from neutrinos. A heavy dark matter particle which receives very little momentum will instead travel so slowly it will only arrive in the veto window of the next bunch... So, at the end, you get a region in dark matter mass-momentum space for a given bunch length and bunch spacing that allows you to discriminate against neutrinos.  I attach a plot which I produced for the SHiP progress report in 2019, and which you can use to explain, and where you see the effect of having 5ns and 25ns bunch spacing. I assumed sigma~1.5ns and 50m between proton target and detector, I think.

  

So, the guideline:

As much protons as possible in infinitesimally short bunches spaced at 25ns, that still allows you to deliver 4x10^19 protons on target per year! Then you tell me what is realistic...

# How bunched beams

- [[Empty bucket channelling]]
- [[Barrier bucket]]
- [[Multi-harmonic bunched extraction]]

# #image

Courtesy of R. Jacobsson, neutrino background discriminations:
![](https://lh5.googleusercontent.com/m32xKf1Z-SyQ0xfPFJfHsoAuSpqP6Z9FA50d-OZrumySSNBzl-nNWj1WZ4QM9HQqBBNUB1US-A6GDv8INd5w3Y52fIZZEk-Vrpiu4ndM3HeNdvfzQ2s9_iR6cKdewqZpPTmR9KkL03M=s0)

[[Empty bucket channelling]], [[Longitudinal beam dynamics]]:

![](https://lh6.googleusercontent.com/Mr5UNKiLUUvttzmpWkCfT_MFb-C_h3ykT4iiP6B5uLDU_okEuTNfbbtWEhWxUaiPV3iYYn2tArbXlTY60F1bN2V4xevYHCBPHG1tIt0ZsUjAEdIBUe3ow8w4GSmSWHIe5yJQIOQc86g=s0)

![](https://lh3.googleusercontent.com/fT8kGduqyvFteGSxZIAjv_wupa_vHCnCvx7p1nvhUKzvf_gABxab0NQm2XZHYuhN-lS-WRAplaSdikc0oLJd_bTOXWKOkRzxzSX6x438ynUZiUdbWNA4mklZkzGUf1rDiqbPfG5P5s8=s0)

Tomography:

![](https://lh3.googleusercontent.com/zK-j4GSP56tUvxgJv_83N0Z8MG-xjDDRD3eWnLccYvdjK_38Tt8rAi5LvxqGKxkfp9vW9YQwsMpdMFJYnubwUnP6ol_YYiaeBt6lhi1E6OYGBAxeDcwuS7vFgza_8CVUgmy39MTm3JE=s0)

[[Barrier bucket]]:

![](https://lh3.googleusercontent.com/DUbnx7w7GWh0ugtGgJQKPErbD-TLaw8uLyYNBTpTX2k6JUYcdGoCCeZ1yWclnCq8udpkF8RamX3-ZbcfucixakpRP0ua2d4NXgfZPbAIT2x2c3_sxUMWuZigxe49IT6ofP8R2d3CTj4=s0)

[[SPS]] barrier buckets from Heiko: ![](https://lh5.googleusercontent.com/ba0PFI8hbFu8_J3lMXkE9tMuijocsjPajnJGr-elwZGDq-vwegEMpoAgDH1_GnC1lHKxMP8Rltlg6-M97FzNajOfBlk6WESASB9UHgEfF7hGNnb3Jz-RgkvAJnq_Q7xKNB-AKG9NVLY=s0)

[[Sloex]], [[Longitudinal beam dynamics]], [[Steinbach]]:

![[Pasted image 20210920131221.png]]

# Slides

![[Bunched Beams BDF, Arrutia(1).pdf]]

# Links

- Bunched beams for SHiP presentation: https://docs.google.com/presentation/d/1zQzXZiqq6srNP_YQTmbJcOTHqnkdI0DTZIGqaz43NdU/edit#slide=id.ge33ffba5dc_0_0


- SHiP collaboration meeting may 2022: https://indico.cern.ch/event/1151104/

