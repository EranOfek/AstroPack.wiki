# LAST Data Products/pipeline I / Headers

This page describes the FITS image headers of LAST data products.

## Header keywords
Here we provide descriptions of special header keywords. Standard keywords (e.g., 'NAXIS1') are excluded.
Group corresponds to the general topic or theme that keywords belong to and Tables indicate in which tables the keyord is present (E-Epoch, V-Visit; ...)

|Group    | Tables| Key      | Units | Description |
|:--------|:------|:---------|:------|:------------|
|         | EC    |`JD`      | JD    | Julian day of the begining of exposure |
|         | EC    |`MIDJD`   | JD    | Julian day of mid-exposure |
|         | EC    |`EXPTIME` | s     | Exposure time of image |
| PSF info| EC    |`FWHM`    |   arcsec     | FWHM measured by the radial cumsum of the PSF flux crossing half the total flux (i.e., effective radius of half the energy)|
|         | EC    |`PSF_FITN`|             | Normalization of Gaussian fit, where the PSF is normalized to unity.| 
|         | EC    |`PSF_FITA`| arcsec  | $\sigma$-width of the major axis of the best fit Gaussian.| 
|         | EC    |`PSF_FITB`| arcsec | $\sigma$-width of the minor axis of the best fit Gaussian.| 
|         | EC    |`PSF_FITT`| deg      | Rotation angle of the best fit 2D Gaussian measured from the X-axis counterclock wise.| 
| Matched | C     |`RP_MRMS`  | mag      | Minimum RMS of relative photometry over all epochs in vist |
|         | C     |`RP_MMRMS` | mag      | Magnitude of the minimum RMS of relative photometry over all epochs in vist |
| ID      | C     |`ID_PROCF` | string   | ID of the first proc images in the visit coadd.|
|         | C     |`ID_PROCL` | string   | ID of the last proc images in the visit coadd. |





| Group                    | Tables | Key         | Units                        | Description                                                                                                                           |
| :----------------------- | :----- | :---------- | :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| FITS structure           |        | `SIMPLE`    | bool                         | Indicates that the file conforms to the FITS standard.                                                                                |
| FITS structure           |        | `BITPIX`    | bit                          | Number of bits per data pixel. Negative values indicate floating-point data.                                                          |
| FITS structure           |        | `NAXIS`     |                              | Number of data axes in the image.                                                                                                     |
| FITS structure           |        | `NAXIS1`    | pixel                        | Length of image axis 1.                                                                                                               |
| FITS structure           |        | `NAXIS2`    | pixel                        | Length of image axis 2.                                                                                                               |
| FITS structure           |        | `EXTEND`    | bool                         | Indicates that the FITS file may contain extensions.                                                                                  |
| FITS structure           |        | `LONGSTRN`  | string                       | Long-string convention used for FITS header values continued over multiple cards.                                                     |
| FITS checksum            |        | `CHECKSUM`  | string                       | FITS header/data checksum keyword.                                                                                                    |
| FITS checksum            |        | `DATASUM`   | string                       | FITS data checksum keyword.                                                                                                           |
| File info                |        | `FILENAME`  | string                       | Name of the FITS file.                                                                                                                |
| File info                |        | `CRDATE`    | UTC                          | UTC date and time when the file was created.                                                                                          |
| Project info             |        | `PROJNAME`  | string                       | LAST project/system name.                                                                                                             |
| Project info             |        | `FULLPROJ`  | string                       | Full LAST project/system identifier.                                                                                                  |
| Project info             |        | `NODENUMB`  |                              | LAST node number.                                                                                                                     |
| Project info             |        | `TIMEZONE`  | h                            | Observatory/local time-zone offset.                                                                                                   |
| Project info             |        | `MOUNTNUM`  |                              | Mount number.                                                                                                                         |
| Software                 |        | `GITASTRP`  | string                       | Git version or branch identifier of the astronomy processing/control software.                                                        |
| Software                 |        | `GIT_CAMR`  | string                       | Git version or branch identifier of the camera-control software.                                                                      |
| Software                 |        | `GITFOCUS`  | string                       | Git version or branch identifier of the focus-control software.                                                                       |
| Software                 |        | `PIPEVER`   | string                       | Pipeline version or Git identifier.                                                                                                   |
| Observatory              |        | `OBSLON`    | deg                          | Longitude of the observatory.                                                                                                         |
| Observatory              |        | `OBSLAT`    | deg                          | Latitude of the observatory.                                                                                                          |
| Observatory              |        | `OBSALT`    | m                            | Height of the observatory above sea level.                                                                                            |
| Environment              |        | `MNTTEMP`   | deg C                        | Temperature measured by the mount sensors.                                                                                            |
| Time                     |        | `JD_START`  | JD                           | Julian day at the time the observing command was given.                                                                               |
| Time                     |        | `JD`        | JD                           | Julian day at exposure start.                                                                                                         |
| Time                     |        | `MIDJD`     | JD                           | Julian day of mid-exposure, or weighted mean observation time for coadds.                                                             |
| Time                     |        | `MINJD`     | JD                           | Mid-exposure Julian day of the first coadded observation.                                                                             |
| Time                     |        | `MAXJD`     | JD                           | Mid-exposure Julian day of the last coadded observation.                                                                              |
| Time                     |        | `DATE-OBS`  | UTC                          | UTC date and time at exposure start.                                                                                                  |
| Time                     |        | `TIME`      | string                       | Exposure time string used in file and directory naming.                                                                               |
| Time                     |        | `LST`       | deg                          | Local sidereal time at exposure start.                                                                                                |
| Pointing                 |        | `RA`        | deg                          | J2000 right ascension including telescope offset.                                                                                     |
| Pointing                 |        | `DEC`       | deg                          | J2000 declination including telescope offset.                                                                                         |
| Pointing                 |        | `M_RA`      | deg                          | Mount physical pointing right ascension.                                                                                              |
| Pointing                 |        | `M_HA`      | deg                          | Mount physical pointing hour angle.                                                                                                   |
| Pointing                 |        | `M_DEC`     | deg                          | Mount physical pointing declination.                                                                                                  |
| Pointing                 |        | `EQUINOX`   | yr                           | Equinox of the coordinate system.                                                                                                     |
| Pointing                 |        | `M_AZ`      | deg                          | Mount physical pointing azimuth.                                                                                                      |
| Pointing                 |        | `M_ALT`     | deg                          | Mount physical pointing altitude.                                                                                                     |
| Pointing                 |        | `M_JRA`     | deg                          | Mount center J2000 right ascension.                                                                                                   |
| Pointing                 |        | `M_JDEC`    | deg                          | Mount center J2000 declination.                                                                                                       |
| Pointing                 |        | `M_ARA`     | deg                          | Mount apparent equinox-of-date right ascension.                                                                                       |
| Pointing                 |        | `M_AHA`     | deg                          | Mount apparent equinox-of-date hour angle.                                                                                            |
| Pointing                 |        | `M_ADEC`    | deg                          | Mount apparent equinox-of-date declination.                                                                                           |
| Pointing                 |        | `M_ADRA`    | deg                          | Mount apparent right ascension including distortion correction.                                                                       |
| Pointing                 |        | `M_ADHA`    | deg                          | Mount apparent hour angle including distortion correction.                                                                            |
| Pointing                 |        | `M_ADDEC`   | deg                          | Mount apparent declination including distortion correction.                                                                           |
| Pointing                 |        | `AIRMASS`   |                              | Airmass at the time of observation.                                                                                                   |
| Tracking                 |        | `TRK_RA`    | arcsec s$^{-1}$              | Tracking speed in right ascension.                                                                                                    |
| Tracking                 |        | `TRK_DEC`   | arcsec s$^{-1}$              | Tracking speed in declination.                                                                                                        |
| Focus                    |        | `FOCUS`     | step                         | Current focuser position.                                                                                                             |
| Focus                    |        | `PRVFOCUS`  | step                         | Previous focuser position.                                                                                                            |
| Image info               |        | `IMTYPE`    | string                       | Image type, e.g., science image.                                                                                                      |
| Image info               |        | `OBJECT`    | string                       | Target or object name.                                                                                                                |
| Image info               |        | `FILTER`    | string                       | Filter used for the exposure.                                                                                                         |
| Image info               |        | `COUNTER`   |                              | Exposure or frame counter.                                                                                                            |
| Image info               |        | `EXPTIME`   | s                            | Exposure time.                                                                                                                        |
| Image scaling            |        | `BZERO`     |                              | FITS data offset used for scaling stored pixel values.                                                                                |
| Image scaling            |        | `BSCALE`    |                              | FITS data scale factor applied to stored pixel values.                                                                                |
| Camera                   |        | `EXPMODE`   | string                       | Camera exposure mode.                                                                                                                 |
| Camera                   |        | `GAIN`      | e$^{-}$/ADU?                 | Detector gain. Exact units should be verified from the camera configuration.                                                          |
| Camera                   |        | `READNOI`   | e$^{-}$?                     | Detector read noise. Exact units should be verified from the camera configuration.                                                    |
| Camera                   |        | `DARKCUR`   | e$^{-}$ s$^{-1}$ pix$^{-1}$? | Detector dark current. Exact units should be verified from the camera configuration.                                                  |
| Camera                   |        | `SATURVAL`  | ADU                          | Saturation value.                                                                                                                     |
| Camera                   |        | `NONLIN`    | ADU                          | Approximate non-linearity threshold.                                                                                                  |
| Camera                   |        | `BINX`      | pixel                        | Detector binning factor along the X axis.                                                                                             |
| Camera                   |        | `BINY`      | pixel                        | Detector binning factor along the Y axis.                                                                                             |
| Camera                   |        | `CAMNUM`    |                              | Camera number.                                                                                                                        |
| Camera                   |        | `CAMNAME`   | string                       | Camera name or camera identifier.                                                                                                     |
| Camera                   |        | `CAMTEMP`   | deg C                        | Camera sensor temperature.                                                                                                            |
| Camera                   |        | `CAMCOOL`   | percent                      | Camera cooling power.                                                                                                                 |
| Camera                   |        | `CAMMODE`   |                              | Camera readout mode.                                                                                                                  |
| Camera                   |        | `CAMGAIN`   |                              | Camera gain setting.                                                                                                                  |
| Camera                   |        | `CAMOFFS`   | ADU                          | Camera offset level.                                                                                                                  |
| Pipeline                 |        | `LEVEL`     | string                       | Data product processing level.                                                                                                        |
| Pipeline                 |        | `SUBLEVEL`  | string                       | Processing sub-level of the data product.                                                                                             |
| Pipeline                 |        | `VERSION`   | string                       | Data product version.                                                                                                                 |
| Identification           |        | `ID_RAW`    | string                       | Unique identifier of the raw image.                                                                                                   |
| Identification           |        | `ID_DARK`   | string                       | Unique identifier of the dark calibration image.                                                                                      |
| Identification           |        | `ID_FLAT`   | string                       | Unique identifier of the flat-field calibration image.                                                                                |
| Identification           |        | `ID_PROC`   | string                       | Unique identifier of the processed image.                                                                                             |
| Identification           |        | `ID_COADD`  | string                       | Unique identifier of the coadded image.                                                                                               |
| Identification           |        | `ID_PROCF`  | string                       | ID of the first processed image in the visit coadd.                                                                                   |
| Identification           |        | `ID_PROCL`  | string                       | ID of the last processed image in the visit coadd.                                                                                    |
| Identification           |        | `CCDID`     |                              | CCD identifier.                                                                                                                       |
| Identification           |        | `SUBDIR`    | string                       | Subdirectory name associated with the exposure or visit.                                                                              |
| Identification           |        | `FIELDID`   | string                       | Field or target identifier.                                                                                                           |
| Identification           |        | `DIRDAY`    | day                          | Day component of the data directory date.                                                                                             |
| Identification           |        | `DIRMON`    | month                        | Month component of the data directory date.                                                                                           |
| Identification           |        | `DIRYEAR`   | yr                           | Year component of the data directory date.                                                                                            |
| Image region             |        | `CROPID`    |                              | Crop identifier.                                                                                                                      |
| Image region             |        | `LIGHTSEC`  | pixel                        | Section of the original image used as the light-sensitive image region.                                                               |
| Image region             |        | `OVERSCAN`  | pixel                        | Section of the original image corresponding to the overscan region.                                                                   |
| Image region             |        | `CCDSEC`    | pixel                        | Pixel section of the CCD represented in this image.                                                                                   |
| Image region             |        | `ORIGSEC`   | pixel                        | Pixel section in the original full-frame image corresponding to this image.                                                           |
| Image region             |        | `ORIGUSEC`  | pixel                        | Usable pixel section in the original full-frame image.                                                                                |
| Image region             |        | `UNIQSEC`   | pixel                        | Unique non-overlapping pixel section represented by this image.                                                                       |
| Calibration              |        | `BIAS_IM`   | string                       | Bias or dark calibration image used in processing.                                                                                    |
| Calibration              |        | `FLAT_IM`   | string                       | Flat-field calibration image used in processing.                                                                                      |
| Calibration              |        | `ORIGGAIN`  | e$^{-}$/ADU?                 | Original detector gain used before or during calibration. Exact units should be verified.                                             |
| Background               |        | `MEANBCK`   | ADU                          | Mean background level.                                                                                                                |
| Background               |        | `MEDBCK`    | ADU                          | Median background level.                                                                                                              |
| Background               |        | `STDBCK`    | ADU                          | Standard deviation of the background level.                                                                                           |
| Background               |        | `MINBCK`    | ADU                          | Minimum estimated background level.                                                                                                   |
| Background               |        | `MAXBCK`    | ADU                          | Maximum estimated background level.                                                                                                   |
| Variance                 |        | `MEANVAR`   | ADU$^2$                      | Mean variance estimate.                                                                                                               |
| Variance                 |        | `MEDVAR`    | ADU$^2$                      | Median variance estimate.                                                                                                             |
| Sources                  |        | `NSTARS`    |                              | Number of stars or stellar sources used/measured in the image.                                                                        |
| Sources                  |        | `N_STARS`   |                              | Number of stars measured or selected in the image.                                                                                    |
| Matched                  |        | `M_CHI2D`   |                              | Median or matched-catalogue chi-square diagnostic. Exact definition should be verified.                                               |
| Matched                  |        | `RP_MRMS`   | mag                          | Minimum RMS of relative photometry over all epochs in visit.                                                                          |
| Matched                  |        | `RP_MMRMS`  | mag                          | Magnitude of the minimum RMS of relative photometry over all epochs in visit.                                                         |
| Astrometry               |        | `AST_NSRC`  |                              | Number of astrometric sources.                                                                                                        |
| Astrometry               |        | `AST_ARMS`  | arcsec                       | Astrometric asymptotic RMS.                                                                                                           |
| Astrometry               |        | `AST_ERRM`  | arcsec                       | Astrometric error on the mean.                                                                                                        |
| WCS                      |        | `CTYPE1`    | string                       | WCS projection type for image axis 1.                                                                                                 |
| WCS                      |        | `CTYPE2`    | string                       | WCS projection type for image axis 2.                                                                                                 |
| WCS                      |        | `WCSAXES`   |                              | Number of WCS axes.                                                                                                                   |
| WCS                      |        | `RADESYS`   | string                       | Astrometric reference system.                                                                                                         |
| WCS                      |        | `LONPOLE`   | deg                          | Native longitude of the celestial pole.                                                                                               |
| WCS                      |        | `LATPOLE`   | deg                          | Native latitude of the celestial pole.                                                                                                |
| WCS                      |        | `CUNIT1`    | string                       | World-coordinate unit for axis 1.                                                                                                     |
| WCS                      |        | `CUNIT2`    | string                       | World-coordinate unit for axis 2.                                                                                                     |
| WCS                      |        | `CRPIX1`    | pixel                        | Reference pixel coordinate on image axis 1.                                                                                           |
| WCS                      |        | `CRPIX2`    | pixel                        | Reference pixel coordinate on image axis 2.                                                                                           |
| WCS                      |        | `CRVAL1`    | deg                          | World coordinate at the reference pixel for axis 1.                                                                                   |
| WCS                      |        | `CRVAL2`    | deg                          | World coordinate at the reference pixel for axis 2.                                                                                   |
| WCS                      |        | `CD%d_%d`   | deg pixel$^{-1}$             | Linear WCS transformation matrix element.                                                                                             |
| WCS                      |        | `PIXSCALE`  | arcsec pixel$^{-1}$          | Pixel scale.                                                                                                                          |
| WCS                      |        | `ROTAT`     | deg                          | Image rotation angle.                                                                                                                 |
| WCS distortion           |        | `PV%d_%d`   |                              | TPV astrometric distortion coefficient. The first index is the WCS axis and the second index is the TPV polynomial coefficient index. |
| Image corners            |        | `RA%d`      | deg                          | Right ascension of image corner `%d`.                                                                                                 |
| Image corners            |        | `DEC%d`     | deg                          | Declination of image corner `%d`.                                                                                                     |
| Image corners            |        | `RAU%d`     | deg                          | Right ascension of unique image-region corner `%d`.                                                                                   |
| Image corners            |        | `DECU%d`    | deg                          | Declination of unique image-region corner `%d`.                                                                                       |
| PSF info                 |        | `FWHM`      | arcsec                       | FWHM measured by the radial cumulative sum of the PSF flux crossing half the total flux, i.e., effective radius of half the energy.   |
| PSF info                 |        | `PSF_FITN`  |                              | Normalization of Gaussian fit, where the PSF is normalized to unity.                                                                  |
| PSF info                 |        | `PSF_FITA`  | arcsec                       | $\sigma$-width of the major axis of the best-fit Gaussian.                                                                            |
| PSF info                 |        | `PSF_FITB`  | arcsec                       | $\sigma$-width of the minor axis of the best-fit Gaussian.                                                                            |
| PSF info                 |        | `PSF_FITT`  | deg                          | Rotation angle of the best-fit 2D Gaussian measured counterclockwise from the X-axis.                                                 |
| PSF info                 |        | `PSF_NST`   |                              | Number of stars used for PSF estimation.                                                                                              |
| PSF info                 |        | `PSF_NPK`   |                              | Number of detected PSF peaks, or number of peaks used in PSF characterization.                                                        |
| PSF info                 |        | `PSF_PKR`   |                              | PSF peak-radius or peak-response diagnostic. Exact definition should be verified.                                                     |
| PSF info                 |        | `PSF_DPK`   | pixel                        | Characteristic distance or separation associated with PSF peaks. Exact definition should be verified.                                 |
| Pixels                   |        | `UPIX_PAR`  |                              | Packed or parameterized representation of unique-pixel information. Exact definition should be verified.                              |
| Pixels                   |        | `UPIX_LOW`  |                              | Lower bound or encoded value of the unique-pixel region. Exact definition should be verified.                                         |
| Pixels                   |        | `UPIX_HIG`  |                              | Upper bound or encoded value of the unique-pixel region. Exact definition should be verified.                                         |
| Shape diagnostics        |        | `MED_X2`    | pixel$^2$                    | Median second moment in the X direction.                                                                                              |
| Shape diagnostics        |        | `MED_Y2`    | pixel$^2$                    | Median second moment in the Y direction.                                                                                              |
| Shape diagnostics        |        | `MED_XY`    | pixel$^2$                    | Median cross second moment.                                                                                                           |
| Photometry               |        | `MAG_95Q`   | mag                          | 95th-percentile magnitude of selected sources.                                                                                        |
| Photometry               |        | `PH_ZP`     | mag                          | Photometric zero point.                                                                                                               |
| Photometry               |        | `PH_COL1`   | mag                          | First-order photometric color term.                                                                                                   |
| Photometry               |        | `PH_MEDC`   | mag                          | Median color of sources used for photometric calibration.                                                                             |
| Photometry               |        | `PH_RMS`    | mag                          | RMS scatter of the photometric calibration residuals.                                                                                 |
| Photometry               |        | `PH_NSRC`   |                              | Number of sources used for photometric calibration.                                                                                   |
| Photometry               |        | `PH_MAGSY`  | string                       | Magnitude system used for photometric calibration.                                                                                    |
| Photometry               |        | `LIMMAG`    | mag                          | Limiting magnitude.                                                                                                                   |
| Photometry               |        | `BACKMAG`   | mag arcsec$^{-2}$?           | Background surface brightness. Exact units should be verified.                                                                        |
| Photometry               |        | `PH_MAGT`   | string                       | Magnitude column or type used for photometric calibration.                                                                            |
| Photometry               |        | `PH_MAGTE`  | string                       | Magnitude-error column or type used for photometric calibration.                                                                      |
| Aperture correction      |        | `APCOR_A%d` | mag                          | Aperture-correction coefficient or fitted parameter `%d`.                                                                             |
| Aperture correction      |        | `APCOR_PS`  | mag                          | Aperture correction associated with the PSF magnitude or PSF-to-aperture offset.                                                      |
| Aperture correction      |        | `APCOR_N`   |                              | Number of sources used to estimate the aperture correction.                                                                           |
| Coaddition               |        | `NCOADD`    |                              | Number of coadded images.                                                                                                             |
| Coaddition               |        | `COADDOP`   | string                       | Coaddition method.                                                                                                                    |
| Coaddition               |        | `AVNCOADD`  |                              | Mean number of last-step coadded images per pixel.                                                                                    |
| Coaddition               |        | `MINCOADD`  |                              | Minimum number of last-step coadded images per pixel.                                                                                 |
| Moving object            |        | `GM_RATEX`  | arcsec s$^{-1}$?             | Global fitted motion rate along the X/image-axis direction. Exact units should be verified.                                           |
| Moving object            |        | `GM_STDX`   | arcsec?                      | Standard deviation or uncertainty of the fitted motion in the X/image-axis direction. Exact units should be verified.                 |
| Moving object            |        | `GM_RATEY`  | arcsec s$^{-1}$?             | Global fitted motion rate along the Y/image-axis direction. Exact units should be verified.                                           |
| Moving object            |        | `GM_STDY`   | arcsec?                      | Standard deviation or uncertainty of the fitted motion in the Y/image-axis direction. Exact units should be verified.                 |
| Photometric transmission |        | `PT_RMS`    | mag                          | RMS residual of the photometric-transmission fit.                                                                                     |
| Photometric transmission |        | `PT_ARMS`   | mag                          | Asymptotic RMS, or robust RMS, of the photometric-transmission fit. Exact definition should be verified.                              |
| Photometric transmission |        | `PT_CHI2`   |                              | Chi-square statistic of the photometric-transmission fit.                                                                             |
| Photometric transmission |        | `PT_DOF`    |                              | Degrees of freedom of the photometric-transmission fit.                                                                               |
| Photometric transmission |        | `PT_NCALI`  |                              | Number of calibrating sources used in the photometric-transmission fit.                                                               |
| Photometric transmission |        | `PT_SUCC`   | bool                         | Indicates whether the photometric-transmission fit succeeded.                                                                         |
| Photometric transmission |        | `PT_AREF`   | string                       | Reference atmosphere or atmospheric model used by the photometric-transmission fit.                                                   |
| Photometric transmission |        | `PT_SPEC`   | string                       | Reference spectral/catalogue source used by the photometric-transmission fit.                                                         |
| Photometric transmission |        | `PT_%d_N`   | string                       | Name of photometric-transmission model component `%d`.                                                                                |
| Photometric transmission |        | `PT_%d_V%d` |                              | Value of parameter `%d` for photometric-transmission model component `%d`.                                                            |
| Photometric transmission |        | `PT_%d_F%d` | bool/int                     | Fit flag for parameter `%d` of photometric-transmission model component `%d`.                                                         |


