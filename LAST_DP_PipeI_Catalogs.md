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
| `BACK_IM`        | $e^{-}$       | Background at the source position, measured from the background image.                                                                                                    |
| `VAR_IM`         | $(e^-)^2$     | Variance at the source position, measured from the variance image.                                                                                                        |
| `BACK_ANNULUS`   | $e^{-}$       | Local background around the source, estimated as the median pixel value in an annulus around the source.                                                                  |
| `STD_ANNULUS`    | $e^{-}$       | Standard deviation of the local background, measured from the pixels in an annulus around the source.                                                                     |
| `FLUX_APER_1`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 1, with radius 3 pix.                                                                     |
| `FLUX_APER_2`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 2, with radius 5 pix.                                                                     |
| `FLUX_APER_3`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 3, with radius 6 pix.                                                                     |
| `FLUX_APER_4`    | $e^{-}$       | Annulus-background-subtracted aperture flux of the source, measured in aperture 4, with radius 7 pix.                                                                     |
| `FLUXERR_APER_1` | —             | Relative error in the flux corresponding to `FLUX_APER_1`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `FLUXERR_APER_2` | —             | Relative error in the flux corresponding to `FLUX_APER_2`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `FLUXERR_APER_3` | —             | Relative error in the flux corresponding to `FLUX_APER_3`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `FLUXERR_APER_4` | —             | Relative error in the flux corresponding to `FLUX_APER_4`. Measured from $\sqrt{F + S^2}/F$, where $F$ is the source flux and $S$ is `STD_ANNULUS`.                       |
| `MAG_APER_1`     | mag           | Calibrated magnitude in aperture 1, with radius 3 pix. It uses the same zero point as `MAG_APER_3` (`AB_ZP`) plus the position-dependent aperture correction from aperture 3 to aperture 1 (header keywords `APC0_A1`, `APCX_A1`, `APCY_A1`, `APCXY_A1`). |
| `MAG_APER_2`     | mag           | Calibrated magnitude in aperture 2, with radius 5 pix. It uses the same zero point as `MAG_APER_3` (`AB_ZP`) plus the position-dependent aperture correction from aperture 3 to aperture 2 (header keywords `APC0_A2`, `APCX_A2`, `APCY_A2`, `APCXY_A2`). |
| `MAG_APER_3`     | mag           | Calibrated magnitude in aperture 3, with radius 6 pix. This is the reference aperture: the photometric zero point (`AB_ZP`) is fitted on it, and it has no aperture correction. |
| `MAG_APER_4`     | mag           | Calibrated magnitude in aperture 4, with radius 7 pix. It uses the same zero point as `MAG_APER_3` (`AB_ZP`) plus the position-dependent aperture correction from aperture 3 to aperture 4 (header keywords `APC0_A4`, `APCX_A4`, `APCY_A4`, `APCXY_A4`). |
| `MAGERR_APER_1`  | mag           | Photometric uncertainty of `MAG_APER_1`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `MAGERR_APER_2`  | mag           | Photometric uncertainty of `MAG_APER_2`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `MAGERR_APER_3`  | mag           | Photometric uncertainty of `MAG_APER_3`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `MAGERR_APER_4`  | mag           | Photometric uncertainty of `MAG_APER_4`, including source Poisson noise and background noise, but excluding calibration uncertainty.                                      |
| `FLUX_XYPEAK`    | $e^{-}$       | Flux-like matched-filter or detection statistic measured at the integer-pixel peak position `XPEAK`,`YPEAK`. Exact definition should be verified from the pipeline code.  |
| `FLAGS`          | —             | 32-bit mask propagated from the mask image (all pixels within 3 pix radius from the source position). See bitmask description in: [Image bit mask](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_BitMask) page.                                      |
| `X`              | pix           | PSF-fit X position of the source.                                                                                                                                         |
| `Y`              | pix           | PSF-fit Y position of the source.                                                                                                                                         |
| `XFULL`          | pix           | PSF-fit X position of the source as measured in the full image (after overscan removal, as calculated using `ORIGSEC` header keyword). |
| `YFULL`          | pix           | PSF-fit Y position of the source as measured in the full image (after overscan removal, as calculated using `ORIGSEC` header keyword). |
| `FLUX_PSF`       | $e^{-}$       | PSF-fit flux of the source.                                                                                                                                               |
| `MAG_PSF`        | mag           | Calibrated magnitude corresponding to the PSF-fit flux. For faint sources it is slightly too bright, by about $1.0857/\mathrm{SN}^2$ mag (0.04 mag at S/N 5, 0.01 mag at S/N 10); this is not corrected in the catalogs. See [PSF-fit flux bias (`poisson_bias_mag`)](#psf-fit-flux-bias-poisson_bias_mag) below. |
| `MAGERR_PSF`     | mag           | Photometric uncertainty of `MAG_PSF`, including PSF-fit flux uncertainty but excluding calibration uncertainty unless otherwise specified. For faint forced-photometry rows it is 10–20% too small; see [Forced photometry](#forced-photometry) below.                                |
| `PSF_CHI2DOF`    | —             | Reduced $\chi^2$ of the PSF fit, $\chi^2/\mathrm{dof}$. Expected to be $\approx 1$ only for faint sources; for bright sources it grows as $\mathrm{SN}^2$ because of the PSF-model systematic error. See [PSF-fit chi-square and the systematic-error floor](#psf-fit-chi-square-and-the-systematic-error-floor) below. |
| `SN`             | —             | Signal-to-noise ratio of the PSF fit.                                                                                                                                     |
| `MITER`          | —             | Number of the PSF-fitting iteration in which the source was found.                                                                                                        |
| `SN_ITER1`       | —             | S/N of the first-iteration matched-filter image (detection PSF, before any source was subtracted), taken as the maximum within 1 pix (3x3) of `XPEAK`,`YPEAK`. Equals `SN_2` for sources found in iteration 1 (`MITER`=1). For `MITER`>1, `SN_ITER1`/`SN` > 2 marks a likely residual of a subtracted galaxy. See [Residual detections around galaxies](#residual-detections-around-galaxies-sn_iter1) below. NaN for forced-photometry rows. |
| `RA`             | deg           | J2000.0 right ascension corresponding to the PSF-fit `X`,`Y` position of the source.                                                                                      |
| `Dec`            | deg           | J2000.0 declination corresponding to the PSF-fit `X`,`Y` position of the source.                                                                                          |
| `BP_RP`          | mag           | Visit catalogs only: Gaia DR3 BP−RP color of the nearest Gaia DR3 source within 1'' (`imProc.cat.addColor`). NaN when there is no Gaia match or the Gaia source has no color. |
| `MergedCatMask`  | —             | A bit mask indicating possible association of the source with external catalogs. Different bits correspond to different catalogs (See: [MergedCat bit mask table](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_MatchedCatBitMask)). |
| `DistMP`         | arcsec       | Distance of the source from the nearest known minor planet (NaN if no minor planet within 10'').                   |
| `AIRMASS`        | —             | Hardie airmass of the source.                                                                                                 |
| `UPIX_PAR`       | —             | Healpix unique-identifier of source (partition: NSide= $2^3$).                |
| `UPIX_LOW`       | —             | Healpix unique-identifier of source (low: NSide= $2^8$).                                               |
| `UPIX_HIG`       | —             | Healpix unique-identifier of source (high: NSide= $2^{16}$).                                               |
| `N_DET`          | —             | Visit catalogs only: the number of epoch images of the visit in which the source was detected, from the matched-sources catalog (match radius 1.5'', `imProc.cat.addNdet`). NaN if the source has no counterpart there. |
| `AB_ZP`          | mag           | Photometric zero point at the source position, for a flux in counts per second: `MAG_APER_3` = −2.5 log10(`FLUX_APER_3`/t) + `AB_ZP`, where t is the exposure time of a single frame (`EXPTIME`/`NCOADD`, 20 s). It is only an approximation of an AB zero point, made for a star of average color. See [AB_ZP: an approximate AB zero point for an average color](#ab_zp-an-approximate-ab-zero-point-for-an-average-color) below. |
| `FORCED` | logical  | A flag indicating if the source is a forced photometry source (true) or not (false). |
| `primary` | — | Crop-ownership flag: 1 if the source's exact PSF-fit `X`,`Y` position falls inside the crop's unique section (`UNIQSEC` header keyword), 0 if the source is a duplicate copy from an overlapping neighbouring crop. (See: the Overlap bit in the [Image bit mask](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_BitMask)). |


## Comments

### Forced photometry

The forced photometry is done (only on the epoch images) on a list of pre-defined positions.
By default, this list contains all the known white dwarfs (GAIA), quasars, CV, and about 200,000 transients from the TNS.
In order to avoid astrometric drifts due to source non-detection, the PSF fitting is limited to two position iterations of at most 0.1 pix in X and in Y each, followed by one more step of the same size, so the fitted position can move up to 0.3 pix in X and in Y (0.42 pix in total) from the initial astrometric position.
The initial astrometric position includes proper motion.
Forced photometry measurments are indicated by true in the `FORCED` column.

**The errors of faint forced measurements are too small.** At faint or empty positions the fit almost always moves the position by the full allowed amount (0.42 pix), toward a nearby noise peak. As a result, the scatter of `FLUX_PSF` for faint forced-photometry rows is 10–20% larger than `FLUXERR_PSF`, and `MAGERR_PSF` is too small by the same factor. At empty positions the flux is also pulled toward the noise peak. Bright stars are not affected. Measured at empty positions: scatter / reported error 1.21 on a synthetic image (1.08 with the position fixed) and 1.53 on a LAST coadd (1.29 with the position fixed; the rest is the correlated noise of the coadd, [#1430](https://github.com/EranOfek/AstroPack/issues/1430)). The behaviour is kept on purpose, since real shifts of this size occur in rare cases ([#1518](https://github.com/EranOfek/AstroPack/issues/1518)).
 
### Overlap de-duplication (`primary`)

Image crops overlap, so a source near a partition line appears in the catalogs of 2–4 crops. The `Overlap` FLAGS bit marks the full overlap region in *all* the crops covering it (issue #1180). The `primary` column records the ownership (`primary`=1 in the crop whose unique
section contains its exact X,Y). Use `primary`=1 for de-duplication; use the `Overlap` bit only to know that a source lies in a multi-crop region. Catalogs produced before issue #1180 have no `primary` column; there, the older asymmetric `Overlap` semantics applies (the bit itself selects the duplicates).

### PSF-fit chi-square and the systematic-error floor

`PSF_CHI2DOF` is close to 1 only for faint sources. For bright ones it grows roughly as $\mathrm{SN}^2$, reaching $10^2-10^4$ once `MAGERR_PSF` drops below about 0.01 mag (issue [#1271](https://github.com/EranOfek/AstroPack/issues/1271)). This is not a fit failure: it is the systematic error of the PSF model becoming visible once the photon noise falls below it.

The PSF-fit flux is the least-squares amplitude of the PSF. Write the fractional error of the PSF model as $\delta$, and split it in the noise-weighted inner product $\langle a,b\rangle=\sum_i a_i b_i/V_i$ into a part parallel to the PSF and a part orthogonal to it, $\delta=\delta_\parallel+\delta_\perp$. The fit absorbs $\delta_\parallel$ into `FLUX_PSF`, where it biases the flux but contributes nothing to $\chi^2$; a pure flux-scale error - scintillation, zero-point error - therefore does **not** inflate `PSF_CHI2DOF`. The post-fit residual is $F\delta_\perp$, so

$$\chi^2_{\rm sys} = F^2\langle\delta_\perp,\delta_\perp\rangle = \epsilon^2 F^2 \langle P,P\rangle = \epsilon^2\frac{F^2}{\sigma_F^2} = \left(\epsilon\,\mathrm{SN}\right)^2 ,
\qquad
\epsilon^2 \equiv \frac{\langle\delta_\perp,\delta_\perp\rangle}{\langle P,P\rangle} ,$$

where the third equality uses $\sigma_F^{-2}=\langle P,P\rangle=\sum_i P_i^2/V_i$, the PSF-fit flux variance. So $\epsilon$ is the noise-weighted rms of the PSF **shape** error orthogonal to the PSF, in units of the PSF's own noise-weighted norm, and the reduced $\chi^2$ expected for a **correctly fitted** source is

$$\left\langle \frac{\chi^2}{\mathrm{dof}} \right\rangle \simeq 1 + \frac{\left(\epsilon\,\mathrm{SN}\right)^2}{\mathrm{dof}} .$$

`SN` is the catalog column. dof is the number of pixels inside the PSF-fit radius minus 3 (the fit solves for a flux and two positions); with the pipeline default `FitRadius` = 3 pix the pixel count is 25-29 depending on the sub-pixel centroid, and the measured value is $\mathrm{dof}\simeq 25$ (see below).

#### How to use it

Write the value of the `PSF_CHI2DOF` column as $(\chi^2/\mathrm{dof})_{\rm cat}$. The quantity that is $\approx 1$ for a good fit at *any* brightness is

$$\left(\frac{\chi^2}{\mathrm{dof}}\right)_{\rm corrected} = \frac{\left(\chi^2/\mathrm{dof}\right)_{\rm cat}}{1+\left(\epsilon\,\mathrm{SN}\right)^2/\mathrm{dof}} ,$$

equivalently: reject a source as a bad PSF fit when

$$\left(\frac{\chi^2}{\mathrm{dof}}\right)_{\rm cat} > T\left[1+\frac{\left(\epsilon\,\mathrm{SN}\right)^2}{\mathrm{dof}}\right]$$

rather than comparing `PSF_CHI2DOF` with a constant threshold $T$. With the values measured below, a fixed cut of `PSF_CHI2DOF` < 3 already rejects more than half of all sources above $\mathrm{SN}\approx 110$ and essentially all of them above $\mathrm{SN}\approx 200$, however good their PSF fit is.

$\epsilon$ can be re-measured on any data set as

$$\epsilon = \left[\mathrm{median}\left(\frac{\left[\left(\chi^2/\mathrm{dof}\right)_{\rm cat}-1\right]\mathrm{dof}}{\mathrm{SN}^2}\right)\right]^{1/2}$$

over unflagged sources with high `SN`. dof itself can be checked from the faint end, where $\chi^2/\mathrm{dof}$ has unit mean and variance $2/\mathrm{dof}$.

#### Measured values

On one LAST visit (`LAST.01.08.03`, 2023-06-16, field 346+79, 20 epochs $\times$ 20 s, 24 crops, 300,492 unflagged primary sources with $4<\mathrm{SN}<830$):

| quantity | value |
| :-- | :-- |
| $\epsilon$ | 0.073 |
| dof, from the faint-end scatter $2/\mathrm{var}(\chi^2/\mathrm{dof})$ | 24.6 |
| $\mathrm{d}\log(\chi^2/\mathrm{dof}-1)/\mathrm{d}\log \mathrm{SN}$ | 2.12 (2 expected) |
| $\epsilon$ per crop | 0.063 - 0.088 (median 0.073, scatter 10%) |

With these values the model reproduces the median `PSF_CHI2DOF` over the whole range $4<\mathrm{SN}<830$:

<img src="https://raw.githubusercontent.com/EranOfek/AstroPack/dev1/wiki_images/issue1271_chi2dof.png" alt="PSF_CHI2DOF systematic floor" width="900">

#### Relation to the photometric-calibration rms

It is tempting to identify $\epsilon$ with the rms of the photometric calibration (`PT_RMS`, `PT_ARMS`, `PH_RMS` - see the [header](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_Header) page), converted from mag to a fractional flux error by $\epsilon=\ln(10)/2.5\times\mathrm{rms}\simeq 0.921\,\mathrm{rms}$. **This does not work quantitatively.** On the visit above the measured $\epsilon=0.073$ is 5.5 times $0.921\times$`PT_RMS` and 19 times $0.921\times$`PT_ARMS`; and across the 24 crops of the visit, where `PT_RMS` varies by 19% (0.0101 - 0.0225 mag), $\epsilon$ varies by only 10% and shows no correlation with it ($r=+0.04$, $p=0.85$; Spearman $\rho=-0.14$, $p=0.52$) - panel (c) above.

This is what the decomposition above predicts: the calibration rms is dominated by flux-scale errors, which the PSF fit absorbs, while $\epsilon$ measures PSF shape error. Treat $\epsilon$ as a quantity to be measured, not as a rescaled `PT_RMS`.

**Caveats.** The numbers above come from a single visit, on one field, with one PSF model; the crop-to-crop test constrains only the within-visit behaviour, and whether $\epsilon$ tracks the calibration rms *between* visits, nights or seeing conditions has not been tested. $\epsilon$ also rises slowly with `SN` (hence the fitted slope of 2.12 rather than 2), so a single $\epsilon$ reproduces the median $\chi^2/\mathrm{dof}$ to about 30% over two decades in `SN`. Finally, this is a relation for the *median* source: individual sources scatter around it, which is exactly what makes the corrected statistic useful for finding genuinely bad fits.

### PSF-fit flux bias (`poisson_bias_mag`)

The PSF fit also fits the source position, and the position that fits best also gives the flux a small upward push. To first order the flux is too high by $\sigma_F^2/F$, where $\sigma_F$ is the flux error, so `MAG_PSF` is too bright by

$$\Delta m = 1.0857\,(\sigma_F/F)^2 = 1.0857/\mathrm{SN}^2 ,$$

since `SN` is the PSF-fit flux divided by its error. This is about 0.04 mag at S/N 5, 0.01 mag at S/N 10 and below 0.003 mag above S/N 20. A simulation with the pipeline's fitter reproduces this; with the position held fixed the bias is zero (issue [#1407](https://github.com/EranOfek/AstroPack/issues/1407)). The fit weights themselves add no bias: the noise model comes from the fitted PSF, not from the measured pixel values.

The catalog values are not corrected. The v1 database source tables carry the column `poisson_bias_mag` $=1.0857/\mathrm{SN}^2$ (NaN for $\mathrm{SN}\le 0$), computed at ingestion for every source (discussion [#1411](https://github.com/EranOfek/AstroPack/discussions/1411)); the corrected magnitude is `MAG_PSF` + `poisson_bias_mag`. The same can be computed from the catalog columns. At S/N below about 5 the estimate is itself noisy, and it is up to the user whether to apply it.

An error in the background has an effect of the same size: with a sky of 400 $e^-$/pix, a background over-subtracted by only 1 $e^-$/pix (0.25%) makes faint PSF fluxes about 4% too low at S/N 5 and 2% at S/N 10.

### AB_ZP: an approximate AB zero point for an average color

`AB_ZP` is not the zero point of the AB system. It is computed from the transmission
(atmosphere and instrument) fitted to each image, with Gaia DR3 spectra as calibrators. The
calibration integrates a reference spectrum through that transmission
([Photometric calibration](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PhotometricCalibration#2-the-physical-model)).

- **Reference spectrum.** The reference spectrum is not the flat F_ν spectrum of the AB
  system. It is the power law F_ν = 3631 Jy · (λ / 5500 Å)^α with α = 1.642 (header
  keywords `PT_REFSL`, `PT_REFPV`). This is the slope of a star with Gaia BP−RP = 1.0
  (`PT_REFC`), the median color of a typical LAST field.
- **Average color.** A source with this spectrum gets `MAG_APER_3` equal to
  −2.5 log10(F_ν(5500 Å) / 3631 Jy). For a star of any other color, the magnitude is
  wrong by an amount that grows with the difference in color and with airmass. The
  catalog magnitudes are not corrected for this. The per-image correction is described in
  [Correcting a magnitude for star color](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PhotometricCalibration#4-correcting-a-magnitude-for-star-color).
- **AB offset.** The zero point for a flat F_ν spectrum is `AB_ZP` − `PT_DZPAB`.
  `PT_DZPAB`, about 0.03 mag, is the difference at the image center.
- **Position dependence.** `AB_ZP` varies across the image by the fitted position-dependent
  term (the pipeline does not use a per-source airmass).
- **Relation to `PT_ZP`.** `AB_ZP` is for 1 count per second. The header `PT_ZP` is for
  1 count over the full exposure and is evaluated at the image center, so
  `PT_ZP` = `AB_ZP`(center) + 2.5 log10(t), with t = 20 s, i.e. 3.25 mag larger.

### Artifacts

The source catalog may include artifacts of many kinds. Here are some ways to check the source quality.

### Cosmic rays and bad pixels

Cosmic rays and bad pixels are removed from the source catalog. However, their positions is marked in the Mask image as `CR_DeltaHT`.

#### Bogus sources near bright sources

In some cases, bogus sources are found near bright sources. This is due to the fact that the PSF wings are not measured well and the PSF is tapered by a cosine bell. A simple way to detect such cases is by:

`STD_ANNULUS` ^2 / `VAR_IM` ^2 > 10^6

#### Residual detections around galaxies (`SN_ITER1`)

Sources are extracted in several iterations of decreasing S/N threshold (`MITER`). After each iteration the found sources are fitted with the PSF and subtracted. A PSF fit to an extended source, e.g. a galaxy, leaves a ring of residual light, and the next iteration detects bumps in it. A galaxy can therefore appear in the catalog together with several spurious neighbours about 5 pix from its centre (issue [#1113](https://github.com/EranOfek/AstroPack/issues/1113)).

`SN_ITER1` is the S/N the *original* image had at the source position in the first iteration, before anything was subtracted. It is not the source's own S/N:
- for an isolated source found in a later iteration, `SN_ITER1` $\approx$ `SN`;
- for a residual on the body of a subtracted galaxy, the original image there is dominated by the galaxy, so `SN_ITER1` is much larger than `SN`.

`SN_ITER1` alone does not identify residuals. Use the ratio, **for `MITER`>1 only**:

`MITER` > 1 & `SN_ITER1` / `SN` > 2  $\Rightarrow$  likely residual of a subtracted extended source.

Do not apply the ratio to `MITER`=1: for bright stars `SN` includes the source Poisson noise, so their ratio is above 1.

Measured on 24 crops of each of two visits (LAST.01.10.02 2025-06-09, LAST.01.03.01 2025-03-01), with DECaLS DR10 as truth, this cut removes about 70% of the spurious detections within 16 pix of 2MASS-XSC galaxies. It keeps 88-94% of the real sources near galaxies, 96-97% of the real companions of bright stars, and practically all real later-iteration sources elsewhere. A cut at 1.5 removes more residuals but costs 3-12% of the real sources in every group. The ratio does not address the bogus sources around bright stars described above; it catches only 14-27% of those.

Caveats: the 3x3 maximum takes the pixel towards a brighter neighbour on a slope; this bias is what makes the ratio work (a single-pixel value removes only about a quarter of the residuals at the same cut). The first-iteration variance does not yet include the bright-star halo that is added to the variance after iteration 1, so near bright stars the ratio is slightly inflated. Catalogs produced before 2026-09-25 have no `SN_ITER1` column.




