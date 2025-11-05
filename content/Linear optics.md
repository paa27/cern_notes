tags: #theory #simulation 
Links: [[Tracking]]

Title: Linear optics computation
link: https://arxiv.org/pdf/2006.14340.pdf

# Courant-Snyder ellipse

Ellipse equation:

$$\gamma x^2 + 2\alpha x p + \beta p^2 = \epsilon$$


![[Pasted image 20231002105119.png]]

## Bilinear product

Generalization of the dot product, it's the product between two vectors with a matrix F sandwiched in-between:

$$\underline{v}^T F \underline{u}$$.

In fact the dot product is the case where F is the identity or projection matrix.

Some matrices transform vectors in a way where the bilinear product is conserved. For this we have

$$ (M\underline{v}^T) F (M\underline{u}) $$

and for conservation we must have

$$F = M^T F M$$.

In the case of symplectic matrices we require the bilinear product to be conserved with the matrix 

$$\Omega = \begin{bmatrix} 0 & I \\ & \\ -I & 0 \end{bmatrix}$$,

which implies conservation of oriented area enclosed by the two vectors.

## Matrix factorization

The linear transport in an accelerator can be expressed as a matrix known as the one turn map

$$x(s+C) = M_C x(s)$$

For several turns, one can simply do

$$x(s+nC) = M_C^n x(s)$$.

The matrix can be decomposed in various way to extract important information.

### Diagonalization (i.e. eigenvalue decomposition):

$$M_C = P D P^{-1}$$,

where D is diagonal and it's made of complex conjugate pairs of modulus 1, due to the properties of the symplectic matrix. So we get $\lambda_{\pm} = \exp(\pm i\Delta\mu)$. 

Note that for several turns we have a very simple expression:

$$M_C^n = P D P^{-1} P ... P D P^{-1} = P D^n P^{-1}$$,

with the additional nice feature that $D(i\Delta\mu)^n = D(in\Delta\mu)$. So it's simply scalar multiplication!

P is not unique but we constrain to $det(P)=-i$

### R-factorization

Find L such that 

$$M_C = L R L^{-1}$$,

where R is a clockwise pure rotation.

$$R = \begin{bmatrix} \cos\Delta\mu & \sin\Delta\mu\\ & \\ -\sin\Delta\mu & \cos\Delta\mu \end{bmatrix}$$

Note that $R = S D S^{-1}$ and so one can move from the D representation to the R representation via the S matrix which contains the eigenvectors of the rotation matrix.

In this case again $R(\Delta\mu )^n = R(n\Delta\mu)$.

### Twiss factorization

Starting from the R-factorization we can separate the part that depends on location and the one that doesn't by noticing that

$$LRL^{-1} = L(I\cos\Delta\mu + \Omega\sin\Delta\mu)L^{-1} = \cos\Delta\mu + L\Omega L^{-1} \sin\Delta\mu$$.

We see that it is the matrix $J = L \Omega L^{-1}$ is location dependent at it can actually be parametrized (somewhat arbitrarily) by the optics functions:

$$J = \begin{bmatrix} \alpha & \beta & \\ \gamma & -\alpha \end{bmatrix}$$.

A trick can be used to find the optical parameters (they are encoded in the L matrix) which is shown in this code snippet:

~~~python

# INPUT to python3  
import numpy as np  
la=np.linalg  
# Drift  
def DRIFT(L=1):  
	’’’  
	This a matrix for a L-long drift.  
	’’’  
	return np.array ([[1, L],[0, 1]])  
# Quadrupole  
def QUAD(f=1):  
	’’’  
	This a matrix for a this quadrupole of focal lenght f.  
	’’’  
	return np.array ([[1, 0],[-1/f ,1]]) 
	
 # One turn maps of 100 m long FODO cell with 50 m focal length.  
 def M_OTM(f=50):  
 	M_OTM=DRIFT (50) @QUAD(-f)@DRIFT (50) @QUAD(f)  
 	return M_OTM  
  
 eigenvalues ,P= la.eig(M_OTM ()) # P is >>before the normalization <<  
 P=P/((la.det(P)*1j)**(1/ len(P))) # P is >>after the normalization <<  
 D=np.diag(eigenvalues)  
 # Compute beta and alpha  
 beta=np.real(P[0 ,0]**2*2)  
 alpha=-np.real(P[1 ,0]*np.sqrt (2* beta))  
 print(’The cell phase advance is ’ + str(np.rad2deg(np.angle(D)[0][0])) + ’ deg.’)  
 print(’The periodic beta at the start of the cell is ’+ str(beta)+ ’ m.’)  
 print(’The periodic alpha at the start of the cell is ’+ str(alpha)+’.’)

~~~

# Propagation of optics

Let M be the matrix from location 0 to location 1. Then, we have

$$x(s_1 + C) = M M_C(s_0) x(s_0) = M_C(s_1) M x(s_0)$$,

and so we get the equivalence

$$M_C(s_1) = M M_C(s_0) M^{-1}$$

and by using the Twiss factorization we arrive at the transport of the optical parameters:

$$J(s_1) = M J(s_0) M^{-1}$$

We can define an infinitesimal drift + quadrupole matrix given by

$$\Delta M = \begin{bmatrix} 1 & \Delta s \\ - K\Delta s & 1 \end{bmatrix}$$,

which is sympletic for $\Delta s \rightarrow 0$. 

From this, the differential equation for the machine optics can be found via

$$\frac{dJ}{ds} = \lim_{\Delta s \rightarrow 0} \frac{\Delta M J \Delta M^{-1} - J}{\Delta s}$$.

Hill's equation can also be recovered by looking at the equation $x(s+\Delta s)=\Delta M x(s)$. 