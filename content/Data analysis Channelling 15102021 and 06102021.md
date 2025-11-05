https://www.sciencedirect.com/science/article/pii/S1018364720301804Links: [[Channelling with Sloex in the PS]], [[Channelling with Sloex in the PS]], [[Empty bucket channelling]], [[Tomoscope]]

# Notes

It would be interesting to study if empty bucket channelling can also help reduce losses. A correlation analysis shows a strong correlation for the 2 mm radial setup, but not for the 0 mm radial setup.

Zero mm: ![[Pasted image 20211019133025.png]]

Two mm: ![[Pasted image 20211019133056.png]]

- For both cases the correlation between the duty factor from the blm and scintillator is weak at best, and negative at worst! This shows that something fishy is going on with the scintillator.

# Links

- SWAN notebook: https://swan001.cern.ch/user/paarruti/notebooks/PS/rf/channelling_with_sloex_in_the_PS.ipynb

# #images

## Losses

![[Pasted image 20211019131808.png]]

## Spill

BLM008:

![[Pasted image 20211019131826.png]]

SPILL:

![[Pasted image 20211019131909.png]]

## Clean example with tomo

![[Pasted image 20211019133836.png]]

Tomo of 'ON with tomo':

![[Pasted image 20211019133923.png]]

Tomo of 'OFF':

![[Pasted image 20211019133942.png]]

## Spill with pile-up

![[scint.png]]

## Plots:

Higher resolution versions in IPAC 2022.

### Spill:

![[Pasted image 20211019114711.png]]

Shots info:

~~~
Timestamp: 171745, tl_losses: 28833.82784000001, ring_losses: 4.974529447437596, Duty factors: 0.40387867318042703, 0.41540772855417185Voltage [kV, 1 cavity]: 0.017367138714991855, frev [Hz]: 476.7896238723793, ring intensity: 18.770675659179688, radial_f: 476.7414927482605
Timestamp: 170728, tl_losses: 23709.8425400001, ring_losses: 4.650544277331132, Duty factors: 0.6220455266328169, 0.5239855627024635Voltage [kV, 1 cavity]: 3.2016156917647383, frev [Hz]: 476.80861669076717, ring intensity: 18.694618225097656, radial_f: 476.740300655365
~~~

### Tomos:

#measurement 

Info: B0 = 11395 Gauss, Bdot=0.1 Gauss/ms. 

![[Pasted image 20211019115121.png]]

![[Pasted image 20211019115128.png]]


Duty factors:

![[Pasted image 20220207165312.png]]

Speed-ups from simulation for three different Gammas:

![[Pasted image 20220523142206.png]]

Duty factor from measurements:

![[Pasted image 20220524111702.png]]

![[ebc_concept.png]]

![[Pasted image 20220525135122.png]]

![[Pasted image 20220525175444.png]]