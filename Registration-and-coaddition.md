# Introduction

Image registration and coaddition are essential for creating deep images, and reference images.
The registration of images can be done using various methods. For example, by using the images WCS, cross-correlating images, or finding transformations between star catalogs in pixel units.

After the images are registered we can coadd the images in order to increase the S/N, compared with the individual images.
In the most general case, image coaddition may contain the following steps.
1. Subtracting the background from individual images.
2. Estimating the background variance.
3. Estimating the transmission (i.e., zero point of each image),
4. Coadd the images with weights, and possible robust statistics (e.g., sigma-clipping).

A significant issue when coadding astronomical images is that many times, different images have different Point Spread Function (PSF).
Therefore, some methods can take the variable PSF into account (i.e., <a href="https://ui.adsabs.harvard.edu/abs/2017ApJ...836..187Z/abstract">Zackay and Ofek 2017a<a/>, <a href="https://ui.adsabs.harvard.edu/abs/2017ApJ...836..188Z/abstract">Zackay and Ofek 2017b</a>).

# Full examples

## Example I: Simple coaddition of images using their WCS

Here, we assume that we have a set of images stored in an <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> object, and these images have a <a href="">WCS</a> astrometric solution in their <a href="https://github.com/EranOfek/AstroPack/wiki/AstroHeader">headers</a>.

```matlab
% populate the WCS - This step can be skipped if the WCS property is populated.
% This step take the WCS infornation in the header and copy it to an AstroWCS object in the WCS property:
AI.populateWCS;

% Register the images against a reference image in the first element of AI(1):
% Note that we are using CreateNewObj=true, in order not to destroy the content of AI:
RegisteredAI = imProc.transIm.imwarp(AI, AI(1), 'CreateNewObj',true);
```
In many cases, you may be interested in removing the background from the images prior to coaddition:
If the Back property is empty in the AstroImage, start by populating it (see also <a href="https://github.com/EranOfek/AstroPack/wiki/imProc.background">imProc.background</a>):
```matlab
AI.subtractBackground;
```

Note that, if the Back property is not populated, then the last command will populate it using the
<a href="https://github.com/EranOfek/AstroPack/wiki/imProc.background">imProc.background.background</a> function.

Finally, we can coadd the images:
```matlab
[Result] = imProc.stack.coadd(RegisteredAI);
```

The last function has many arguments that can be used to select a coaddition operator (e.g., sigmaclip, median, etc.),
and various weights.
However, proper image coaddition is performed using different functions (see below).
 
## Example II

