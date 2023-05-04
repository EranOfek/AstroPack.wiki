# Description

Make an artificial sky image with rotated and jitter-blurred source point source functions (PSFs) injected to the catalog positions.
The mandatory inputs are the image sizes, the pixel positions of the emission sources, their integral count rates, and their PSF stamps (it is also possible to use one PSF stamp for all the sources). It is possible to rotate the source PSFs by individual angles or by a single angle for all the sources.
The outputs are a 2D array containing the resulting source image and a 2+1 D array of rotated and jitter-blurred source PSFs.

## Example

```matlab
% Make a SizeX x SizeY sky image containing images of input sources all rotated by -90 deg
% (X, Y, CPS are vectors, PSF is either a 2D or a 3D array):
[Image, JPSF] = imUtil.art.injectArtSrc (X, Y, CPS, SizeX, SizeY, PSF, 'RotatePSF', -90);
```
