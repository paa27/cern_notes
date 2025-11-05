tags: #theory 
Links: [[Tracking]], 

link: https://inis.iaea.org/collection/NCLCollectionStore/_Public/24/026/24026906.pdf?r=1&r=1

3 basic components for beam dynamics:

1. Tracking code: maps initial particle coordinates to final particle coordinates. This can be a matrix code, a Taylor series code, a numerical integrator... 
2. Truncated power series code: it allows to track the coefficients of a Taylor series from tracking operations on floats. This is achieved by overloading the typical operators needed in tracking (+, -, x, ...) with a new meaning for Taylor series. The rules for these operators are not so obvious but make the computation of derivatives $(\partial x_i \partial x_j)$ an algebraic problem.
3. Analysis code: it allows to gain insight from the obtained Taylor series. It typically decomposes the map into a normal form, from which tunes and chromaticities can be extracted easily.

- 'This is of course a trivial definition. But it is written here to remind the reader that expressions such  $\partial_k g$ do not have any meaning. If you are serious about using Lie methods and understanding  maps such as $T_f$, keep the notation clear in complex calculations. Otherwise, go straight to the bar,  because, even sober, you will obtain psychedelic results.' #funny 

# Properties

We can distinguish local and global properties...