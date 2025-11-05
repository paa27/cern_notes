Atags: #theory
Links: [[Transverse beam dynamics]]

# Types of variables

## Normalize:

Normalized phase space basically means a transformation for which we get $\beta_x=\gamma_x=1$ and $\alpha_x=0$ for the entire ring.

$$
A_i^{-1} = \begin{bmatrix}
\frac{1}{\sqrt{\beta_i}} & 0 \\
 & \\
\frac{\alpha_i}{\sqrt{\beta_i}} & \sqrt{\beta_i}
\end{bmatrix}
$$

## Denormalize:

$$
A_i = \begin{bmatrix}
\sqrt{\beta_i} & 0 \\
 & \\
-\frac{\alpha_i}{\sqrt{\beta_i}} & \frac{1}{\sqrt{\beta_i}}
\end{bmatrix}
$$

## Action-angle variables:

Normalized: 

$$J_x = X^2/2 + X'^2/2 = \frac{\epsilon_x}{2}, \ \
\phi = \tan\frac{X'}{X}$$

Physical:

$$x = \sqrt{2 J \beta} \cos\phi$$
$$ p_x = \sqrt{\frac{2J}{\beta}}(\sin\phi + \alpha\cos\phi)$$
$$J = \frac{1}{2}\epsilon (\gamma x^2 + \beta p_x^2 = 2\alpha x p_x)$$

# Moments

$$\epsilon = <J>$$
$$<x^2> = \beta \epsilon$$
$$<p_x^2> = \gamma \epsilon$$
$$\epsilon = \sqrt{<x^2><p_x^2> - <x p_x>^2}$$

# Transfer matrix

Linear transfer matrix between two locations #theory #simulation 

$$
M_{0,1} = \begin{bmatrix}
\sqrt{\beta_1/\beta_0}( \cos{\mu} + \alpha_0\sin{\mu}) &
\sqrt{\beta_1\beta_0}\sin{\mu}\\
 & \\
\frac{(\alpha_0-\alpha_1)\cos{\mu}
-(1+\alpha_0\alpha_1)\sin{\mu}}{\sqrt{\beta_1\beta_0}}&
\sqrt{\beta_0/\beta_1}( \cos{\mu} - \alpha_0\sin{\mu})
\end{bmatrix}
$$

# Third integer resonance

Links: [[Sloex]], [[Steinbach]]
Reference: Benedikt, M. Optical Design of a Synchrotron with Optimisation of the Slow Extraction for Hadron Therapy. Chapter 2. https://cds.cern.ch/record/450847 #book #theory 

The Kobayashi Hamiltonian takes the form at the resonant sextupole (a rotation by $\mu$ gets us anywhere else in the ring):

$$ H = \frac{\epsilon}{2} (X^2 + X'^2) + \frac{S}{4} (2XX'^2 - X^3) $$,

where $\epsilon$ is the modified [[tune]] distance $6\pi\Delta Q$ and S is the normalised [[Sextupole]] strength.

At the separatrix, the value of the Hamiltonian is

$$ H = (\frac{2\epsilon}{3})^3 \frac{1}{S^2}$$  

## Spiral step

From the 3 turn Kobayashi Hamiltonian we obtain that

$$\Delta X_3 = \epsilon X'_0 = \frac{3}{2}SX_0 X'_0$$
$$\Delta X'_3 = -\epsilon X_0 + \frac{3}{4} S (X^2_0 - X_0^{'2})$$

We can easily evaluate this expression for a particle exactly on tune ($\epsilon=0$) to get:

$$\Delta A_3 = \frac{3}{4}S A_0^2$$

We can obtain the maximum jump at the last turn using the normalized position of the septum:

$$\Delta A = \frac{3}{4} |S|\frac{X^2_{ES}}{\cos^2\theta}$$.

One can further calculate the spiral step and spiral pitch, which are given by

$$\Delta R = \Delta A \cos\theta, \ \Delta R' = \Delta A \sin\theta$$


# #image 

![[Pasted image 20210919112539.png|500]] #simulation 
![[Pasted image 20210919112730.png]] #simulation 

[[quadrupole]] sweep [[Sloex]]:

![](https://lh5.googleusercontent.com/mu-4_3Qdg_XvDf1zijYicvM8jwU-EwJRkniwMby75jx4rJAYY9j06Zo7lmGPYSQEpbDgsE1GNd0MZdsA6ihv7Z4O_JXoDUvlUBt82RBxEyOjKJeIbl8zMFOd8kNbJXQ3vkIXxGbWV_I=s0)

![](https://lh5.googleusercontent.com/4salGYNdUNg8r9jHOPz5d75MVvMjgil6D3AHaIWaPcqDA7boCijcXgkrwIdi0Pwxdk6NL7tsPamn7pBLL0U4nfytD2PdFr-PTMIYrYgsoMheEPEgqcikpXOr_G_m17KOcOC96df7IyI=s0)

[[Betatron core]], [[COSE]] [[Sloex]]:

![](https://lh6.googleusercontent.com/ldoTdWbuyjx-ZWjotDD_U2h1_RxekC6FXThE3nTmREvT4ZXnUUXqwzG1uuwLvhqfd9DiitUsy4OVRIHO4WgsZUuXYKYVr70W8vG5cPkreqChqNH2ZyA4ndXsAEgCk1Es_bPM2grL0f4=s0)

![](https://lh6.googleusercontent.com/WyEgy_lCjWwM9TcXos0NHYEN2swuUpYTN4w43-fCI61Huwq5zDcdGPw3nIFd6P6fUkN9-UMRKh-NaDgVy5L-JtVZ7aHpBmMTHQmbvVJ-Jf35Vrv6YYklZ1x8UzTSNmtV4bmp86L0_2I=s0)

[[Octupole]] + [[Sextupole]] island formation:

![[upload_64191a03ddd225b03e4ecb6b0fda7b91.gif]]
![[upload_1cc19eb85b8bb990a3859103746fab91.gif]]



 
