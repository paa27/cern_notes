# Concept

FLASH irradiations use dose-rates orders of magnitude higher than commonly used in  
patient treatments. Such irradiations have shown interesting normal tissue sparing in cell and animal  experiments, and, as such, their potential application to clinical practice is being investigated. Clinical  accelerators used in proton therapy facilities can potentially provide FLASH beams; therefore, the  topic is of high interest in this field.

Conventional dose rate: 0.1-0.2 Gy/s vs. minimum 40 Gy/s

# Links

Challenges: 
[[Medical]]: https://aapm.onlinelibrary.wiley.com/doi/full/10.1002/mp.15135

Conference: [[FRPT 2021]]

# Possible chemical explanation of FLASH

#idea 

We can think of both normal tissue and cancel cells of having a different impulse response to the beam, where the output is generating organic radicals. The tumor has a longer decay constant. These output radicals interact with oxygen with a particular timescale (some sort of low pass filter) and lead to oxidation and tumor death. If one makes the input signal short enough (shorter than the interaction timescale), then both processes are limited by their impulse responses. If tumors have a longer impulse response than this timescale but normal tissue doesn't we would get the FLASH effect!

![[IMG_20211202_171913600.jpg]]


# Notes

- Assuming that 40 Gy/s dose rates can be delivered for 100 ms, this equates to a total dose of 4 Gy or 3.8 × 10 11 protons for the standard 1 litre clinical volume... or an average current of 40 nA for the smaller 125 ml subvolume (Jolly 2020)
- The dose monitor must be able to accurately measure peak dose rates thousands of times higher than existing clinical systems and react with equal speed in order to shut off the beam once the correct dose has been delivered. (Jolly 2020)
- The available time budget can be subdivided into 2 parts:
    1. Delivery of a single energy layer;
    2. Adjustment of energy between layers.
- With a gap between spots of 2 mm, this means a scanning speed of 2 mm/600 ns, or 3 m/ms at isocentre for a 1 litre volume or 75 cm/ms for a 125 ml volume. By comparison, the fastest scanning speed possible on PSI gantry 2 is 2 cm/ms [39]. As such, to meet the provisional FLASH specifications requires an increase in scanning speed by 2 orders of magnitude. (Jolly 2020)
- For the1 litre volume, if each layer has to be delivered in 3 ms, that places alimit of 1.2 µ s for each spot to be delivered and the nozzle magnets toadjust and steer the beam on to the next spot. For the 125 ml volumethis time extends to 5 µ s. Assuming a similar time budget for the energylayer adjustment, with a 50/50 split between steering and beam delivery, this requires both the horizontal and vertical scanning magnet toadjust and settle in 600 ns, or 2.5 µ s for the 125 ml volume. Thisassumes that the scanning system utilises a step-and-shoot approachwherein the beam is switched off entirely between spots (Jolly 2020)
- This means that the dose monitors as well as the associated data-acquisition systems have to beable to monitor considerably faster than the time for delivering the beam to a single spot, so faster than 100 ns. (Jolly 2020)
- hybrid systems
    1. Use a broad beam of a single energy that covers the entire treatment volume. The energy of the broad beam is then varied to cover multiple depths.
    2. Use a spot-scanned beam, but employ a range modulator to introduce the required energy spread into the beam, essentially delivering a Spread Out Bragg Peak (SOBP) spot by spot. (Jolly 2020)
- Spot scanning: This method has the advantage that the energy adjustment from the accelerator — and therefore any corresponding magnetic adjustment — is completely removed. As such, so long as the time structure of the beam is suitable, any of the available accelerator technologies can deliver the beam. (Jolly 2020)
- Assuming an energy step of 1.5 MeV (see Section 2) this implies an energy change 0.5 MeV/ms. (Jolly 2020)
- To provide the temporal beam characteristics needed for FLASH spot scanning (see Section 4.1), the extraction time for a single energy layer will need to be reduced from several seconds to <3 ms, a reduction by 3 orders of magnitude. This clearly requires a novel approach not yet described (Jolly 2020).

# Slides

![[2019June05_SlowExtractionWG(1).pdf]]

![[SJ_OMA_PBTFLASH_04-09-19.pdf]]

![[JAIFest22_FLASH_Dosimetry.pdf]]