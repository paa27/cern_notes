links: [[BDF]], [[SHiP bunched beams]], [[Duty factor]]
tags: #theory #measurement 

# Spill quality

The fundamental quantity relevant for fixed target experiments is $\lambda_{dt} = dI/dt|_{dt}$, the rate of events $\lambda$ for a given timescale $dt$. This value across different timescales will lead to a plot that looks a bit like this:

![[Pasted image 20221018152012.png]]


Impact of spill ripple at different timescales (from Richard Jacobsson)

![[Pasted image 20221205143444.png]]


Within a perfectly rectangular spill, the rate increases linearly as the timescale (resolution) is increased, while the variance also increases linearly. In fact, if we take a Poisson distribution as our limiting case (which is quite close to the truth), we would get the expressions:

$$\lambda(dt) = \lambda_0 dt, \ \ Var(\lambda(dt))=\lambda_0 dt$$. Any real spill will do worse than this curve and envelope. A nice way of plotting this for an individual spill would be by binning the data at different timescales and plotting it in histograms around the idea case.

In this sense, the interest of experiments is on something quite close to the [[Duty factor]], especially when framed in the moments formalism.


# Challenges for detectors

Different time-scales will have different impacts on the experimental setup. The ideal we strive for is a constant rate of data flow in the experimental processing chain, which is handled via a FIFO buffer (first in, first out). A FIFO has a time dimension (length of the list) and a space dimension (size of the individual elements in the list). The FIFO's job is to regulate the rate of data to the processing chain so that this is kept constant and within the limits of the processing speed (typically scale of us-ms). This process is called de-randomisation.

Grosso modo, we can categorise two domains:

## Load in time, i.e. across events.

- Across the longitudinal or time dimension of the detection process.
- Overload in time leads to dead time, i.e. events need to be thrown away because buffer is full in the time dimension.
- The problems here are in the timescale of processing electronics, typically at the software level in the read-out system.
- The design of the pile-up is created based on the expected mean, upper and lower limits of the delivered rate and the performance is typically limited by money, i.e. how big of a FIFO do I need?
- The timescales end up being ms-us. Here power converter ripple is extremely relevant.

## Load in space, i.e. within events.

- Across the horizontal or space dimension of the detection process. Here we will have limits from detection surface, available current to restore ideal detection conditions, space charge effects. 
- Overload leads to truncation, i.e. tracks and signatures within the same event need to be thrown away because they don't fit within a single FIFO slice. 
- The design of a detection system is chosen based on the technological limitations of the time and space resolutions of the hardware, so as too keep the uncertainties of the experiment within desired limits. 
- Running over the occupancy and pile-up limit can lead to confusing background (e.g. beam halo) with signal, or discarding signal thinking it is background. 
- The timescales of this phenomenon fall on the 10-100 ps level, where current detection technology can tag and reconstruct different tracks.