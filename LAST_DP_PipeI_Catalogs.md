# LAST Data Products/pipeline I / Catalogs

The image catalog content and column descriptions.

## Catalogs
Each LAST image is associated with a source catalog. There are several types of image catalogs:
1. Individual / Epoch image catalogs
2. Visit image catalogs
3. Reference image catalogs
4. Subtraction image catalog

This page is relevant to (1), (2), and (3). For the subtraction image catalog see: 
Each line in the catalog corresponds to a source.
Sources with `SN_2-SN_1<0` (e.g., hot pixels, cosmic rays) were removed from the catalog.

## File names

This content is available either as a FITS table associated with the image (including headers: see ),
or in the LAST products database.

## Column names:

In each catalog, the following column names are available.

| Column | Units | Description |
|:----------|:-----|:--------|
|`XPEAK`   | pix   | The integer-pixel X position (in the cropped image) of the sources as measured from the local maxima in the matched-filter image|
|`YPEAK`   | pix   | The integer-pixel Y position (in the cropped image)of the sources as measured from the local maxima in the matched-filter image|
|`X1`      | pix   | The 1st moment X position of the source |
|`Y1`      | pix   | The 1st moment Y position of the source |
|`X`       | pix   | The PSF-fit X position of the source |
|`Y`       | pix   | The PSF-fit Y position of the source |
|`RA`      | deg   | The J2000.0 Right Ascension corresponding to the X,Y position of the source|
|`Dec`     | deg   | The J2000.0 Right Ascension corresponding to the X,Y position of the source|
|`X2`      | pix $^2$ | The 2nd $X^2$ weighted central moment of the source |
|`Y2`      | pix $^2$ | The 2nd $Y^2$ weighted central moment of the source |
|`XY`      | pix $^2$ | The 2nd $XY$ weighted central moment of the source |
|`SN_1`    |       | The S/N assuming the source is a delta-function |
|`SN_2`    |       | The S/N assuming the source has an unresolved PSF (as measured in the image)|
|`SN_3`    |       | The S/N assuming the source is a PSF slightly extended (by an exponential profile)|
|`SN`      |       | The S/N of the PSF fitting |
|`PSF_CHI2DOF`|     | The $\chi^{2}$/dof of the PSF fit|
|`FORCED`  |       | 0 if source was found by matched-filtering process; 1 for sources from the forced-photometry input list|
|`MITER`   |       | The number of PSF-fitting iterations in which the source was found|
|`BACK_IM` | $e^{-}$ | The background in the position of the source as measured in the background image|
|`BACK_ANNULUS`| $e^{-}$| The background around the source as measured from the median of the pixels in the annulus around the source| 
|`VAR_IM`  | $e^{2}$ | The variance in the position of the source as measured in the variance image|
|`STD_ANNULUS`| $e^{-}$ | The StD of the background around the source as measured from the StD of the pixels in the annulus around the source| 
|`FLUX_APER_3`| $e^{-}$ | The annulus-background-subtracted flux of the source as measured in aperture #3 (6 pix radius) |
|`FLUXERR_APER_3`| $e^{-}$ | The error in the flux corresponding to `FLUX_APER_3`. Measured from $\sqrt(F + S^2)./F$, where $F$ is the source flux, and $S$ is `STD_ANNULUS`.|
|`FLUX_APER_2`| $e^{-}$ | The annulus-background-subtracted flux of the source as measured in aperture #2 (4 pix radius) |
|`FLUXERR_APER_2`| $e^{-}$ | The error in the flux corresponding to `FLUX_APER_2`. Measured from $\sqrt(F + S^2)./F$, where $F$ is the source flux, and $S$ is `STD_ANNULUS`.|
|`FLUX_APER_1`| $e^{-}$ | The annulus-background-subtracted flux of the source as measured in aperture #1 (2 pix radius) |
|`FLUXERR_APER_1`| $e^{-}$ | The error in the flux corresponding to `FLUX_APER_1`. Measured from $\sqrt(F + S^2)./F$, where $F$ is the source flux, and $S$ is `STD_ANNULUS`.|
|`MAG_APER_1`| mag | Calibrated magnitude in aperture 1 (2-pixel radius). The calibration is done to `MAG_APER_3` using the transmission fitting method (Garrappa et al. 2024) and includes aperture correction.|
|`MAGERR_APER_1`| mag | Error in the aperture 1 (2-pixel radius) photometry. Including Poisson noise + Background noise, but without the calibration uncertainty.|
|`FLUX_PSF`      | $e^{-}$ | PSF-fit flux |
|`FLUXERR_PSF`   | $e^{-}$ | The error in the PSF-fit flux |


