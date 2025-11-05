This file shows the coordinate transformations needed to move between the MADX survey command and the survey GEODE database:
Transformation coordinate system MADX survey

|CCS|MADX survey|Beatch|
|---|---|---|
|-X|X|-X|
|Z|Y|Z|
|Y|Z|Y|
|-bearing|Theta|Horizontal angle -Pi/2|
|Slope|Phi|Vertical angle|
|-tiltZ|GlobalTilt (at "sortie" point)|

To start a mad-x survey in reverse beam direction the following

transformation must be applied:

`Theta \-> Theta + PI Phi \-> Phi \* (-1) Psi \-> Psi \* (-1)`

Unit (bearing):

1 grad = 400/360 deg = 400/2pi rad

From C. Hessler, email Thu 16/08/2018 14:19

and also on the same page i wrote Positive angle bends to the right and negative X values +angle -> -X

-Px -> -X