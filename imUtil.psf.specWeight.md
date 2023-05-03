# Description

Given an array of source spectra and their positions on the detector plane, as well as an array of laboratory-measured 
point spread functions (PSFs) for various wavelengths and positions on the plane, the function makes a 3-D array  
where 2-D spectrum-weighted PSFs are contained for each of the sources.

## Example

```matlab
% basic usage with mandatory inputs only:
% (SpecSrc is a vector of AstroSpec spectra, RadSrc is a vector of source pixel distances,
% PSFData is a 4-D array of laboratory PSFs)
% 
PSF = imUtil.psf.specWeight( SpecSrc, RadSrc, PSFdata);
% extended capabilities:
% (Rad is a vector of radial distances of the lab PSFs, 
% Lambda is a vector of wavelengths of the lab PSFs, 
% SpecLam is a vector of wavelengths of the source spectra (same for all),
% SizeLimit is the maximal array size in Gb which determines the calculation method: 
% a too large array may cause out of memory error, while for a smaller array 
% a faster algorithm is employed
PSF = imUtil.psf.specWeight( SpecSrc, RadSrc, PSFdata, ...
'Rad', Rad, 'Lambda', WavePSF, 'SpecLam', Wave, 'SizeLimit', 8);
```