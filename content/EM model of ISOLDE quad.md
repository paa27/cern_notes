links: [[ISOLDE]]
tags: #study

I try to design a electrostatic quadrupole in CST

Basic dimensions (See Elements for details).



$$V \rightarrow \frac{dE_x}{dx}\bigg|_s, \frac{dE_y}{dy}\bigg|_s$$


### 1st draft: electrodes + grounding disk

My first e-quad!

![[image_20240311-4.png]]


I need to rotate it by 45 deg! The electrostatic force does not depend on the velocity of the particle!!!!!

![[image_20240311-5.png]]

Check if the electric field increases linearly:

![[image_20240311-6.png]]

Plot longitudinal field leakage:

![[image_20240311-7.png]]


### 2nd draft: electrodes + grounding disk + grounding tank

![[image_20240312-2.png]]

![[image_20240312-3.png]]

Field results are practically the same:

![[image_20240312-4.png]]

![[image_20240312-5.png]]

Indeed changing the disk radius can strongly alter the decay of the field:

![[image_20240312-6.png]]

### Python interface

location: le-isolde/studies/equad/equad_cst.ipynb

- [x] Load file
- [x] Change model parameters
- [x] Run e&M solver
- [x] Retrieve 1D results

Example: scan of disk aperture radius

![[image_20240315-1.png]]

### 3rd draft, build a better geometry

- Add the option to give the electrodes an arc angle different from 90 deg.
- Build in directly the correct orientation of the plates.
- Build doublet.
- Build triplet.

Singlet is looking ok:

![[image_20240318.png]]

Build two 1D routines:
- Ex along x axis at the center of the magnet (z=0, y=0)
- Ex along z axis with 1 mm offset on x

![[image_20240318-1.png]]

![[image_20240318-2.png]]

Create python routine to fit hard edge model:

![[image_20240318-4.png]]
Scan the disk radius:

![[image_20240318-5.png]]

For a singlet magnet, it seems like the ISOLDE disk aperture is designed to perfectly correspond to the analytical strength for cylindrical electrodes

![[image_20240318-3.png]]

Matt suggested that I close the gap between the disk and the tank to confine the energy inside the quad, so that it doesn't leak between the disk and the tank. Now it looks quite good:

Before:

![[image_20240318-7.png]]

After:


![[image_20240318-6.png]]

Geom:

![[image_20240319.png]]
### Working routine to get effective length

Indeed this fixes the field leakage at flattop:

![[image_20240318-8.png]]

It still converges to values below 1... ![[image_20240318-9.png]]

Is this expected? Checks to do:
- [ ] Play with the offset of the measurement
- [x] "Fill up" the electrodes instead of having them as thin sheets.

It looks like filling up the electrodes gives better agreement with the max field calculated analytically. This setup is probably also more realistic:

![[image_20240319-1.png]]
### Effect of disk radius

We get the following output from the scan:

![[image_20240319-2.png]]

Then, the effective length agrees with the physical electrode length when the disk aperture is the same as the electrode aperture. Otherwise, smaller values are predicted:

![[image_20240319-3.png]]

Is this because the quad is not long compared to the aperture? (We have 300 length / 140 diameter).

### Effect of electrode length

Let's do a scan in electrode length (I restrict the disk radius to a small value: 40 mm):

![[image_20240319-4.png]]

![[image_20240319-5.png]]

Indeed, if the quad is short, we will not get the full kick...

I repeat the scan with the nominal disk aperture of ~70 mm in radius:

![[image_20240319-6.png]]

Indeed, we do not get the full effective length of the quad:
![[image_20240319-7.png]]

With the 'thick' electrodes, the analytical and the cst max gradients agree almost perfectly:

![[image_20240319-8.png]]
For the nominal ISOLDE configuration, we get a reduction of ~3 percent on the kick, compared to the analytical:

![[image_20240319-9.png]]

I will now run a scan on the offset of the measurement, to make sure it doesn't influence the calculation

### Effect of measurement offset

![[image_20240319-10.png]]

Everything is quite stable for small offsets (~20 percent of the radius/ disk aperture):

![[image_20240319-11.png]]
