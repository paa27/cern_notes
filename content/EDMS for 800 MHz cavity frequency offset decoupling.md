links: [[Empty bucket channelling]], [[Channelling with sloex in the SPS]]

Contacts: Gregoire Hanmann, Giulia Papotti

![[stein_ebc_sps.png]]

![[ebc_sps_test.png]]![[ebc_sps_op.png]]

# Comments/Qs by Greg

1.  During Flat top, you need the 800MHz running at fixed frequency, or at fixed dfrev? What is the tolerance on dfrev?  
    The 200MHz RF frequency at flat-top may change depending on the beam momentum (I reckon it should be small). So there is a difference between setting the 800MHz from our white-rabbit time reference (GPS synchronized), which is very accurate:  frev resolution ~1uHz  
    But if you need an accurate dFrev, this is more tricky because it would have to be calculated from the actual frev.

Ok, ideally we would do constant dfrev, which as you correctly say is not the same as constant freq (I was a bit sloppy with this, so I'll fix it). However, the difference in frev due to the momentum ramp is ~0.6 mHz and therefore smaller than the required dfrev precision. For this reason I think we can get away with constant freq, if it makes things easier.

2.  If you need to define the 800MHz at fixed frequency (not dfrev), how would you define it? we have three possibilities: frev, 4620*frev, or directly with the FTW [1, 2]

What does FTW stand for? I think in frev, and if possible as an offset from the first frev value at FT (?). The latter part would make the manipulation a bit more robust to trims in momentum.

4.  You request to change the 800MHz to channelling frequency at FT+1ms. The Beam-Control stops the RF gymnastics and loops at FT+2.45ms. Can you specify FT+3ms instead?

Yes, this is probably a better specification, since we don't need the 800 MHz until after the RF gymnastics.

5.  The 800MHz minimum voltage for one cavity is 200kV, not 100kV

Ok, I will change this. Most operational tests were done with 150 kV (using the 2 cavities), but 200kV should produce similar improvements. 

7.  What is the tolerance on the timing (jitter) for triggering the transition of the 800MHz channeling frequency?  
    I see two implementations: 1) software, easier but not precise. It can be implemented in the timescale you mention. In addition, FESA is not real-time guaranteed. 2) firmware trigger, precise but this require firmware work from BE-CEM, mods on the RFNCO IP (firmware) and all of this will take time and need to be validated carefully beforehand. Not sure if it is feasible for technical stop. It is always quite risky to do major changes during the run, to be considered with OP. there is a single TSD in 2023…

Jitter O(1 ms) should be ok. A priori, the technique is robust to time jitter, since no beam needs to be captured.

6.  In addition of changing the 800MHz to the channelling frequency, we need to make sure the 200MHz phase is no more taken into account by the 800MHz (800MHz is tracking the 200MHz by demodulating the 200MHz voltage sum of 3 cavities). In principle, the 200MHz phase should automatically be zero if below a threshold, which should be the case in counterphasing on FT, but I would need to measure it to be sure. But do we care? This also requires another modification in the 800MHz cavityloops (FESA or/and firmware). What tolerance do we have on the time difference when we would change dFrev and force the 200MHz phase to zero?

As long as the 800 MHz voltage can be kept off, we can 

8.  Your voltage precision specification (dfbucket) is 1mHz, so I assume a cavity voltage precision of 16kV, correct?

Since the voltage is inside the square root I guess to stay consistent df/f = 1/2 dV/V, giving dV ~ 2 * 100 kV * 1/6 = 33 kV, I think...