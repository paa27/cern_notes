\betlinks: [[Sloex]], [[Duty factor]], [[Transverse beam dynamics]], 

The theory of resonant extraction tells us that the area of the stable triangle is given by:

$A \sim \frac{\delta Q^2}{S^2}$.

We may say that the effect of a perturbation on slow extraction can be quantified by its impact on this area, at least for small perturbations. Therefore we expand in logarithmic errors:

$$\frac{dA}{A} = 2\frac{d\delta Q}{\delta Q} - 2\frac{dS}{S}$$. We may think of dx as the amplitude of a small oscillatory term on the variable x.


Already from this expression it is clear that the oscillations in tune are the biggest contributor (as expected), since $\delta Q << S$ for a typical extraction. We can now expand the tune distance to find more explicit dependencies with certain magnetic strengths:

$$\delta Q = Q_x - \frac{80}{3} + Q' \frac{\Delta p}{p}$$, which yields the linear error:

$$d\delta Q = dQ_0 + dQ'\frac{\Delta p}{p} + Q' d\frac{\Delta p}{p}$$. The last term may be further expanded:

$$Q' d(\frac{p}{p_0} - 1)= - Q'\frac{p}{p_0^2}dp_0 \approx - \frac{Q'}{p_0}dp_0$$. So finally:

$$d\delta Q = dQ_0 + \frac{\Delta p}{p} dQ' - \frac{Q'}{p_0} dp_0$$. Quadrupole ripple will also affect the chromaticy, which will affect the extraction since: $Q_x = Q_{0, x} + Q' \frac{\Delta p}{p}$

However, Here one gets 

$dQ_x = dQ_0 + \frac{\Delta p}{p} dQ'$, where a typical particle close to the unstable boundary has $\frac{\Delta p}{p} \in [O(10^{-4}), O(10^{-3})]$.

If one has magnetic dipole ripple $\frac{d B_0}{B_0}$ and magnetic quadrupole ripple $\frac{d B_1}{B_1}$, then one can relate it to the parameters above:

$$Q \propto K_1 \rightarrow \frac{dQ}{Q}=\frac{dK_1}{K_1}=\frac{dB_1}{B_1}$$
and
$$B_0\rho = \frac{p}{q} \rightarrow \frac{dB_0}{B_0}=\frac{dp}{p}$$

Assuming that the chromaticity perturbation is small, the two main terms end up being:

$$d\delta Q = Q \frac{dB_1}{B_1} - Q' \frac{dB_0}{B_0}$$. Typically, because the bending field is much higher in absolute values compared to the focusing field, the same absolute ripple has a much smaller effect on the extraction. This formula also suggests that reducing the chroma reduces the relative impact of dipole ripple. However, low chroma will also reduce the mean speed through the resonance, which will be bad for quadrupole ripple.


