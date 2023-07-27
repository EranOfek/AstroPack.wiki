# Description

The function can be employed to simulate an image obtained with one of the four ULTRASAT tiles 
exposed to a number of emission sources in its field of view. 
The primary outputs are an AstroImage object and a FITS image file, 
as well as ds9-style region files containing positions of all the modeled sky sources.

## Possible inputs

* the tile name (A, B, C, D), def. to B 
* a source catalog: 
  * an AstroCatalog object or
  * an XY source table or 
  * the number of sources N to be randomly distributed in the tile FOV (def. to 10)
* source magnitudes: an array mag (or 1 mag for all, def. to 20) and the filter for which the magnitudes are set (def. ULTRASAT R1)
* source spectra: 
  * an array of AstroSpec objects or 
  * an array of spectral parameters (‘BB’ + temp. or ‘PL’ + index) different or same for all the sources or 
  * an array of N source spectra as N table columns [+ wavelength grid in the last N+1 column if the grid differs from the 2000:1:11000 A grid] 
* the desired PSF resolution (1/47.5, 1/10, ⅕, ½, 1 of the ULTRASAT pixel) (def. to ⅕) 
* the number of exposures in a set (def. to 3) and the exposure length (def. to 300 s)
* the rotation angle of each source or one angle for all the objects (def. to 0 deg) 
* the maximal array size limit (technical, tradeoff of speed and memory), def. to 8 Gb
* the noise parameters ( dark counts, Cherenkov, read-out, the sky background [average values used, to be made observation-specific, i.e. time and orientation dependent], Poisson) 
* the source injection method (technical) 
* the output type (an AstroImage object, a FITS file, or both)
* the output directory (def. to current)

## Example

```matlab
% Make an ULTRASAT tile 'B' image of 10 sources randomly distributed in the tile FOV, 
% all with the same default magnitude and spectrum, for 3 standard exposures of 300 seconds each,
% with source PSFs calculated at the scale of 1/5 pixel.
SimImage = ultrasat.usim('Cat', 10); 
% Make an ULTRASAT tile 'A' image of sources with coordinates from the catalog Cat,
% of ULTRASAT R11 magnitudes listed in the vector Mag and spectra 
% given by the vector of AstroSpec objects Spec, for 10 standard exposures of 300 seconds each, 
% with source PSFs calculated at the scale of 1/2 pixel.
SimImage = ultrasat.usim('Cat', Cat, 'Mag', Mag, 'Spec', Spec, 'Tile', 'A', 'Exposure', [10 300],...
                          'ImRes', 2, 'FiltFam', {'ULTRASAT'}, 'Filt', {'R11'});
```
