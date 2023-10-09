# Tasks and pipeline tasks

List of tasks related to AstroPack

## Pipeline

In the following, we list the major components of the LAST/ULTRASAT pipeline and the tasks needed for completion if each component

### Image Masking 

_Priority_ : Low/On-demand
_Lead_ : ?
_QA_ : 
_Status_ : Many implemented (see BitDictionary, MaskImages, imProc.mask)

Need to add some additional functionality (e.g., the low/high gain bit, ghosts, spikes)

imUtil.image.lowHighGainUnify
imUtil.imProc.lowHighGainUnify
imUtil.filter.findDiffractionSpikes
imUtil.mask.maskDiffractionSpikes

### Master corrections (bias, flat, gain, etc.)

_Priority_ : Low
_Lead_ : ?
_QA_ : 
_Status_ : Mostly done (in CalibImages, imProc.dark, imProc.flat

* Test the options to identify problematic bias/dark images.
* build a dark/bias management system - e.g., how to select the right dark/flat image based on Mode/ExpTime/etc.
* Calib images DB
* Extrapolating Dark images to different exp times.

* Test the options to identify problematic  of removal of stars from flat images
* A function for star (low frequency) flat field.

* Toosls to measure gain (in imProc.instChar) - map of per pixel values (at least, for USat)
* Non-linearity - implemented in CalibImages class, but not activated.

* Fringing correction

### Background and variance estimation

_Priority_ : High
_Lead_ : ?
_QA_ :+1: 
_Status_ : Current algorithms are ok, but biased in dense fields. This causes degradation in the limiting magnitude.

* improve the existing algorithms, think of new approaches?
* back/var for subtraction and detection should be different.
* Better treatment of high-frequency variations
* Faster algorithms
* Multiple background estimation while doing multi-iteration PSF fitting

### PSF class

_Priority_ : High
_Lead_ : Sasha
_QA_ : 
_Status_ : Current version in AstroPSF, a new version is being developed in AstroPSF1 (will be renamed)

* Need a consistent treatment of PSF management.
* AstroPSF should treat cubes of multiple parameters (e.g., wavelength, pixel phase, etc.)
* Add functionality.

### PSF estimation

_Priority_ : High
_Lead_ : Eran
_QA_ : ?
_Status_ : Currently using old version in imProc.psf.constructPSF, new version is in imProc.psf.populatePSF

* Test
* Implement in existing code.

###





