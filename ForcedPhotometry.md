# Background

Forced <a href="https://github.com/EranOfek/AstroPack/wiki/Photometry">photometry</a> refers to extracting photometry for sources with exactly or roughly known positions. This may include aperture photometry or PSF-fit photometry.

# Forced photometry using imProc.sources.findMeasureSources

Given a <a href="https://github.com/EranOfek/AstroPack/wiki/Dark-and-Flat-calibration">calibrated</a> and <a href="https://github.com/EranOfek/AstroPack/wiki/imProc.background">background subtracted</a> image stored in an <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> object, extract photometry based on known X, Y pixel positions:

```matlab
AI = imProc.sources.findMeasureSources(AI, 'ForcedList',[X, Y], 'OnlyForced',true);
% If OnlyForce=false (default), then will find sources and also perform forced photometry.
```

# Forced photometry using imProc.sources.forcedPhot

This function can be used to perform PSF-fit forced photometry on the position of stationary or moving sources.
The output of this function is a <a href="https://github.com/EranOfek/AstroPack/wiki/MatchedSources">MatchedSources</a> object that contains the photometry of the sources.

By default, the forced photometry is allowd to shift the best fit position by up to 0.5 pixels.
To relax or change this default you can use the: _MomentMaxIter_, _UseMomCoo_, _SmallStep_, _MaxStep_, _MaxIter_ arguments.

### Forced photometry by pixel positions:
```matlab
R=imProc.sources.forcedPhot(AI, 'Coo',[X Y], 'CooUnits','pix');
```

### Forced photometry by RA/Dec positions:
```matlab
R=imProc.sources.forcedPhot(AI, 'Coo',[RA, Dec]);
```

In the case the coordinates are in RA/Dec then by default, the function will also perform forced photometry on all GAIA-DR3 catalog positions within 300 arcseconds from the target position.
The following arguments can be used to control this behavior: _AddRefStarsDist_,  _AddCatName_, and _RefColNames_.

### Forced photometry for moving source:
```matlab
R=imProc.sources.forcedPhot(AI, 'Coo',[RA, Dec], 'Moving',true);
```
For this case, Moving=true, the 'Coo' argument contains an entry per each AstroImage element (which we refer as epoch), and the forced photometry is performed on each image in a different location.

In order to generate a list of coordinates for a moving target for each image in an AstroImage object:
```matlab
% read FITS images into an AstroImage object.
% Note: we assume that the images are fully calibrated and contain astrometric solution.
AI = AstroImage('*.fits');

% get the JD of all the images:
JD = AI.julday;

% get predicted position of your moving target between min(JD) and max(JD):
[Cat]=celestial.SolarSys.jpl_horizons('ObjectInd','9804','StartJD',floor(min(JD)-1),'StopJD',ceil(min(JD)+1), 'StepSizeUnits','h');

% Interpolate the columns of Cat onto the times in JD:
Cat.interp1('JD',{'RA','Dec','r','Delta'}, JD);

R=imProc.sources.forcedPhot(AI, 'Coo',Cat, 'Moving',true);
```

# Forced photometry using pipeline.last.forcedPhotAll

The pipeline.last.forcedPhotAll function can be used on LAST images.
The function looks, recursively,  for all relevant images in a directory tree. Next, it uses
 using imProc.sources.forcedPhot to perform forced photometry on a stationary or moving source in the images.

```matlab
MS=pipeline.last.forcedPhotAll('Coo',[50.0452635724,+8.748787337], 'FileTemp','LAST*_089+48_*_sci_proc_Image_*.fits')
```

# Generate a light curve

TBD
