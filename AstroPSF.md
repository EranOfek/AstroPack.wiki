# Description
**Class Hierarchy: Base -> Component -> AstroPSF**

AstroPSF is a container for multi-dimensional point spread functions (PSFs) of emission sources, i.e. normalized images of point-like sky objects seen under various observation conditions with various telescopes and detectors. The class also provides basic functionality for PSF data manipulation.

## Properties

* DataPSF -- multi-D data cube with PSF image stamps (X,Y) in the first two dimensions
* DataVar -- variance of the PSF stamps
* Oversampling -- pixel oversampling in X and Y (may be different) 
* FunPSF -- PSF-generating function, e.g., Map = Fun(Data, X,Y, Color, Flux)
* DimName -- a cell array with the names of DataPSF dimensions over 2 (the default set is {'Wave', 'PosX', 'PosY', 'PixPhaseX', 'PixPhaseY'})
* DimVals -- a cell array with the desired PSF stamp coordinates in the upper dimensions of DataPSF
* InterpMethod -- a cell array of interpolation methods applied over each of the DataPSF dimensions
* StampSize -- the desired PSF stamp size in X and Y 
* FWHM -- a FWHM of some default PSF stamp
* FluxContainmentRadius -- a quantile radius of some default PSF stamp
* Nstars -- the number of stars employed to build the PSF stamp 

% ## Constructor
% ## Setters and getters
% ## Static methods

## Methods

* getPSF -- the most basic function used to obtain a PSF stamp from an AstroPSF object and a set of parameters; many of other class functions
relay on getPSF 

* specWeightedPSF -- produce a spectrum-weighted PSF of a single-element AstroPSF object
* isemptyPSF -- сheck if PSFData is empty
* fitFunPSF -- fit a composite function to a PSF stamp and replace it
* curve_of_growth -- calculate a curve of growth of a PSF including radii
* moment2 -- calculate the moments and aperture photometry of all PSF stamps in an AstroPSF object
* fwhm -- calculate the FWHM of a PSF using the curve of growth
* radialProfile -- extract a radial profile from an AstroPSF object 
* images2cube -- transform an array of AstroPSF into a cube of PSFs
* padShift -- pad a PSF with zeros and shift its center
* full2stamp -- given a PSF contained in a full-size image, generate a stamp of the PSF
* suppressEdges -- multiply the PSF by edge suppressing function (e.g., cosbell)
* normPSF -- normalize a PSF so that its sum is 1
* even2odd -- rescale a PSF so that the stamp size becomes odd in both directions
* surface -- plot a PSF using matlab surface function
* plotRadialProfile -- plot radial profiles of the input AstroPSF objects

### Examples

```matlab
% create an empty AstroPSF object and fill the DataPSF with a simple 2D stamp:
AP = AstroPSF; P = imUtil.kernel2.gauss; AP.DataPSF = P;
% get a radial profile of the PSF stamp:
[R, V] = AP.radialProfile;
% measure the moments and make an aperture photometry of the PSF:
[M1,M2,Aper] = moment2(AP,'moment2Args',{'Momradius',4,'Annulus',[3, 4]});

```

More examples can be found in **AstroPSF.unitTest** (https://github.com/EranOfek/AstroPack/blob/dev1/matlab/image/%40AstroPSF/unitTest.m).