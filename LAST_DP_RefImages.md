# LAST reference images

A reference image is a deep stack of many LAST visit coadds of one patch of sky, used as the template for image subtraction.
The references are built by `pipeline.last.reference.buildRefImages` on a fixed sky grid; each reference comes with a mask,
a PSF and a source catalog. This page describes the products of the present code (`main`); the reference set now used on
the observatory machines (`references/v5`) was made earlier, on the observing fields and cameras rather than on this grid.

## Sky grid

The grid is the table `LAST_RefIm_Grid` in `LAST_RefIm_Grid_v3.mat` (made by `pipeline.last.reference.buildRefGrid`,
issue #1045). It has 249,760 reference images, of which 248,506 are used (`use` = true; the others are redundant images near
the poles).

* Each reference image is 1716 x 1716 pixels at 1.25 arcsec/pixel (about 0.6 x 0.6 deg).
* There are 7 x 5 reference images per telescope footprint of each field of the LAST field grid; neighbouring images
  overlap by at least 410 pixels.
* The images are North-up, except near the poles, where they are aligned to the mount frame (rotation in the column
  `PA`).
* Columns: `REFID` (row number, the reference identifier), `OBJECT` (name from the centre, `RefRRR.RRR+DD.DDD`),
  `FIELDID` (the LAST field the image belongs to), `telescope`, `offset`, `RA`, `Dec`, the corners `RA1`-`RA4`,
  `Dec1`-`Dec4` [deg], `PA` [deg] and `use`.

## Products and file names

Four FITS files per reference and stack method, e.g. for `REFID` 162107:

```
LAST.01.00.00_20241225.013402.693_clear_162107_000_001_000_sci_ref_Image_1.fits
LAST.01.00.00_20241225.013402.693_clear_162107_000_001_000_sci_ref_Mask_1.fits
LAST.01.00.00_20241225.013402.693_clear_162107_000_001_000_sci_ref_PSF_1.fits
LAST.01.00.00_20241225.013402.693_clear_162107_000_001_000_sci_ref_Cat_1.fits
```

The field part of the name is the `REFID`, and the time is the mean time of the stacked observations (`MIDJD`). Mount and
camera are 00. Only the Image and Cat files have a full header.

## How a reference is built

For each reference image of the grid:

1. **Input images.** The visit coadds that overlap the reference are taken from the DB table `last1.image_visit`, the
   coadds of the reprocessing (`InputVersion` = `'v1'`, default). Each file is looked for under `/bigdata3`, `/bigdata2`
   and `/bigdata` (`/projects/last/data`), since the products of different years are on different disks.
   `InputVersion` = `'v0'` uses the coadds of the old pipeline (`last.visit_images`), which are being deleted once the
   reprocessed ones exist.
2. **Epochs.** The crops of one telescope and one visit (night and visit folder) form an epoch. An epoch is used only if:
   * its crops cover the reference area (`MinCoverage`, default 0.999);
   * the median FWHM of these crops is below `MaxEpochFWHM` (default 5 arcsec). The limit is on the whole epoch, so a
     single crop with a wider PSF, e.g. in a camera corner, does not drop it;
   * all its files exist (otherwise it is skipped as missing, issue #1492);
   * all its crops have a WCS;
   * the astrometry of the stitched epoch succeeds.
3. **Stitching.** The crops of an epoch are stitched into one image by `imProc.stack.stitchCrops`, with a new astrometric
   solution and a PSF averaged from the crops (`PSFMethod`, default `'wmean'`). The zero point of the epoch is the mean
   `PT_ZP` of its crops (`PH_ZP` where there is no `PT_ZP`; `PhotZPMethod` = `'header'`, `KeyZP`), and the epochs are
   brought to a common flux scale with it before stacking (issue #1121).
4. **Too few epochs.** With fewer than `MinEpoch` (default 8) accepted epochs, the reference is the single epoch with the
   smallest FWHM, without pixel rejection, and `COADDOP` = `'best'` (`MinEpochAction`, default `'best'`; issue #1404).
   If no epoch is below `MaxEpochFWHM`, this epoch is the sharpest of those above it.
5. **Stacking.** The epochs are stacked with `pipeline.generic.procCoadd` onto the reference WCS (`StackMethod`, default
   `'wrobust'`; `'rproper'` is the alternative under test). The background is subtracted, and the catalog, PSF,
   photometric calibration (`PT_ZP`) and limiting magnitude are made from the stack.
6. **Mask and header** (see below), then the files are written to `OutputDir`, one subdirectory per method when several
   methods are given.

## Mask

The reference mask has the bits of the [image bit mask](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_BitMask).
A reference pixel gets a bit if the bit is set in that pixel in **any** of the stacked epochs (OR), with these exceptions:

| Bit | In the reference |
| :-- | :-- |
| `CoaddLessImages` | Not taken from the epochs (issue #1463); set where fewer than 60% of the epochs contribute to the pixel. |
| `NaN` | Not taken from the epochs (issue #1463); set where the stacked pixel is NaN. |
| `HighRN`, `FlatHighStd` | Not taken from the epochs (issue #1463). Combined over all epochs they were set on most pixels of a reference (89-99%) and gave no information. |
| `NearEdge` | Set for the pixels within 13 pixels of the image edge (`EdgeDist`). |
| `CR_DeltaHT` | From the epochs, and also set by the cosmic-ray step of the source extraction on the reference (`FlagCR`). |

The bits that are not taken from the epochs are given by the argument `ClearInputBits` (default
`{'CoaddLessImages','NaN','HighRN','FlatHighStd'}`; `{}` keeps all bits). In two test references, 7% and 14% of the
pixels have any bit set with the default, mostly `NearEdge` (3%), `DarkHighVal` (3-4%) and `CR_DeltaHT` (1-3%).

## Header

The header has the usual coadd keywords (see [Headers](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_Header)).
Keywords specific to references:

| Keyword | Meaning |
| :-- | :-- |
| `REFID` | Reference identifier: the row of the grid table. |
| `OBJECT` | Name of the reference image, `RefRRR.RRR+DD.DDD` from its centre. |
| `FIELDID` | The LAST field the reference image belongs to (a string). |
| `ID_REF` | Unique identifier of this reference product. |
| `MOUNTNUM`, `CAMNUM` | 0: a reference combines several telescopes. |
| `COADDOP` | Stack method, e.g. `'wrobust'`, `'rproper'`, or `'best'` for a single-epoch reference. |
| `NCOADD` | Number of visit images in all stacked epochs (each epoch is a visit coadd of up to 20 images). |
| `AVNCOADD` | Mean number of stacked epochs per pixel. |
| `MIDJD`, `MINJD`, `MAXJD` | Mean, first and last time of the stacked observations. |
| `GAIN` | Effective gain of the stack. |
| `PT_ZP`, `LIMMAG` | Photometric zero point and limiting magnitude of the reference. |
| `LEVEL` | `'coadd'`. |

## Known limitations (Nov 2026)

* **Input coverage.** The reprocessed coadds (`last1.image_visit`) do not include 2025 yet, and some months of 2024
  are incomplete; a reference uses only the epochs present there.
* **Noise.** The pixel variance of a reference does not include the correlation between neighbouring pixels, so the
  catalog errors of PSF fluxes are underestimated (#1430).
* **Extended sources.** Source extraction may split galaxies into several sources (#1113).
