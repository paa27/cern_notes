tags: #machine
Links: [[Sloex]],

# Parameters

Length: 77.65 m
$\gamma_{tr}$ = 1.98
Septum displacement: 35 mm
$\beta_x$ at septum: 16.24 m
Normalised sextupole strength: 29.8 $m^{-1/2}$

# Administrative

- Wifi: password: Staysafe20

- Folder for data:

~~~
R:\ACC\BC\MEAS\2021\INVESTIGATIONS\#15948_CERN_P7\20210522_Results\RFChanTest
~~~

# Computing




# [[RF]]

- h=1
- Max V = 4 kV
- All voltages are specified zero to peak!
- Radial loop: 1 mm -> 120 Hz (at 252.7 MeV)

Specs: https://accelconf.web.cern.ch/ipac2016/papers/mopoy001.pdf


# #image

#simulation  schematic: 
![[Pasted image 20210919112442.png|500]]

[[Betatron core]]:
![](https://lh3.googleusercontent.com/sxQVKtRCJhRpdKVM23IElU8_sMoZMhJXuFYFw0gT5FOjFyfbsKEqIuXCTcr-jbZjbGQryxfJc250cee-cNmaSbaK06jJmF1vIvyyaIynTXc3NpjxUq1v0Z6E6nlKrMcSvyUW-Iwbx8I=s0)

Machine schematic:
![](https://lh3.googleusercontent.com/hIWSdAv-fWFY5tQihNOQ4nMh91snPvjK5hkqDUcCQvNUIRms8kwj5syf5E7W8drnpTQX0EuYt1KzKg8xNsU7eK9uuiKXf2lTeoHuPZXhnlj3oHrmk33c1JstZifpoVvwHzcsuonNd8Y=s0)

Machine [[Optics]]:
![](https://lh4.googleusercontent.com/aVTvPhSfYo7s5QvCrFrRZQ5p6OmavoYbnqjpELwbSoOhkNAFmsWuDNGQbkeGIRTSArvUDIysOp9QvCknK2DNpCkXzoJ-dIhsA--xETFYYlhYkj7Lr9Kk27prMqngGSnEfAHSGyGrm0g=s0)

# Ripple parameters

Parameters used by Michelangelo to run his simulations to construct a transfer function of the SPS

![[MedAustronHenonParams.png]]

# Links

Presentation with #image of [[MedAustron]] (mainly sketches): https://docs.google.com/presentation/d/1Ml1OkcAGo_dnis0-BRu6QewNkPmbjldayTGuTJ2N6M4/edit#slide=id.p

# Meetings

## Mar 27th 2023

- 10% loss in septum is fine for the extraction.
- The Hardt condition is broken.
- Further reducing the momentum spread would be nice.
- The bucket voltage is adiabatically reduced to reduce the synchrotron oscillations.
- they are changing the momentum offset but not the bump
- Move towards proper treatment of rfko in xsuite.
- Dale with check how much funding is available from ifast for a student.
- Particle tracking as number 1 priority
- Extraction methods: RFKO + bucket through the stack, number 2
- Number 3: quadrupole driven extraction methods as alternative to RFKO
- 


## Feb 28th 2023

- Collaboration agreement expiring
- 

## Nov 23rd 2022

- Coordinate another date with matt. 
- Another shift in december 17th (rfko). 26th dec shift for sloex optimisation.
- PIN diodes are fully integrated with operational applications.
- Should we involve thomas with rfko. MA wants to share stuff on rfko.
- Collab agreement end next year.

![[Pasted image 20221123131706.png]]

## March 23rd

- IT has not replied to my expired password.
- Can we use the ssq generator on the sextupoles?
- Can we program a double-cose? Copy the two speeds across from the betatron core.
- Do we have scripts for looking at CIVIDEC data live?
- Are the usually quoted voltages (e.g. 1.5 kV for nominal tune wobbling) peak to peak or zero to peak?
- TODO: get reasonable value for $\Delta f$ for a few voltages (max in $4$ kv). Probably write it in terms of $\Gamma$.

## Shift 2022-10-01

- fabien will replace dale.
- RF phase displacement in frpt with medasutron
- 10 shifts, with 5-6 on rfko
- bring Thomas on-board?
- 





