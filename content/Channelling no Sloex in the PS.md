links: [[Empty bucket channelling]], [[PS]]
tags: #md #experiment 

Channelling no sloex MD in the PS
===

## Resources

https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/channelling_no_sloex_22102021.ipynb
https://gitlab.cern.ch/parrutia/henontrack/-/tree/ps_chan_no_sloex

## Notes

- LHC pilot beam, EAST cycle
- Accelerate, loops off, trim frequency, RF on, voltage error 3-4 kV, h6 or h8 for 10 MHz.
- Barrier bucket in h1.
- Total energy at 24 GeV, not 26 like LHC.

## Planning

1. We turn off the beam without phase jump + rotation (we prefer small momentum spread to see the channelling better). From the tomography we expect 

![](https://codimd.web.cern.ch/uploads/upload_fb297361c8b713dd60d88dfb0d608b73.png)

std: 0.1%. I use this value for a truncated gaussian in the simulations.

2. Start with beam far from bucket in dispersive orbit. I did simulations with dpp=0.006 (it looks like for the max voltage we might need to be a tiny bit further to avoid trapping beam in buckets)
3. Turn ON the RF. Simulated: 20kV, 100kV, 200kV. 
    - 20kV

![](https://codimd.web.cern.ch/uploads/upload_c3aaa090a372538e90c00280e85fc492.gif)

![](https://codimd.web.cern.ch/uploads/upload_403dbf6115879d51d5808e7a7da9dedf.png)


    - 100kV

![](https://codimd.web.cern.ch/uploads/upload_4145bb690a1131ab773895cb698d8389.gif)

![](https://codimd.web.cern.ch/uploads/upload_74c6d8e07bd468386973a2133e77604f.png)

    
    - 200kV
    
![](https://codimd.web.cern.ch/uploads/upload_73d0ec017b6b4ea183c7fce24675dad7.gif)

![](https://codimd.web.cern.ch/uploads/upload_f8531fcf72145fba247c3c01f88db22c.png)

Beam gets trapped for 200 kV, that's why STD(dpp) grows after crossing the buckets!


4. Push the beam through the buckets by changing brho. We want to do this at a similar rate to that of sloex (ideally). Rate = dpp_stack / flattop = 0.006/0.4 s = 0.015 [1/s]. In my simulations, starting at dpp0 = 0.006, we need roughly 5e5 turns (look at the tomographs), which accounts for flattop of 1s or so. 
 
NOTE: In principle the RF frequency changes with brho. I estimate that the needed change in the RF frequency will be small ~30Hz

5. Use the tomograph to acquire the time structure of the beam and compare to simulation.

## Possible concerns

- Aperture restrictions. The simulation above had no aperture model... Do we have enough room? I run a twiss with dpp=-0.006, 0, 0,006, which is the rough range of the simulations. Even without using sterring and with the bump on, there seems to be room (plus minus 3 sigma envelope):

- dpp = 0.006

![](https://codimd.web.cern.ch/uploads/upload_25edba21a4719b4eb674c34497bb64ec.png)

- dpp = 0

![](https://codimd.web.cern.ch/uploads/upload_54bfe55555fc516b1f2e8bd6617c2122.png)

- dpp = 0.006

![](https://codimd.web.cern.ch/uploads/upload_aec11d2dab63f12a917aeeec42660001.png)

# Bonus: Barrier bucket

We can do the same with the barrier bucket

Voltage: isolated sine wave at the 6th harmonic

![](https://codimd.web.cern.ch/uploads/upload_28eeaace7808a3644fe65a40b51834fc.png)

Pushing up into the bucket

![](https://codimd.web.cern.ch/uploads/upload_f3f58a865a891e916a99a331e7dd8d90.png)

Hamiltonian channels

![](https://codimd.web.cern.ch/uploads/upload_cdd27538f56544099452f1ec2c280465.png)

# MD Prep

Prep for empty bucket channelling. Cycle: MD6 ..._EmptyBucket

1. We move the resonance away from the beam path using the QSE and turning off the XSE in LSA app suite.
2. Measure the tune with Qmeter2.
3. Measure samplers with PR,BCT-ST, PR.MRP-ST and PA.FREV-SD
4. Simulated frequency is stored in WS->Longitudinal->LL_MD->PA.GSFSIM
5.  We take a shot where the RF is turned off at ctime=900. The way to turn off the RF in the ccc is: WS -> longitudinal -> CPS: LLH84 -> PAX.TREEH84LI -> LkTim -> PAX.R16VMOD1 (Permitted=debunch)
6. We measure with BGI82, the horizontal position. To inject gas send an email to Jose Ferreira (?), no need for reply, and ask the operator to do it. We measure longitudinal structure with the tomo.
7. We mimic the debunched transverse drift with the radial loop and measure the f_rev and do a tune meas.
8. We set the RF simulated frequency at a value obtained from 4.
9. We scan the voltage and record with the BGI and the tomoscope.
10. **Turn off BGI and tomo autosave!!**

# Useful links

Prep MD:

- Bunched drift: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3357652
- Debunched drift, bunched no drift: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3357634
- Actual MD: https://be-op-logbook.web.cern.ch/elogbook-server/GET/showEventInLogbook/3358425

# Beam characteristics

## 4 bunches, intensity 6e10

So you've got at C896 

RMS emittance mean, stdev in eVs: 0.100, 0.008

90% emittance mean, stdev in eVs: 0.392, 0.026

matched area emittance mean, stdev in eVs: 0.425, 0.028

dpp mean, stdev: 3.37e-4, 1.29e-5

based on 5 reconstructions

![](https://codimd.web.cern.ch/uploads/upload_568f98aa7a3ae2754cec1b0a6d750171.png)


# Notes

- We have 1 cavity for the voltage so 100%=20kV.
- Tomo can be autosaved with the file -> Autosave option.
- Turn off TOMO autosave
- Gap relay for Barrier bucket was off! 
- Voltage turns on at ctime 915 and stays on until ctime 1501
- Discuss for implementation of rfsim in ccc.
- We switch to simulated at ctime 900 and end it at.
- Is the frequency correct when switching to simulated?
- We can hook up a device to the finemat and get the frequency being received and the voltage form as a function of time.
- We can change the height of the B-plateau to match the frequency
- Try to capture the beam with the normal RF with no B-ramp
- I completely flattened the pfw currents manually. It is best to use the high level knobs for other stuff.
- SWAN notebook: https://swan001.cern.ch/user/paarruti/notebooks/PS/rf/empty_bucket_no_sloex_md.ipynb
- PS cycle: MD2623_PILOT_24GeV_EmptyBucket
    - PSB cycle: MD_2623_LHCPILOT_Empty_bucket
- Tomo, see users: Tomo-app, Control, Connexions.
- group voltage can be seen in LL_TEST_LS2_ter

# Simulation predictions

![](https://codimd.web.cern.ch/uploads/upload_9a21c3cd0e1f4f60f42b776bcc06c56a.png)
![](https://codimd.web.cern.ch/uploads/upload_34c459f61b4f820672e1e76b3529b04f.png)
![](https://codimd.web.cern.ch/uploads/upload_f4b982397cbe88cecc820be054a7644f.png)
![](https://codimd.web.cern.ch/uploads/upload_e04f50d156071d09a764a46df5bdba14.png)
![](https://codimd.web.cern.ch/uploads/upload_bcc8d2d1d8ae4f32b8e2fcd1dbd96dbe.png)

# MDs

## 24/09/2021

Things to try:
- Put radial to zero, to see if frequencies match
- Vary B-field to see if frequencies match
- frequency measurement
- Increase 10 MHz structure.

Investigation of gsfsim: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3373291


Nominal B-field: 11395 Gauss
Plateau rate: 0.1 Gauss/ms
dB/dt [T/s] = -0.013
B-field [T] = 1.140

## 28/09/2021

- New booster cycle MD2623_INDIV (Intensity 6e10 or so, 4 bunches)
- 24 GeV is in momentum (GeV/c)
- Could we add a max intensity feature on the BGI application? To combat being blinded by dead pixels
- What is pa.gshplrt?
- what is pa.gshdvgain? I will turn it off next time. It's a hereward loop, whatever that means.
- Scan on frequencies with finemet from 476776-476820 Hz (decent results at 476815 or so, some bunching seen via the mrp signal too.)


## 1/10/2021

NXCALS acquisitions, observables, measureables: https://ccde.cern.ch/nxcals/search?query=vadai&mode=b

- VME: virtual machine environment
- BGI,no_ramp, finemet on h_pulse=2, h=4, 6kV, 11:57, but bgi folder says 9:57 (Time is wrong by two hours)?
- BGI, ramp, finemet on h_pulse=2, h=4, 6kV, 12:12.
- New shots starting at 12:33. The other cycle switched off their bgi
- RF oscillations: https://logbook.cern.ch/elogbook-server#/logbook?logbookId=683&dateFrom=2021-10-01T05%3A30%3A00&dateTo=2021-10-01T13%3A30%3A00

## 6/10/2021

The phase loop is off :confetti_ball: 

### Timings

- I try some measurements on the tomo and bgi with flat field. 15:56pm (13 tomo shots)
- I start measurements with channelling fixed voltage (20kV), vary frequency between 476_810-770 Hz (16:34)
- I end frequency scan (16:48)
- Voltage scan starts 10, 5, 2 kV (17:37)
- Voltage scan ends (17:45)
- Finemet start (17:50ish)
- Finemet end (17:58)

### Notes

- Since the voltage turns off in 5 ms, I move the PAX.R16VMOD1 5 ms back, so that there's no voltage left at ctime=900 when the frequency is shifted. Otherwise the beam was still being dragged.
- Now I turn on some voltage on group 1.
- logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3388403


## 22/10/2021

- The folder is 22102021 on the rfchan_data
- Voltage scan with 10Mhz cavity at h16 starts at 1350
- Voltage scan with gas in bgi starts at 1425. (The bgi, like the tomo are two hours slow compared to the actual timing.) 100, 50, 10 pct. The bgi is at integration window 10ms, interval 10ms
- I change the range and integration window of the bgi and redo. Starts at 1431
- Barrier bucket starts, barrier polarity. Voltage 100 pct.
- I move to voltage 50 pct at 1453.
- I move to inverted voltage at 1458, voltage at 100pct, added the finemet voltage setting to the data saved.
- I move down to 50pct at 1506
- We start a scan of the waveform width at 1540
- h3,x4  = pulse harmonic=12. Multiply your harmonic by 4 to get the pulse harmonic. Stop at 1545
- h1 shot?
- h4 at  

### analysis

 #### BGI: 
 
 Notebook: /afs/cern.ch/work/p/paarruti/private/op/rfchan/notebooks/analysis_RF_SX_22102021_no_sloex.ipynb
 
 Script: https://gitlab.cern.ch/parrutia/henontrack/-/blob/master/scripts/ps_studies/ps_channelling_no_sloex_md.py
 
 We have shots at 20kV, 10kV, 2kV, 4kV, 0kV
 
 Measurements:
 
 ![[Pasted image 20211213175907.png]]
 
 ![[Pasted image 20211213175914.png]]
 
 ![[Pasted image 20211213175925.png]]
 
 
 Simulation:
 
 ![[f_rf_sim.png]]
 
 ![[channelling_mu_dpp_slawg.png]]

![[mu_dpp_sim_3.png]]

![[std_dpp_sim_2.png]]

![[I_f_sim_2.png]]
 
 #### Tomo:
 
 notebook: https://swan002.cern.ch/user/paarruti/notebooks/PS/rf/channelling_with_sloex_in_the_PS.ipynb
and: https://swan005.cern.ch/user/paarruti/notebooks/PS/rf/channelling_no_sloex_22102021.ipynb
 
 Barrier buckets:
 
 h1: 064
 h2: 034
 h3: 060
 h4: 071
 h5: 072
 
 ![[Pasted image 20211213133815.png]]
 ![[Pasted image 20211213133826.png]]
 
 Putting them together in the same plot:


 
 Tomos with cross sections at specific moments in time:
 
 ![[Pasted image 20220106121921.png]]
 
 ![[Pasted image 20220106121935.png]]

## 3/11/2021

Planning:


# Simulations for IPAC2022

first data: ps_reproduce_tomos_md2021_no_sx
script: /ps_studies/ps_chan_nosloex_vscan

I put the voltages wrong! I will redo it