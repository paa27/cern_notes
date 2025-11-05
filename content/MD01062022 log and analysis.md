links: [[MDs 2022]]

TODO: keep Federico in loop of data
TODO: get higher gain in the losses next time
TODO: explain ebc to NA62

data: /eos/experiment/na62/user/r/rfiorenz/GTKRFtest

user: SPS.USER.SFTPRO2
beamprocess: SFT_PRO_MTE_L4780_2022_V2

notebook: https://swan006.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD01062022_ebc_800MHz.ipynb

### Chat with NA62, 31052022

- Resolution is 70-100 ps
- Acquisition windows are 75 ns.
- Change settings every 10 minutes.
- TODO: set up a zoom room.
- Every datafile will be timestamped.
- data to be dumped on eos.
- drift between 200MHz and 800Mhz to be checked.
- TODO: send 2D scan to NA62

### Prepping

It is interesting that the tune just before extraction is different for my MD shots (0.613) and the current nominal cycle (0.625). Maybe this is an intensity effect or maybe it was a different radial loop? Nominal: 

![[Pasted image 20220531140048.png]]

- The sweep in momentum has now increased to 2.2e-3!
- The initial dpp distance (calculated using horizontal normalised chroma of 0.7) is something like 2.3e-3. In principle I would have expected something like 1/2 the ramp and not something like 1x the ramp.

# Meeting with Mauro

- Can we put federico on the loop?
- Do we also have some slow frequency data of these shots?

The low frequency will overload the buffer since it cannot collect data at that rate
There could be saved data from NA62 in low intensities.
The trigger time is 100 ps or 97 ps.

# 200 MHz scan

v_MV  o_dpp_machine
0   0.67       0.000222
1   0.67       0.000310
2   0.67       0.000398
3   0.67       0.000486
4   0.67       0.000574
5   3.35      -0.000434
6   3.35      -0.000237
7   3.35      -0.000040
9 3.35         0.0007
8.1   3.35       0.000158
9   3.35       0.000355
9.1 3.35      0.000553
10  6.70      -0.000926
11  6.70      -0.000647
12  6.70      -0.000367
13  6.70      -0.000088
14  6.70       0.000191

Correction to the plan:



# Log

1. Set up for 200MHz
	- voltage trim 4470-4480
	- dpp trim 4466-4470
	- phase jump 4465
	- phase back 4485
2. Start 200 MHz scan

- There's a frequency offset related to the RF counterphasing technique that moves us 0.001318575648 in dpp (approx.)
- Scan started 10:18, Scan ended at 16:17.
- Playing around with 800MHz, 1631
- I slow down the ramping from LSA. 1700
- End of scanning at 17:35 with 800 MHz
- 

0.67 MV:

![[Pasted image 20220601134807.png]]

Setting snapshot just in case

![[Pasted image 20220601135109.png]]

3.5 MV:

![[Pasted image 20220601141054.png]]

![[Pasted image 20220601142311.png]]

![[Pasted image 20220601143344.png]]

800 MHz, 1.4 MV, dpp=8e-4


![[Pasted image 20220601160012.png]]

800 MHz log:

![[Pasted image 20220601175850.png]]

200 MHz log:

![[Pasted image 20220601175931.png]]

# Analysis

## Playing around

### slow

From looking at the data quickly, I assume that all the times are in ns. This makes the slow peaks align very well with the 50, 100 Hz lines when looking at the FFT of the TriggerTimes:

![[Pasted image 20220610171702.png]]

I extract the duty factor and the amplitude of the peaks at 50, 100, 150...300 Hz


![[Pasted image 20220610175809.png]]

There's a bizarre 6Hz component on the 800MHz shot (Does this have to do with some kind of slow dephasing?):
![[Pasted image 20220615151517.png]]

![[Pasted image 20220615151445.png]]

I'm trying to understand why the beam comes out mainly in the first second for most settings I put in the SPS. Is it a resonance? something drifting with dpp? Some physics that I'm not simulating? I Checked for other shots with same settings and the patterns are reproducible.

![[Pasted image 20220615190135.png]]

- Shots in frequency domain (it seems like there is an outlier in the reference that matches really well one of the 800 MHz FFTs):
![[Pasted image 20220616104703.png]]

- NA62 (fuchsia) vs bct (skyblue) integrated current:
![[Pasted image 20220616154537.png]]

- The RF frequency is programmed to follow the momentum ramp, but this would be a tiny change in frequency:

![[Pasted image 20220615185126.png]]

In h=4620 the beam is around 400 Hz wide, so this little ramp should have no impact.


Good agreement between BSI and NA62 on the 100Hz component:

![[Pasted image 20220616160358.png]]
We can zoom in with a log scale and also label shots by their voltages and normalise to the total particles in the FFT:

![[Pasted image 20220616163900.png]]

Not so much on the 50:

![[Pasted image 20220616160507.png]]

Hard to say about 150 Hz:

![[Pasted image 20220616160610.png]]

Correlation on extracted intensity between devices in there, but variation in NA62 is much bigger (different colors illustrate different voltages):

![[Pasted image 20220616163207.png]]

I checked the tunes. I don't see anything strange. The tune just before debunching:

![[Pasted image 20220616170135.png]]

From this last tune value we get that the distance to the resonance should be around 2e-3 in dpp (assuming natural chroma of -1).

For the momentum spread I take the ramping function in momentum and verify that indeed there's good agreement with the extraction measured in NA62 for the 0 voltage cases:

![[Pasted image 20220616173226.png]]

So we can get a rough approximation of a total momentum spread of 0.5/400 = 1.2e-3:

![[Pasted image 20220616181602.png]]

From this simple analysis, the beam should mostly be outside the buckets, but as I said... The extraction starts almost immediately, so I don't see how the beam can be so far...

There is no dispersion in the ZS, so ramming the beam into the wires due to the RF seems unlikely:

![[Pasted image 20220617104653.png]]

Let's check the beam loss now:

BLM names:

![[Pasted image 20220617131708.png]]

rough names:

```
blm_names = [
    'SP.BLML.21636.ILS_ZS1',
    'SP.BLML.21652.ILS_ZS2',
    'SP.BLML.21657.ILS_ZS3',
    'SP.BLML.21673.ILS_ZS4',
    'SP.BLML.21679.ILS_ZS5',
    'TCE', 'TPS', '75MST1', '76MST1', 'MST2', 'MST3', 'MSE1', 'MSE2',
    'QD', 'OUT', 'MDLV210222', 'Spare', 'Spare', 'MDLV210305',
    'MBE210330', 'MBE210558', 'MBB210916', 'MBB211368', 'MBE211415',
    'QNLD211511', 'QNLF211600', 'QTLD210106', 'QTLD210280',
    'QNLD210706', 'QNLD210806', 'QNLD211006',
    'QNLD211106'
]
```

I now understand the way losses are computed. It is the property BLRSPS_LSS2-SP.BLML.21652.ILS_ZS2-UCAP/beamLosses_gray (or another BLM name) divided by SPSQC.INTENSITY.PERFORMANCE.extractedIntensity . As you can see it matches quite well:

![[Pasted image 20220617142617.png]]

So now I can use this information to compare the losses in my MD to those in nominal operation.

![[Pasted image 20220617144302.png]]

Normalised:

![[Pasted image 20220617165509.png]]

Nothing suspicious at ZS. The majority of the losses seem to come from the highest voltage setting. This element has a very clean correlation with how close we push the bucket in:

![[Pasted image 20220617165610.png]]


In this one the correlation is not so clean, but it's quite a bit downstream so the tails could have already been cut out:

![[Pasted image 20220617165710.png]]

We can look at all losses:

![[Pasted image 20220617170420.png]]

I try to see if there is any signal in the BSGs. I get noise but also a double peaked structure for some of them. Independent of RF on or off. Ideas?

I'm not sure if the BSGs are open, so I check with Francesco's MD on May 25th when he was using them.

They were in! Note: for the BSGs there's a 'dimensions' key that tells you how to reshape the array so that first array is x/y , second is the acquisition and third is the fit to the acquisition.

![[Pasted image 20220701141035.png]]
![[Pasted image 20220701141043.png]]

![[Pasted image 20220701141100.png]]

![[Pasted image 20220701141116.png]]

![[Pasted image 20220701141137.png]]

![[Pasted image 20220701141145.png]]

![[Pasted image 20220701141154.png]]

![[Pasted image 20220701141231.png]]


### fast

When looking at the fast GTKHitTime, I find that the window of acquisition seems to be more like 100 ns and not 75 ns:

![[Pasted image 20220610172029.png]]

The same can be seen here as a function of time:

![[Pasted image 20220610172109.png]]

There are several outliers... I suspect that this has to do with the tagging system assigning some shots the wrong trigger?

I have realised that the frequency of the RF is probably drifting a little, since it is programmed to follow the COSE ramp. In any case, we are probably having the same effect I was having with the PS, where the revolution frequency is not a perfect harmonic of the acquisition bins. If I take the first few samples only, I can already start to see a structure:

![[Pasted image 20220613194805.png]]

![[Pasted image 20220706103021.png]]


We can also generate a time dependent profile, like the one I used for IRRAD:

![[Pasted image 20220613202442.png]]

Taking a look at the shot with 10 pct of the voltage I find:

![[Pasted image 20220617165111.png]]

Is there really a difference between voltage and no-voltage shots?

Voltage 3.5MV: ![[Pasted image 20220706142518.png]]

No voltage: ![[Pasted image 20220706142619.png]]


I computed the standard deviation as a function of momentum offset for all the 200 MHz shots in windows of 10 ms:

![[Pasted image 20220706164449.png]]

In normalized coordinates it looks like:

![[Pasted image 20220706172144.png]]

SImulation:

![[Pasted image 20220711134302.png]]

Everything combined in one plot:

![[Pasted image 20220712150025.png]]

# Simulation

I try to reproduce the MD results. Especially the feature that the beam comes out of the machine really quickly (in the first second or so), when we have the RF on. 

On important thing to notice is that if one gets too close to the beam, the relative phase between the (not so unbunched) beam and the RF starts to have a huge impact on the spill:

e.g. ![[Pasted image 20220628183616.png]]

vs. ![[Pasted image 20220628183627.png]]

We can already start to see signs of what could be happening with shots like this one:

![[Pasted image 20220629111609.png]]

![[Pasted image 20220629111642.png]]

It seems like the perturbation created in the longitudinal trajectories has a strong impact, pushing a larger proportion of particles into the resonance.

Phase has some effect, but there still is a strong perturbation happening:

![[Pasted image 20220629111832.png]]
![[Pasted image 20220629111914.png]]

Centred phase has the smallest effect (it makes sense bc we are effectively starting further from the resonance, at the trough of the oscillation):

![[Pasted image 20220629112043.png]]

![[Pasted image 20220629112058.png]]

The reference shot looks like this:

![[Pasted image 20220629113002.png]]
![[Pasted image 20220629113021.png]]

The large perturbation mainly disappears when we make the momentum spread large enough (like I check previously!):

![[Pasted image 20220629142011.png]]

![[Pasted image 20220629142020.png]]


Something that I'm trying to understand is if there could be a resonance. For this I will move to xsuite and try to get a good model of the sps with all cavities.

It seems like the cavities are working well: ![[Pasted image 20220629175342.png]]

The tracking is in good agreement with the expected hamiltonian: 
![[Pasted image 20220629184228.png]]

For some reason the monitor stores a bunch of particles at the origin?! -> Losses

