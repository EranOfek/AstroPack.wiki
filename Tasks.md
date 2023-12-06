# AstroPack pipeline-related tasks 

List of tasks related to AstroPack and the LAST/ULTRASAT pipeline.
An old version of this document is available <a href="https://docs.google.com/document/d/1y-5KaoadvIEu6ISCLtw2t--r9pWfZhyuDkezuozrHL0/edit?usp=sharing">here</a>.

## Pipeline

In the following, we list the major components of the LAST/ULTRASAT pipeline and the tasks needed for the completion of each component.

### Background and variance estimation

_Priority_ : **Medium**<br>
_Lead_ : **Eran?** <br>
_Involved_ : **Enrico** <br> 
_QA_ : <br>
_Status_ : Current algorithms are ok, but biased in dense fields. This causes degradation in the limiting magnitude.<br>

* mostly done with the new function **imUtil.background.modeVar_LogHist**
* improve the existing algorithms, and think of new approaches? Is it needed? Multi-iteration may solve the problem.
* back/var for subtraction and detection should be different.
* Better treatment of high-frequency variations
* Faster algorithms
* Multiple background estimation while doing multi-iteration PSF fitting

### PSF estimation

_Priority_ : **High** <br>
_Lead_ : **Eran** <br>
_Involved_ : **Sasha** <br> 
_QA_ : ?<br>
_Status_ : Currently using old version in imProc.psf.constructPSF, new version is in imProc.psf.populatePSF<br>

* Test
* Implement in existing code
* for several LAST images testing showed that both versions work equally well and produce almost the same PSF, so imProc.psf.populatePSF
can be implemented throughout the code as more modern and more sophisticated (but the name may be changed for something clearer like
imProc.psf.buildFitEmpiricalPSF) 
* for a simulated ULTRASAT image where the PSF depends on the source spectrum, both functions tend to select only a small amount of weak objects, whose PSF looks like a Gaussian, and build PSF from them, hence it does not match a number of most interesting objects and will not be useful to make photometry: need to test imProc.sources.findMeasureSources with a substantially non-Gaussian PSF  

### Gridded reference images

_Priority_ : **High** <br>
_Lead_ : **Nora & Eran** <br>
_Involved_ : <br> 
_QA_ : ?<br>
_Status_ : Mostly done. <br>

* Functionality in the FileNames class to locate reference images by ID or field-coordinate string. - Finished.
* In FileNames - I added a property named: BasePathRef - this should be used as the base locator.
* DemonLAST/getRefImage - Works for single images so far.
* Approach for Reference image versions. E.g., using the file name version. - Not yet implemented.
* works only if coordinate string or correct field id in file name

### Image subtraction

_Priority_ : **High** <br>
_Lead_ : ? <br>
_Involved_ : **Ruslan** <br> 
_QA_ : ?<br>
_Status_ : Current version in: imProc.sub.properSubtraction<br>

* Debug existing code: imProc.sub.properSubtraction
* Translient - test.
* Undersampled subtraction I: using multiple pixel-phase PSFs
* Undersampled subtraction II: Matan’s algorithm.

### Transients detection in image subtraction

_Priority_ : **High**<br>
_Lead_ : ? <br>
_Involved_ : **Ruslan** <br> 
_QA_ : ? <br>
_Status_ : First attempt in:imProc.sources.findTransients<br>

* Test

### PSF photometry

_Priority_ : **High** <br>
_Lead_ : **Sasha** <br>
_Involved_ : **Eran** <br>
_QA_ : ? <br>
_Status_ : Current version in imProc.sources.psfFitPhot - Need a multi-iteration version and improvement in the fitting.<be>

* Compare: imProc.psf.constructPSF (old) with imProc.psf.populatePSF (new)
* Compare two psf fitting algorithms: imUtil.sources.psfPhotCube (old) with imUtil.psf.psfPhot (new) which uses: imUtil.psf.psfChi2_RangeIter
* Better/robust convergence - New code in: imUtil.psf.psfChi2_RangeIter, imUtil.psf.psfChi2 - Need to test.
* Multi-iteration PSF fitting
* Faster
* Need to write imUtil.psf.psfFit (a new version of imUtil.source.psfFitCube) using psfChi2_RangeIter...
* Optional moment estimation after psf phot.
* End-to-End code for source finding and measuring - Template in: imProc.sources.mextractor

***

### Construct PSF from undersampled images

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : <br> 
_QA_ : ? <br>
_Status_ : Not started <br>

* Need to derive the equations for the solution.

### Astrometry

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : ? <br> 
_QA_ : ?<br>
_Status_ : Current code in imProc.astrometry<br>

* Explore why sometimes the algorithms do not converge
* Explore new algorithms

### Selecting reference images using the DB

_Priority_ : Medium <br>
_Lead_ : **Nora** <br>
_Involved_ : ? <br> 
_QA_ : ? <br>
_Status_ : not implemented, but workaround existing <br>

* use DB to select references based on image quality and other criteria
* so far used a python script that generates a bash script to copy refs, many currents references have bad quality (wind shake!)
* need to deal with different versions

### Approach and functionality for ungridded reference images 

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : ? <br> 
_QA_ : ?<br>
_Status_ : <br>

* A scheme to manage reference images: Define grid of reference images (size, overlap). 
What to interpolate? How to combine subimages? etc.
* Management
* Interpolation/stitching tools
* Faster interpolation
* Lanczos interpolation

### Image registration

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : **Enrico** <br> 
_QA_ : ?<br>
_Status_ : Existing code in: imProc.transIm.imwarp (some issues), imProc.transIm.interp2wcs<br>

* Missing: treatment for undersampled images.
* Requires interpolating to the nearest whole pixel. Sending the images + deltas to undersampled coaddition. 

### Image coaddition

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : ? <br> 
_QA_ : ? <br>
_Status_ : Current version in imProc.stack.coadd <br>

* Verify/debug weight options in existing coadd code 
* Robustness to CR
* Proper coaddition code (basics is in: imUtil.properCoadd.combine_proper). Need a partitioning scheme (operating on small blacks and stitch) + CR treatment
* Undersampled image coaddition

### Forced photometry

_Priority_ : Medium <br>
_Lead_ : ? <br>
_Involved_ : ? <br> 
_QA_ : ? <br>
_Status_ :<br>

* Forced photometry on subtraction images (Generalization of Nimrod's code)
* Forced photometry on a predefined list as part of the pipeline.
* Adaptive forced photometry for moving sources - refine source trajectory before forced phot.

### Relative photometry

_Priority_ : Medium <br>
_Lead_ : <br>
_Involved_ : **Yarin** <br> 
_QA_ : ? <br>
_Status_ : Existing code can be improved. Many tools in MatchedSources<br>

* test MatchedSources/lsqRelPhot
* Remove sources with bad flags (use searchFlags, countFlags)
* Investigate residuals
* Investigate cross-correlation function
* photometric calibration of the forced photometry reults

### Asteroid detection

_Priority_ : Medium  <br>
_Lead_ : **Eran?** <br>
_Involved_ : **David** <br> 
_QA_ : ? <br>
_Status_ : Search in individual epochs of a single visit is operational but not tested carefully.<br>

* imProc.asteroids.searchAsteroids_pmCat called by pipeline.generic.procMergeCoadd - Test carefully and debug.
* Asteroid orphan search in visit and among visits - main tool is ready: imUtil.asteroids.pairsMotionMatchKDTree
* Test report generation and submit report: imUtil.asteroids.generateReportMPC
* Streak detection

### DB

_Priority_ : Medium <br>
_Lead_ : **Sasha** <br>
_Involved_ : **Chen**, **Arie** <br> 
_QA_ : ? <br>
_Status_ : Current version is working, but not used so no extensive information on bugs.<br>

* Test speed for large DB

### Speed optimization of the lowest-level operations 

_Priority_ : Medium <br>
_Lead_ : **Eran** <br>
_Involved_: **Dan**, **Chen** <br>
_QA_ : **Dan** <br>
_Status_ : in progress

***

### PSF class

_Priority_ : **Low** <br>
_Lead_ : **Sasha** <br>
_Involved_ :<br> 
_QA_ : <br>
_Status_ : Mostly Done<br>

* Add functionality.

### External catalogs

_Priority_ : Low <br>
_Lead_ : <br>
_Involved_ : **Sasha** <br> 
_QA_ : ?<br>
_Status_ : Mostly in catsHTM<br>

* An astrometric/photometric catalog for ULTRASAT (catsHTM version)
* DECLeS-DR9

### Photometric calibration

_Priority_ : Low <br>
_Lead_ : **Simone** <br>
_Involved_ :<br> 
_QA_ : ? <br>
_Status_ : Current version in imProc.calib.photometricZP <br>

* A new approach for measuring the transmission.

### Source Detection 

_Priority_ : Low <br>
_Lead_ : ? <br>
_Involved_ : **Noam?** <br> 
_QA_ : ? <br>
_Status_ : Mostly exist<br>

* There may be a bug when running detection simultaneously with multiple PSFs. Need to test.

### Image Masking 

_Priority_ : Low/On-demand<br>
_Lead_ : **Eran** <br>
_Involved_ : **Enrico** <br> 
_QA_ : <br>
_Status_ : Many implemented (see BitDictionary, MaskImages, imProc.mask) <br>

* Need to add some additional functionality (e.g., the low/high gain bit, ghosts, spikes):
* imUtil.image.doubleGain2singleGain
* imUtil.image.singleGain2doubleGain
* imUtil.imProc.lowHighGainUnify
* imUtil.filter.findDiffractionSpikes
* imUtil.mask.maskDiffractionSpikes

### Master corrections (bias, flat, gain, etc.)

_Priority_ : Low <br>
_Lead_ : ? <br>
_Involved_ : **Enrico** <br> 
_QA_ : <br>
_Status_ : Mostly done (in CalibImages, imProc.dark, imProc.flat)<br>

* Test the options to identify problematic bias/dark images.
* Test the evolution of bad pixels masks.
* Build a dark/bias management system - e.g., how to select the right dark/flat image based on Mode/ExpTime/etc.
* Calib images DB
* Extrapolating Dark images to different exp times.
* Test the options to identify problematic flats.
* Removal of stars from flat images
* A function for star (low frequency) flat field.
* Tools to measure gain (in imProc.instChar) - map of per pixel values (at least, for USat)
* Non-linearity - implemented in CalibImages class, but not activated.
* Fringing correction

### Pipeline tools

_Priority_ : Low <br>
_Lead_ : **Eran** <br>
_Involved_ :<br> 
_QA_ : ?<br>
_Status_ : Current functionality in pipeline.generic <br>

* More functionality
* Memory efficient version 
* Robustness to individual bad images in sequence

### Pipeline Managers

_Priority_ : Low <br>
_Lead_ : **Eran** <br>
_Involved_ :<br> 
_QA_ : ?<br>
_Status_ : Current version in pipeline.DemonLAST <br>

* Cleaning code
* More options

### High level functionality

_Priority_ : On-demand <br>
_Lead_ : <br>
_Involved_ :<br> 
_QA_ : ? <br>
_Status_ : Some exist <br>

* DS9analysis - A new class for analysis in the ds9 environment. Add features.

## General functionality





