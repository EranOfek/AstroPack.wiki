# Description

In an given artificial sky image inject a list of input sources to their catalog positions with source point spread functions (PSFs) scaled relative to the image pixel size by a given factor. 
The mandatory inputs are the initial sky image (without sources), a 3-columnt table of sources (X, Y, full band flux normalization), a pixel scaling factor, and a 2+1 D array of source PSFs.
The output is a 2D array containing the resulting sky image.

## Example

```matlab
% Inject into Image0 all the source PSFs scaled by the factor Scaling at positions given by Cat:
Image1 = imUtil.art.directInjectSources (Image0, Cat, Scaling, PSF);
```