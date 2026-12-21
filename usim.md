This function can be employed to simulate an image obtained with one of the four ULTRASAT tiles 
exposed to a number of emission sources in its field of view. 
The primary outputs are an AstroImage object containing the injected source catalog and a FITS image file, 
as well as ds9-style region files containing positions of all the modeled sky sources and a FITS table with [the source catalog](#the-source-catalog): 
source positions, magnitudes, spectra, count rates and electrons in the image.

## Possible inputs

* the tile name (A, B, C, D), def. to B 
* a source catalog ([X, Y] or [RA Dec]): 
  * an AstroCatalog object OR
  * an XY source table OR 
  * the number of sources N to be randomly distributed in the tile FOV (def. to 10)
* source magnitudes: an array mag (or 1 mag for all, def. to 20) and the filter for which the magnitudes are set (def. to ULTRASAT); 
  the ULTRASAT filter family may not be mixed with other families in one call
* galactic extinction in the field as E(B-V), one value for all the sources or one per source
* source spectra: 
  * an array of AstSpec/AstroSpec objects (a single object is used for all the sources) or 
  * an array of spectral parameters (‘BB’ + temp. or ‘PL’ + index) different or same for all the sources or 
  * Teff and log(g) of Pickles or Phoenix stellar models or
  * an array of N source spectra as N table columns [+ wavelength grid in the last N+1 column if the grid differs from the 2000:1:11000 A grid] 
* the desired PSF resolution (1/47.5, 1/10, ⅕, ½, 1 of the ULTRASAT pixel) (def. to ⅕) 
* the PSF rotation angle: one for all the sources or one per source ('RotAng', def. to 0 deg) and the spacecraft jitter 
  ('Jitter', def. off; amplitudes 'JitterPar' for a 300 s exposure, scaled as the square root of the exposure)
* the number of exposures in a set (def. to 3) and the exposure length (def. to 300 s)
* the aim point position in RA, DEC and the detector rotation angle (def. to 0 deg) 
* the observation time ('DateObs', def. to '2026-07-01T00:00:00') and the random number seed ('Seed', def. to none) 
* the background, noise and detector parameters (see below)
* extended objects (Sersic, Gaussian, flat or user-given profiles) instead of a point-source catalog ('ExtProfileType' and 
  the other 'Ext...' arguments)
* the output directory (def. to current) and output filename template (def. to 'SimImage')
* 'Verbosity': 0 (def.) runs silently, 1 reports the progress and timing

## Background, noise and detector effects

The background components are given as rates in e-/pix/s; the defaults are the estimates used so far.

| Argument | Default | Meaning |
|---|---|---|
| `Zodi` | 0.09 | zodiacal light (27 e-/pix in 300 s); `'model'` computes it for the pointing and `DateObs` with **ultrasat.zodiac_bck**, one value per tile |
| `Cherenkov` | 0.05 | Cherenkov background |
| `Stray` | 0.04 | stray light |
| `DarkCurrent` | 0.04 | dark current |
| `ReadNoise` | sqrt(6) | read-out noise [e-/pix] in one frame, zero-mean |
| `CrossTalk` | 2 | cross-talk noise variance [e-^2/pix] in one frame, zero-mean |
| `FlatMatrix` | [] | a 4738 x 4738 flat field in the image orientation; it scales the photon counts (sources, zodiacal, Cherenkov and stray light) before the noise |
| `Vignetting` | 'ELOP' | the 2-D map of the obscured part of the aperture (ELOP, 2022). Sources get the map instead of the radial obscuration already in the throughput (a 0-4% change); the zodiacal, Cherenkov and stray light get the map divided by its tile mean (a 10-14% drop from the aimpoint corner to the far corner). Needs `ObscurationMapELOP.mat` in `~/matlab/data/ULTRASAT/` (a copy is in `/mnt/euclid/matlab_data/ULTRASAT/`); without it usim stops with an error. `'none'` turns the vignetting off |
| `LowCountNonLin` | 'none' | the low-count detector non-linearity, e.g. `@ultrasat.lowCountNonLin` with its parameter in `LowCountNonLinPar` |
| `AddCRStreaks` | false | cosmic-ray hits (a crude placeholder model) |

`NoiseZody`, `NoiseCher`, `NoiseStray`, `NoiseDark` and `NoiseCross` switch the components on and off, and `NoisePoisson = false` 
gives the expected counts without noise. Each pixel gets Poisson noise below 100 expected electrons (`PoissonThreshold`) and 
Gaussian noise above it. The low-count non-linearity is applied to the noisy image of each frame, after the cosmic rays and 
before the full-well cut and the conversion to ADU.

## Outputs

* an AstroImage object: the image, its expected variance (the Var layer: sources, background, read-out and cross-talk noise), 
  the mean background, the source catalog, and a header with the background and detector parameters used 
  (ZODIRATE, CHERRATE, STRAYRAT, DARKRATE, RDNOISE, XTALKVAR, NONLIN, NONLINPA, SIMSEED, ...)
* an AstroPSF object with the PSF of every source, in the image orientation, with the source number as the dimension 'Source': 
  `AP.getPSF('PsfArgs', {'Source', k})` gives the PSF of source k (also attached to the image as `PSFData`)
* an image in ADU, for a single exposure (`Exposure(1) = 1`), by default in the format of the camera: the 14-bit value 
  loses its lowest bit, so the values go in steps of 2 ADU (even numbers from 0 to 16382), and each pixel is read with the low gain 
  where its high-gain value, with the bias, reaches `GainThresh` (def. to 14000 ADU, about 11,500 e-). The form of the output is set by `ADUOutput`:

| `ADUOutput` | ADU files | ADU volume per tile |
|---|---|---|
| `'production'` (default) | `_ADU.fits`: the ADU values, and in the extension `CHANNEL` an 8-bit map of the gain used (0 = high, 1 = low gain) | 67 MB |
| `'threshold'` | `_ADU.fits`: the same as one image of 14-bit words, the gain flag in the lowest bit (1 = low gain) | 45 MB |
| `'raw'` | `_ADU_HI.fits` and `_ADU_LO.fits`: every pixel read with the high gain and with the low gain, each file with its extension `CHANNEL` | 134 MB |

  The header keyword `GCHANNEL` says which gain a file holds (HIGH, LOW or THRESHOLD), `GTHRESH` is the threshold and `ADUFMT` the 
  format of the values. The returned ADU array has two planes for `'production'` ([ADU GainMap]) and `'raw'` ([HI LO]).

  Images made before 20 Dec 2026 have another format (3 decimal digits and an exponent, the gain flag in the top bit, 
  the low gain above 16,000 e-) and no keyword `ADUFMT`. It is still available: `'ADUFormat', 'decimal', 'ADUOutput', 'threshold'` gives 
  the former default output. In this format `'production'` writes the gain map to a separate file, `_GAIN.fits`.

  With `'ADUElectrons', true` the ADU image is also converted back to electrons and saved as a separate image, `_ADU_E.fits` (90 MB; 
  for `'raw'` two images, `_ADU_HI_E.fits` and `_ADU_LO_E.fits`); it is also the fourth output of the function. This is the electron image 
  one gets from the camera: unlike the main image, it has the steps of the ADU values (1.7 e- in the high and 27 e- in the low gain) and 
  the read noise of the low gain (about 27 e-). The bias is not subtracted: by the header keywords it is `BIASHI/GAINHI` (336 e-) in the 
  high gain pixels and `BIASLO/GAINLO` (5,578 e-) in the low gain ones. It needs a single exposure.

  With `'SaveImage', false` the main image in electrons, `<OutName>_tile<Tile>.fits`, is not written (it is still returned by the function).

  To convert an ADU image back to electrons separately use **ultrasat.ADU2e**; the format must be given, `'camera'` or `'decimal'` (see the examples).
* files (with `OutType` 'all' or 'FITS'): `<OutName>_tile<Tile>.fits` (90 MB), the ADU file(s) above, the source catalog
  `_Catalog.fits` (0.1 MB per 1000 sources) and `.reg`. The text catalog `_InCat.txt` is written only with `'SaveTextCat', true`.
  The columns of `_Catalog.fits` are described [below](#the-source-catalog).

## The source catalog

`<OutName>_tile<Tile>_Catalog.fits` lists the simulated sources and the background of the image. It is written by default together with 
the image; `'SaveCatalog', false` turns it off. The first HDU has no data, only the header of the image. The two tables are in the 
extensions `SOURCES` (HDU 2) and `BACKGROUND` (HDU 3). All the columns are numbers; the names of the filters, spectra and background 
components are in the header of the table. To read them:

```matlab
[Src, Head] = FITS.readTable1('SimImage_tileB_Catalog.fits');               % SOURCES and its header
Back        = FITS.readTable1('SimImage_tileB_Catalog.fits', 'HDUnum', 3);  % BACKGROUND
```

The numbers of electrons are the expected values for the whole exposure (all the frames together), before the noise, the cosmic rays, 
the low-count non-linearity and the cut at the full well.

### SOURCES: one row per source

Sources outside the tile, or without a valid flux, are not in the table: use `InRow` to match the rows to the input lists.

The examples are the row of a Sun-like star of Gaia G = 16 mag in a single 300 s exposure (`FILT1` = 'GAIA/G', `SPECTYPE` = 'PICKLES'), made with

```matlab
ultrasat.usim('Cat', [1500 2500], 'Mag', 16, 'FiltFam', 'GAIA', 'Filt', 'G', 'Ebv', 0.05, ...
              'SpecType', 'Pickles', 'Spec', [5800 4.4], 'Exposure', [1 300]);
```

| Column | Unit | Example | Explanation |
|---|---|---|---|
| `InRow` | | 1 | the row of the source in the input lists (`Cat`, `Mag`, `Spec`, ...) |
| `RA`, `Dec` | deg | 219.4548, 56.6650 | sky position |
| `X`, `Y` | pix | 1500, 2500 | position on the tile: X is the column and Y the row of the image, the center of the first pixel is (1, 1) |
| `FieldRad` | deg | 4.407 | distance from the inner corner of the tile (the telescope axis) |
| `InMag` | mag | 16 | the input magnitude, before extinction; an input NaN is replaced by 100 (practically no flux) |
| `FiltNum` | | 1 | the filter of `InMag`: number n means the name in the header keyword `FILTn`, e.g. `GAIA/G`. For `ULTRASAT` it is the filter of the zone `FiltZone` |
| `Ebv` | mag | 0.05 | E(B-V) applied to the source |
| `SpecNum` | | 0 | the spectrum: number n means the name in the header keyword `SPECn`. If there are no such keywords, it is the number of the input spectrum. 0 for the models described by `SpecPar1`, `SpecPar2` |
| `SpecPar1` | | 5800 | the temperature [K] for the blackbody, Pickles and Phoenix spectra, the index for a power law; NaN for other spectra |
| `SpecPar2` | | 4.4 | log(g) for the Pickles and Phoenix spectra; NaN for other spectra |
| `MagU` | mag | 20.63 | the ULTRASAT AB magnitude, with extinction, in the filter of the zone `FiltZone`; NaN with `'CalculateULTRASATMag', false` |
| `FiltZone` | | 12 | the number of the radial zone (1-25, from the telescope axis to 10 deg) of the ULTRASAT filter |
| `CountRate` | e-/s | 1.486 | the count rate of the whole source, with extinction and the throughput at its field radius, before the flat field and the 2-D vignetting |
| `Electrons` | e- | 448.6 | **the expected total number of electrons from the source in the image**: `CountRate` x exposure, with the flat field and the 2-D vignetting, only the part that falls on the tile |
| `TileFrac` | | 1 | the share of the source image (its PSF, or the profile of an extended object) that falls on the tile: 1 unless it is cut by the edge |
| `Back` | e-/pix | 67.09 | the expected background in the pixel of the source |
| `SNR` | | 13.4 | the estimated S/N; NaN with `'CalculateCrudeSNR', false`. The default method is the best circular aperture, with the noise of the source, the mean background of the tile (not `Back`), the read-out and the cross-talk. It does not include the flat field, the 2-D vignetting and the cut by the tile edge |
| `PSF_DX`, `PSF_DY` | pix | 0, 0 | the offset of the PSF center from the center of its stamp, corrected at the injection; 0 for `'PSFCenter', 'none'` (default) |
| `PSF_UNC` | | 0 | the share of the source counts that comes from uncertain laboratory PSFs (large field radius, red light); NaN if the PSF library has no such information |
| `PSF_FLAG` | | 0 | 0: good PSF; 1: uncertain; 2: folded at the edge of the laboratory image; 3: both. Set where the share is above `PSFUncertainLevel` (def. to 0.01) |

Header keywords of this table: `EXPTIME` (total exposure [s]), `NEXP` (number of exposures), `SPECTYPE` (kind of the input spectra: BB, PL, 
PICKLES, PHOENIX, TAB or AstroSpec), `SNRMETH` (the S/N method), `FILTn`, `SPECn`, and `EXTPROF` (the profile) for extended objects.

### BACKGROUND: one row per component

The rows are: 1 zodiacal light, 2 Cherenkov, 3 stray light, 4 dark current, 5 read-out noise, 6 cross-talk noise, 7 total 
(the names are also in the header keywords `COMP1` ... `COMP7`). The examples are the row of the zodiacal light 
in the same image.

| Column | Unit | Example | Explanation |
|---|---|---|---|
| `Component` | | 1 | the number of the component |
| `Rate` | e-/pix/s | 0.09 | the input rate (the mean, if a map is given); NaN for the read-out and cross-talk noise |
| `Mean`, `Min`, `Max` | e-/pix | 27, 25.05, 28.59 | the expected level in the image: the mean of the tile, the lowest and the highest pixel; 0 for the read-out and cross-talk noise |
| `Variance` | e-^2/pix | 27 | the noise variance, the mean of the tile |

For example, the default background of a single 300 s exposure has the mean 27 + 15 + 12 + 12 = 66 e-/pix and the variance 66 + 6 + 2 = 74 e-^2/pix.

### Notes

* With `AddSrcImage` the catalog lists only the sources of this run. The keyword `ADDSRCAT` in the first HDU names the catalog of the added 
  source image, which a run with `SaveSrcImage` writes for any `OutType`.
* The output AstroImage object holds a shorter catalog (`SimImage.CatData`) with the columns `X`, `Y`, `Counts/s` (= `CountRate`), `InMAG`, 
  `MagU`, `SNR`, `RA`, `Dec`, `PSF_DX`, `PSF_DY`, `PSF_UNC` and `PSF_FLAG`.
* The optional text file `_InCat.txt` (`'SaveTextCat', true`) has the first eight of these columns.

## Examples

```matlab
% Make an ULTRASAT tile 'B' image of 10 sources randomly distributed in the tile FOV, 
% all with the same default ULTRASAT magnitude and BB spectrum of 5800 K, for 3 standard exposures of 300 seconds each,
% with source PSFs calculated at the scale of 1/5 pixel:
SimImage = ultrasat.usim('Cat', 10); 
% Make an ULTRASAT tile 'A' image of sources with pixel coordinates from the catalog Cat,
% of ULTRASAT magnitudes listed in the vector Mag and spectra 
% given by the vector of AstroSpec objects Spec, for 10 standard exposures of 300 seconds each, 
% with source PSFs calculated at the scale of 1/2 pixel.
SimImage = ultrasat.usim('Cat', Cat, 'Mag', Mag, 'Spec', Spec, 'Tile', 'A', 'Exposure', [10 300], 'ImRes', 2);
% Make an ULTRASAT tile 'B' image of sources with sky coordinates from the catalog Cat, with the telescope aimpoint at RA, Dec = 210, 52 
% and rotate it by 40 deg counterclockwise. Start the output file names with 'skysim':
SimImage = ultrasat.usim('Cat', Cat, 'SkyCat', true, 'RA0', 210, 'Dec0', 52, 'PlaneRotation', 40, 'OutName', 'skysim');
% Make an ULTRASAT tile 'B' image of sources with sky coordinates from the catalog Cat, 
% and dereddened SDSS g magnitudes given by a vector Mag, account for extinction of E(B-V) = 0.1, 
% with the telescope aimpoint at RA, Dec = 210, 52:
SimImage = ultrasat.usim('Cat', Cat, 'SkyCat', true, 'RA0', 210, 'Dec0', 52, 'Mag', Mag, 'Ebv', 0.1, 'FiltFam', 'SDSS', 'Filt', 'g');
% A single 300 s exposure with the zodiacal light computed for the pointing and date, the low-count non-linearity
% with a charge deficit of 15 e-, and a fixed random seed (the run can be repeated exactly):
[SimImage, AP, ImADU] = ultrasat.usim('Cat', Cat, 'SkyCat', true, 'RA0', 210, 'Dec0', 52, 'Exposure', [1 300], ...
                                      'Zodi', 'model', 'DateObs', '2026-12-15T22:00:00', ...
                                      'LowCountNonLin', @ultrasat.lowCountNonLin, 'LowCountNonLinPar', 15, 'Seed', 1);
% A single exposure, with the ADU image also converted back to electrons (SimImage_tileB_ADU_E.fits):
[SimImage, AP, ImADU, ImElectrons] = ultrasat.usim('Cat', 10, 'Exposure', [1 300], 'ADUElectrons', true);
% Read the ADU image and the gain map of a simulated exposure and convert them to electrons:
ADU     = FITS.read1('SimImage_tileB_ADU.fits');
GainMap = FITS.read1('SimImage_tileB_ADU.fits', 2);
[~, Counts] = ultrasat.ADU2e(ADU, 'Format', 'camera', 'GainMask', GainMap, 'Bias', [398.75 412.80]);
% Read the source catalog and the background table of a simulated image:
Src  = FITS.readTable1('SimImage_tileB_Catalog.fits');
Back = FITS.readTable1('SimImage_tileB_Catalog.fits', 'HDUnum', 3);
% A single extended Sersic-profile object with a 10000 K blackbody spectrum:
SimImage = ultrasat.usim('ExtProfileType', 'sersic', 'ExtProfilePar', [70 4 1], 'ExtAxisRatio', 1, ...
                         'ExtSizeRA', 370, 'ExtSizeDec', 370, 'ExtOversampling', 1, ...
                         'ExtRA0', 221.787891, 'ExtDec0', 56.361518, 'ExtMag', 13, ...
                         'ExtSpecType', 'BB', 'ExtSpec', 10000, 'Tile', 'B', 'Exposure', [1 300]);
```

## Simulating a real field from Gaia DR3

**ultrasat.simulateGaiaField** takes the Gaia DR3 stars in a tile, assigns each star a Pickles template from its
Gaia color, magnitude and parallax, and calls **ultrasat.usim** with these spectra. The luminosity class is read from
PARSEC isochrones, which have to be installed once:

```matlab
I = Installer;
I.install('PARSEC');   % 28 MB, into <data dir>/stars/PARSEC
```

```matlab
% Tile 'B' of the Kepler field, stars with predicted ULTRASAT magnitude up to 17:
[SimImage, Src] = ultrasat.simulateGaiaField('Tile', 'B', 'MaxU', 17);
```
