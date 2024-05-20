# List of requested functionality

Priority options: low, medium, high, urgent

## New functionality

### Multi-iteration PSF fitting

__Requested by__ : Eran
__Priority__ : High
__Assigned__ : Sasha, Eran

A high-level function for multi-iteration PSF fitting.
Add extended PSFs and delta function.

(1) Extract PSF; (2) search and fit SN>30; (3) subtract; (4) search and fit the rest.

Functions:
(1) injectStamps
(2) add bit mask for "in halo of bright star"
(3) start-to-end function




## Speed up

### tools.math.ode.rkn1210 / for matrices

__Requested by__ : Eran
__Priority__ : Low
__Assigned__ : 

tools.math.ode.rkn1210 works on vectors. Required a matrix version (e.g., like ode45).

### exp of cube

__Requested by__ : Eran
__Priority__ : Medium
__Assigned__ : Dharv

functions:
Result = tools.array.mex.expCubeNorm_single(Cube, Mult, Norm)
Result = tools.array.mex.expCubeNorm_double(Cube, Mult, Norm)
Result = tools.array.mex.expCubeNorm(Cube, Mult, Norm)

to calculate exp(Cube*Mult).*Norm

### Sphere dist 

for small angles
Strategy
Compare: delta dec
Use: sincos
Or use taylor approx.

### Aper phot

### Chi2 on cubes with flags

### Interp2 mex add nearest

### Lanczos 2d interp

### Cutouts improvement

### Fft shift improvement
In all but last iterations can we use a smaller psf with fit radius?

### Corr2  on a cube of filters
