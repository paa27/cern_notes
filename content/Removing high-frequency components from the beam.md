links: [[Sloex]], [[RF]]
tags: #idea 

# Concept

As fixed target experiments become sensitive to high-frequency components (200MHz, 800MHz) in the extracted spill, one needs different ways of dealing with it.

After bunch rotation, the beam will have some strong structure at the frequency of the cavity used for the manipulation. This structure will slowly disappear as the beam debunches. In particular for a momentum-based extraction, the structure must disappear not only at the scale of the whole beam, but at the finer scale of the momentum stopband (for an amplitude extraction the total momentum and the momentum stopband are identical). This means that the waiting time (in number of turns) is around:

$$n = \frac{1}{\eta h \delta_{stopband}}$$
For the SPS this comes to be around 2500 turns, which is 50 ms.

A few options to deal with this exist. If one wants to get rid of the structure at 200MHz, one may use the 800MHz system to introduce noise, which will smear the 200MHz structure (at the cost of adding 800MHz structure). One may also do the poor man's noise, i.e. a sweeping bucket through the beam stack as in phase displacement acceleration. The beneficial effect of the noise was tested in the SPS [here](https://www.researchgate.net/publication/44217685_Slow_extraction_at_400_GeVc_with_stochastic_RF_noise) and the beneficial effect of the sweeping bucket (or in their case EBC with the sweeping magnets) was tested in BNL [here](10.1109/PAC.2003.1288589).

Another idea would be to play with several harmonics during the bunch rotation. If one manages to fold the tails of the momentum distribution so that they connect to the next bucket, the gap would be reduced and thus the lower harmonic's contribution would decrease. As one moves into the core, the beam has enough time to debunch.