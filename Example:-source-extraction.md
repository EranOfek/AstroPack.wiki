# Source extraction examples

Here we assume we start with a bias subtracted and flat corrected image (see examples in <a href="https://github.com/EranOfek/AstroPack/wiki/imProc.flat">imProc.flat</a> and <a href="https://github.com/EranOfek/AstroPack/wiki/CalibImages">CalibImages</a>).      
We provide examples that include background estimation, source extraction, PSF estimation, PSF fitting, and astrometry.
We also assume that the images are in units of electrons (i.e., the image is multiplied by the gain).
Finally, we assume that the images are stored in an <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> object.

## Step-by-step example:

The first step is to estimate the background and variance:

```matlab
% assuming the images we would like to analyze are stored in an AstroImage object named AI:
AI = imProc.background.background(AI);
% You can control the background estimation parameters:
% for more info see the background help.
AI = imProc.background.background(AI, 'SubSizeXY',[256 256], 'BackFun',@median);
```

After applying the background function, the background and variance images are stored in the AI AstroImage object.
Next, we can find sources. This can be done using imProc.sources.findSources to locate the X,Y position of candidate sources.
In order to find sources and to measure their properties, including first and second moments, <a href="https://github.com/EranOfek/AstroPack/wiki/Photometry">aperture photometry, convolutional-based photometry</a>, and flags propagation.

```matlab
AI = imProc.sources.findMeasureSources(AI);
```



## Sources extraction and astrometry in one step



