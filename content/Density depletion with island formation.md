links: [[TT20]]
tags: #idea 

# Basic theory

![[Pasted image 20221028153604.png]]
# Study

PRAB bending: https://journals.aps.org/prab/pdf/10.1103/PhysRevAccelBeams.22.123501

- We can use the LOF family, each with strength $k_3 L = 6 m^{-3}$, there should be 24 of them.
- The total aperture is 40 mm (plus minus 20 mm).


## First look

From semi-analytical approach I get the following phase space portrait for max octu and max sextu at dQ_y=-1e-3 from resonance:


![[Pasted image 20221031164510.png]]

A first simulation with octu off vs. octu on seems promising (y, py):

![[Pasted image 20221031164539.png]]

![[Pasted image 20221031164555.png]]

WTF, I get a six petal structure instead of 3:

![[Pasted image 20221031165321.png]]
The horizontal phase space gets 3:

![[Pasted image 20221031170518.png]]

All sextupoles are at bety minima:

![[Pasted image 20221101094135.png]]

But is it not possible to still drive the resonance if x is far enough?!

Amplitude detuning seems to be way too strong and the tune quickly moves away from the 3rd integer resonance:

![[Pasted image 20221101105315.png]]

In the horizontal plane it works quite well...

![[Pasted image 20221101111627.png]]

Close to the half-integer, by not doing shit I get the two lobes:

![[Pasted image 20221101115300.png]]

With negative octupole str we can get them closer to the core:

![[Pasted image 20221101115605.png]]

![[Pasted image 20221101120255.png]]