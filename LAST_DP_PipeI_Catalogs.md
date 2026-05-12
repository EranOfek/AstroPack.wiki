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



| Column           | Units         | Description                                                                                                                                                               |
| :--------------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `XPEAK`          | pix           | Integer-pixel X position of the source in the cropped image, measured from the local maximum in the matched-filter image.                                                 |
| `YPEAK`          | pix           | Integer-pixel Y position of the source in the cropped image, measured from the local maximum in the matched-filter image.                                                 |
| `X1`             | pix           | First-moment X position of the source.                                                                                                                                    |
| `Y1`             | pix           | First-moment Y position of the source.                                                                                                                                    |
| `X2`             | pix $^2$       | Weighted second central moment, $\langle X^2 \rangle$, of the source.                                                                                                     |
| `Y2`             | pix $^2$       | Weighted second central moment, $\langle Y^2 \rangle$, of the source.                                                                                                     |
| `XY`             | pix $^2$       | Weighted second central cross moment, $\langle XY \rangle$, of the source.                                                                                                |
| `SN_1`           | —             | Signal-to-noise ratio assuming the source is a delta function.                                                                                                            |
| `SN_2`           | —             | Signal-to-noise ratio assuming the source is an unresolved PSF, as measured in the image.                                                                                 |
| `SN_3`           | —             | Signal-to-noise ratio assuming the source has a slightly extended PSF, modeled with an exponential profile.                                                               |
| `BACK_IM`        | $e^{-}$       | Background at the source position, measured from the background image.                                                                                                    |
| `VAR_IM`         | $(e^-)^2$     | Variance at the source position, measured from the variance image.                                                                                                        |
| `BACK_ANNULUS`   | $e^{-}$       | Local background around the source, estimated as the median pixel value in an annulus around the source.                                                                  |
| `STD_ANNULUS`    | $e^{-}$       | Standard deviation of the local background, measured from the pixels in an annulus around the source.                                                                     |
| `FLUX_APER_1`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 1, with radius 2 pix.                                                                     |
| `FLUX_APER_2`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 2, with radius 4 pix.                                                                     |
| `FLUX_APER_3`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 3, with radius 6 pix.                                                                     |
| `FLUXERR_APER_1` | —             | Relative error in the flux corresponding to `FLUX_APER_1`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `FLUXERR_APER_2` | —             | Relative error in the flux corresponding to `FLUX_APER_2`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `FLUXERR_APER_3` | —             | Relative error in the flux corresponding to `FLUX_APER_3`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `MAG_APER_1`     | mag           | Calibrated magnitude in aperture 1, with radius 2 pix.                                                                                                                    |
| `MAG_APER_2`     | mag           | Calibrated magnitude in aperture 2, with radius 4 pix.                                                                                                                    |
| `MAG_APER_3`     | mag           | Calibrated magnitude in aperture 3, with radius 6 pix. The calibration is likely derived using the transmission-fitting method and includes aperture correction.          |
| `MAGERR_APER_1`  | mag           | Photometric uncertainty of `MAG_APER_1`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `MAGERR_APER_2`  | mag           | Photometric uncertainty of `MAG_APER_2`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `MAGERR_APER_3`  | mag           | Photometric uncertainty of `MAG_APER_3`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `FLUX_XYPEAK`    | $e^{-}$       | Flux-like matched-filter or detection statistic measured at the integer-pixel peak position `XPEAK`,`YPEAK`. Exact definition should be verified from the pipeline code.  |
| `FLAGS`          | —             | Source-quality, measurement, or processing bit-mask flags. Exact bit definitions should be documented separately.                                                         |
| `X`              | pix           | PSF-fit X position of the source.                                                                                                                                         |
| `Y`              | pix           | PSF-fit Y position of the source.                                                                                                                                         |
| `FLUX_PSF`       | $e^{-}$       | PSF-fit flux of the source.                                                                                                                                               |
| `MAG_PSF`        | mag           | Calibrated magnitude corresponding to the PSF-fit flux.                                                                                                                   |
| `MAGERR_PSF`     | mag           | Photometric uncertainty of `MAG_PSF`, including PSF-fit flux uncertainty but excluding calibration uncertainty unless otherwise specified.                                |
| `PSF_CHI2DOF`    | —             | Reduced $\chi^2$ of the PSF fit, $\chi^2/\mathrm{dof}$.                                                                                                                   |
| `SN`             | —             | Signal-to-noise ratio of the PSF fit.                                                                                                                                     |
| `MITER`          | —             | Number of the PSF-fitting iteration in which the source was found.                                                                                                        |
| `RA`             | deg           | J2000.0 right ascension corresponding to the PSF-fit `X`,`Y` position of the source.                                                                                      |
| `Dec`            | deg           | J2000.0 declination corresponding to the PSF-fit `X`,`Y` position of the source.                                                                                          |
| `MergedCatMask`  | —             | Mask or bit mask indicating whether, and possibly how, the source is associated with entries in a merged/catalog-level source list. Exact bit meaning should be verified. |
| `DistMP`         | pix or arcsec | Distance of the source from the matched or merged-catalog position, or from another reference position. Exact units and definition should be verified.                    |
| `AIRMASS`        | —             | Airmass of the observation at the source/image position or exposure time.                                                                                                 |
| `UPIX_PAR`       | —             | Upper-pixel parameter associated with the source, likely related to saturation, bad pixels, or pixel-mask statistics. Exact definition should be verified.                |
| `UPIX_LOW`       | —             | Lower threshold or lower-bound pixel-mask/statistic parameter associated with the source. Exact definition should be verified.                                            |
| `UPIX_HIG`       | —             | Upper threshold or upper-bound pixel-mask/statistic parameter associated with the source. Exact definition should be verified.                                            |
| `AB_ZP`          | mag           | AB-magnitude photometric zero point used to convert instrumental fluxes into AB magnitudes.                                                                               |
| `MAG_AB_APER_1`  | mag           | AB-calibrated magnitude in aperture 1, with radius 2 pix.                                                                                                                 |
| `MAG_AB_APER_2`  | mag           | AB-calibrated magnitude in aperture 2, with radius 4 pix.                                                                                                                 |
| `MAG_AB_APER_3`  | mag           | AB-calibrated magnitude in aperture 3, with radius 6 pix.                                                                                                                 |
| `MAG_AB_PSF`     | mag           | AB-calibrated magnitude corresponding to the PSF-fit flux.                                                                                                                |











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


