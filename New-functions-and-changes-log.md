# List of new functions and changes

For changes made between May 2021 to Sep 2023 see <a href="https://docs.google.com/document/d/1CTrcJIZ1IStNLiJPuWravzvfVHVMlOceVVt-iu3dcf0/edit?usp=sharing">this link</a>

__Important__: When editing this page please follow the format used without changes 


# Dec 2026

## Sasha Krassilchtchikov (2026 Dec 20)

* __ultrasat.writeADU__ - Writes an ADU image and the gain of each pixel (extension CHANNEL, 0 = high, 1 = low)
  into one FITS file (issue #1576)
* ultrasat.usim - The ADU images are in the format of the camera: values in steps of 2 ADU, the low gain used
  where the high-gain value reaches 'GainThresh' (default 14000 ADU). The default 'ADUOutput' is now 'production',
  one file with the values and the gain map. 'ADUFormat','decimal','ADUOutput','threshold' gives the former
  output (issue #1576)
* ultrasat.usim - New argument 'ADUElectrons' (default false): the ADU image is also converted back to electrons,
  the bias not subtracted, saved as _ADU_E.fits and returned as the fourth output; for a single exposure only. New
  argument 'SaveImage' (default true): if false, the main image in electrons is not written (issue #1576)
* ultrasat.ELOPsim - New arguments 'ADUFormat' ('decimal', default, or 'camera') and 'GainThresh' (issue #1576)
* ultrasat.counts2ADU - New arguments 'Format' ('camera', default, or 'decimal') and 'GainThresh'; the gain of
  each pixel can be chosen by the threshold (issue #1576)
* ultrasat.ADU2e - 'Format' ('camera' or 'decimal') must now be given; the gains and the bias can be maps; new
  argument 'DroppedBit' (issue #1576)
* ultrasat.measureLabPSF - The ADU format is taken from the file; 'ADUFormat' must be given for an ADU image given
  as a matrix (issue #1576)
* __ultrasat.writeSimCatalog__ - Writes the source catalog and the background table of a simulated image into one
  FITS file (issue #1576)
* ultrasat.usim - The source catalog of the image is written by default as <image name>_Catalog.fits: the input, the
  ULTRASAT magnitude and the expected electrons of each source, and a table of the background components. New
  arguments 'SaveCatalog' (default true) and 'SaveTextCat' (default false): the text file _InCat.txt is no longer
  written by default (issue #1576)

## Sasha Krassilchtchikov (2026 Dec 17)

* __pipeline.last.phot.forcedPhotFiles__ - Forced photometry at a sky position (one, or one per file) in a list of
  image files. Only a cutout around the position is read from each Image and Mask file (51 by 51 pix, 'HalfSize'),
  and it is measured with imProc.sources.forcedPhotNew. The output is a table with a line per file: PSF and
  aperture fluxes, FLAGS, JD, zero point and the flux scaled to a common zero point; a file that cannot be
  processed gives NaNs and the reason in Status. By default the position is fixed ('FixedPos'); 'Nworkers'
  processes the files in parallel

## Sasha Krassilchtchikov (2026 Dec 16)

* pipeline.last.insertDB.dailySummary - New argument 'AsteroidTable' adds the number of known asteroids
  (detections, different asteroids, coadd images with a detection) to the daily summary; not counted by default
  (issue #1398)

## Sasha Krassilchtchikov (2026 Dec 15)

* __pipeline.last.insertDB.util.wrapRaUpix__ - Brings RA and the image corners into 0-360 deg and recomputes the
  healpix indices where they are wrong or missing (visits of pipeline versions up to lv1.2.5). Used by
  insertArchiveImageHeaders2DB, insertArchiveSourceCatalogs2DB and insertArchiveKnownAsteroids2DB (issue #1564)
* pipeline.last.insertDB.util.correctEpochPhot - Visits of lv1.4.1 are corrected like those of lv1.4.0
* celestial.healpix.pixCoversPolygon - Returns all the pixels that touch a cone around the polygon, so that no
  overlapping image is missed at high Dec. New arguments CropSize, PixScale and Margin; NsideSearch is removed, and
  a call that passes it fails (issue #1557)
* pipeline.last.reference.buildRefImages - Uses this search, with the new argument CropSize (default 1716) instead
  of NsideSearch; new counter Info.CounterNearFull of the accepted epochs that cover slightly less than the full
  field ('FullCoverage') (issue #1557)

## Sasha Krassilchtchikov (2026 Dec 14)

* AstroWCS.buildSimpleWCS - The reference pixel is the image centre, CRPIX = (N+1)/2 (it was N/2, a shift of half a
  pixel), and the default image size is 1716 by 1716 (it was 1726). imProc.stack.stitch has the same CRPIX
  correction (issue #1559)
* pipeline.last.reference.buildRefImages - A failure in one field no longer stops the run: it is reported in Info
  (RefMode 'failed', ErrorId, ErrorMessage); 'StopOnError',true gives the previous behaviour. All the input files
  of an epoch are checked before reading, and epochs without PT_ZP are dropped; new Info fields CounterNoZP,
  CounterCoverage and BestCoverage (issue #1556)
* pipeline.last.reference.buildRefImages - The input gain is the mean over the stacked epochs only, and that of an
  epoch is the harmonic mean over its crops. GainFrom follows InputVersion by default: 'gain' for v1, 'ncoadd' for
  v0 (issue #1558)

## Sasha Krassilchtchikov (2026 Dec 12)

* imProc.sources.forcedPhotNew - The forced rows are complete: all the aperture radii are filled (the columns of
  the 4th one were NaN), as well as SN_n, PSF_CHI2DOF and SN_ITER1; FLAGS is given for every position inside the
  image, also near its edge. New arguments SNTemplate and SNIter1Template set the filters of the S/N columns;
  pipelineI passes those used in the detection (issues #1541, #1548, #1550)
* imProc.sources.forcedPhotNew, imProc.sources.forcedPhot - 'UseBack',true works with a background image, and stops
  with a clear message if there is no background or variance (issues #1541, #1547)
* imProc.cat.insertImageVal - Works again: adds the values of images at the source positions as new catalog columns
  (issue #1546)
* AstroImage.getImageVal - The call with pixel indices or logical flags instead of X, Y works; an invalid index
  gives NaN (issue #1549)
* celestial.coo.calc_pm - Correct proper motion in RA: the cos(Dec) factor and the crossing of RA=0. The function
  is obsolete, use celestial.pm.fitLinearProperMotion (issue #1545)
* celestial.coo.convert_coo - Stops with an error for horizontal coordinates, for which the results were wrong; use
  celestial.coo.radec2azalt and celestial.coo.azalt2hadec. Supergalactic coordinates work again (issues #1544,
  #1542)
* tools.math.stat.wmean - Runs on R2020b, and accepts a single two-column [Val, Err] input as documented (issue
  #1551)
* tools.array.mex.bitorArray, tools.array.mex.bitandArray - Arrays of any number of dimensions and any Dim (it was
  2-D arrays only) (issue #1540)
* tools.find.mex.binarySearch - The options can be given by name ('first', 'closest', ...), the 5th argument is
  respected, and input that is not of a supported class is rejected (issue #1539)
* tools.interp.mex.interp2_nearest_mex - NaN (it was 0) outside the grid and for NaN coordinates; integer images
  still give 0 (issue #1538)
* About 50 functions, mostly in astro.lensing, astro.binary, astro.spec, celestial.SolarSys and tools.math, work
  again: they called functions of their own package without the package name (issue #1542)

## Sasha Krassilchtchikov (2026 Dec 11)

* FITS.readHeader1 - The text of COMMENT lines is read in full (the first two characters were lost) (issue #1386)
* FITS.writeHeader - Empty COMMENT and HISTORY lines are skipped (they stopped the writing), and the standard
  comment lines added by cfitsio are no longer duplicated each time a file is read and written again (issue #1386)
* io.fits.mex.mex_fits_write_image, io.fits.mex.mex_fits_write_image_thread,
  io.fits.mex.mex_fits_table_write_image_header - COMMENT and HISTORY are written as plain comment lines, without
  '=' and quotes, and the standard "FITS format" lines are not duplicated. The Windows .mexw64 files still write
  the old form and need a rebuild (issue #1386)
* io.fits.generateHeaderBlocks - The same form of COMMENT and HISTORY; string values longer than 68 characters are
  continued on the next lines instead of being overwritten (issue #1386)
* imUtil.util.fits.fitswrite - Removed, use FITS.write (issue #1386)

## Sasha Krassilchtchikov (2026 Dec 9)

* imUtil.sources.psfPhotCube - The default '2DGN' fit converges for more sources (2.1% do not converge instead of
  7.7%). New arguments: FitCircle ('start', default: the fit circle does not move during the iterations; 'step': as
  before), CycleDetect (default true: stops jumps between two positions) and ScaleWithPSF (default true: the fit
  radius and the maximal step grow with the PSF FWHM). Fluxes change by less than 0.1% on normal images, and by up
  to 20-30% for bright stars on out-of-focus ones. 'FitCircle','step' with the other two false gives the previous
  results (issue #1160)
* imUtil.sources.psfPhotCube - ConvergeFlag is a vector with one value per source; new outputs ConvergeFlagIter
  (the state after each iteration), NiterSrc (number of iterations per source) and FitRadius (issue #1160)
* imUtil.sources.psfPhotCube - Methods '1D' and '2D' (not used by the pipeline) give the same results for single
  and double precision input, and '2D' no longer steps towards a maximum of chi^2 (issues #1536, #1537)

## Dana Kovaleva (2026 Dec 7) 

* pipeline.generic.makeDiffPairs - The New of several pairs is divided among its references by 'OwnerRule': 'centerorder' (default; the references ordered by the distance between their center and the New center, each one owning what it covers and the earlier ones do not), 'areaorder' (ordered by the covered area) or 'nearest' (each block to the covering reference with the nearest center). A pair owning less than 'MinOwnedPix' (default 1e5) owns nothing and is not kept ('DropUnowned'). New PairInfo columns OwnedBlocks, OwnerStep and Unowned, and Info.NotOwnedFrac.
* pipeline.generic.registerPairs - The minimum overlap test uses the overlap over the owned part of the pair (the whole New with one reference, as before).
* __pipeline.generic.makeInjectionList__ - The list of artificial point sources for each (New, Ref) pair.
* __pipeline.generic.injectSources__ - Injects the sources into the New image of each pair (the New PSF shifted to the sub-pixel position and scaled by the flux); optional photon noise ('AddNoise'); 'CreateNewObj' injects into copies of the pairs.
* __pipeline.generic.evalInjection__ - Matches the injected sources to the transient candidates of their pair and gives the recovery table and the recovery per magnitude or S/N bin.
* pipeline.last.pipes.pipelineIIm - New 'Injection': 'none' (default), 'inrun' (sources injected into the searched pairs and removed from the candidate lists before TCL1/TCL2) or 'copy' (injected into copies of the pairs, searched separately; TCL1/TCL2 unchanged); new output InjResult.

## Sasha Krassilchtchikov (2026 Dec 7)

* pipeline.last.queryDB.genLC - Works with the v1 visits ('TableName',"last1.image_visit") and keeps variables of
  large amplitude: SysRem is fitted and applied to the quiet stars only. New arguments TableName, RangeJD,
  searchVisitsByCooArgs, BasePath, Fields, MaxDist, MaxDistUnits, SysremQuietRatio, SysremExcludeRadius and
  SysremMinQuiet; new outputs Flags.Quiet and Flags.SysremApplied
* pipeline.last.queryDB.searchVisitsByCoo, pipeline.last.queryDB.table2path - Support the v1 tables of the last1
  database, with default columns, quality cuts and archive paths set by the table
* pipeline.last.queryDB.loadProducts - New argument Fields: read only the given fields of the MergedMat files
* celestial.coo.proper_motion_parallax - The Earth position is taken from INPOP instead of VSOP87 (still used
  outside the years 1897-2102); same results to 0.0014 mas, and imProc.cat.applyProperMotion with 'ApplyPlx',true
  is about 12 times faster (issue #827)

## Dana Kovaleva (2026 Dec 6)  

* __imUtil.calib.bandTransfer__ - Magnitude transfer between two photometric bands, DeltaMag = m_target - m_source per source: from an image's PhotCalibTrans band to a standard band, to another instrument (e.g. any filter given as a [lambda T] table), or to another filter of the same telescope. 
* __imUtil.calib.resolveBandCurve__ - Turns a band (PhotCalibTrans object, {Family, Band} filter name, [lambda T] table, AstroTransmission, or an already resolved curve) into a throughput curve and a reference spectrum on a wavelength grid. 
* __imUtil.calib.bandSynMag__ - Synthetic magnitudes of spectra in a band from resolveBandCurve (photon counting), with the covered fraction of the band.
* __imUtil.calib.fitBandTransferColorLaw__ - Fits DeltaMag(BP-RP) between two bands by synthetic photometry of a spectral library (Pickles by default, optionally reddened over an E(B-V) grid, or a user library); returns the polynomial, its range and residuals.
* __imUtil.calib.picklesLibraryFnu__ - The Pickles stellar templates as F_nu on a wavelength grid, selected by name, regular expression or luminosity class, optionally reddened (CCM89 or F99); cached.

## Sasha Krassilchtchikov (2026 Dec 6)

* __pipeline.last.insertDB.insertArchiveKnownAsteroids2DB__ - Inserts the known asteroids found in the archived v1
  visits into the DB table src_asteroids, one row per detection (the default database is last_test)
* imProc.match.unify, imProc.cat.catalog2MatchedSources, MatchedSources.unifiedCatalogsIntoMatched - The output has
  a new field IndInCat [Nepoch X Nsrc]: the row of each source in the catalog of each epoch, NaN if not detected;
  'AddIndInCat',false turns it off (issue #580)
* imProc.match.unifiedSourcesCatalog - New 4th output IndInCat (issue #580)
* MatchedSources.mergeByCoo - New field IndInMS: the index of the input element from which each epoch was taken
  ('AddIndInMS'); fields missing in an input element are set to NaN (issue #580)

## Dana Kovaleva (2026 Dec 5) 

* __pipeline.last.transients.buildTCL__ - Builds the output products of a visit of the modular PipelineII from the flagged candidate catalogs of its difference images: TCL1 and TCL2. Reports the counts in Info. Same result as section 9 of pipeline.last.pipes.pipelineII.
* __pipeline.last.pipes.pipelineIIm__ - The modular PipelineII: the image subtraction and transient search of a visit as a chain of blocks (findRefsForNew, readRefs, prepSubImage, makeDiffPairs, registerPairs, subtractPairs, findCandidates, matchKnown, flagCandidates, buildTCL). The wrapper holds the selection rules and the Status; each block reports in Info, which the wrapper returns. Same outputs as pipeline.last.pipes.pipelineII with the same arguments.
* __pipeline.generic.findCandidates__ - Finds the transient candidates of each (New, Ref) pair (AstroDiff.findTransients) and reports their numbers (positive, negative).
* __pipeline.generic.flagCandidates__ - Measures, flags and calibrates the transient candidates of each pair (measureTransients, flagNonTransients, calibrateTransients).

## Eran Ofek (2026 Dec 3)

* __lcUtil.searchFastAst__ - Search one MatchedSources visit for fast-moving asteroids.
* __lcUtil.searchSatGlints__ - Single-epoch detections in one MatchedSources visit.
* __lcUtil.searchTrends__ - Polynomial trends for the sources in one MatchedSources visit.
* __lcUtil.selectMagBest__ - Choose MAG_APER_3 or MAG_PSF for each source from the scatter curves.
* __lcUtil.searchPeriod__ - Periodogram of MAG_BEST for one MatchedSources visit.
* __lcUtil.searchMS__ - Run the visit searches on one MatchedSources object.
* __lcUtil.searchAstrometricFlare__ - Astrometric chromatic-refraction flare search in one MatchedSources visit.


## Dana Kovaleva (2026 Dec 2)  

* __pipeline.last.transients.matchKnown__ - A block of the modular PipelineII. Matches the transient candidates of a visit (the CatData of the AstroZOGY pairs) to known objects (galaxies, stars, asteroids, comets). 
* __VO.prep.addCatToMergedCat__ - Appends the sources of one catsHTM catalog to the merged catalog MergedCat without rebuilding it. New 'SkipExisting' resumes an interrupted run (issue #1520).
* __catsHTM.htm_cell_of_points__ - The leaf HTM cell of many positions at once (vectorized descent of the tree; same result as celestial.htm.htm_search_point, which takes one position per call).
* __catsHTM.copy_datasets__ - Copies HDF5 datasets, with their attributes.


## Sasha Krassilchtchikov (2026 Dec 2)

* __pipeline.last.pipes.singleImageI__ - Reduces a single raw LAST image with pipelineI and returns its crops with
  astrometry and photometric calibration. The dark and flat are given, or those nearest in time are taken from the
  calib directory of the camera; the products are written only with 'Write',true (issue #1335)
* __pipeline.last.insertDB.insertRefImages2DB__ - Inserts the headers of reference images, from memory or from
  files, into the DB table image_ref, one row per image (discussion #1500)
* pipeline.last.reference.buildRefImages - 'Write2DB',true writes through insertRefImages2DB into last1.image_ref
  and needs the name of the reference set in the new argument RefSet; DBTemplate is removed
* imProc.db.insertImages - An empty header value is written to a text column as an empty string and not as 'nan'
  (issue #1498)
* celestial.artSat.fitGeocentricOrbit - Finds the correct orbit of distant satellites: the fit starts from every
  solution for the initial range up to MaxRange (default 2e6 km) and the best one is kept. New arguments MaxRange,
  StartRanges and PoorChi2red; new outputs PerigeeAlt_km, Determined (false for an orbit with the perigee below 100
  km) and Candidates (issue #1385)

## Sasha Krassilchtchikov (2026 Dec 01)

* imProc.match.unify - Refine is now true by default: source positions in the merged (MergedMat) files are the
  median of their detections, and each detection is assigned to one merged source only; 'Refine',false gives the
  previous behaviour (issue #591)
* startup - New argument WarningOff (default true); if false, the warning state is restored after the path setup
  (issue #1521)
* AstroPSF.fitFunPSF - Default LsqOptions are lsqnonlin options, which removes a warning on every call (issue #1521)
* telescope.optics.mirrorReflectanceLAST, telescope.optics.correctorTransmissionLAST - Use the stored polynomial
  coefficients instead of the stored function handle: same values, no warning (issue #1521)
* imUtil.streaks.streak_photometry - The streak parabola fit uses a lower-order fit with fewer than 3 points and drops
  all points with NaN weight (issue #1521)


# Nov 2026

## Sasha Krassilchtchikov (2026 Nov 30)

* imProc.match.unify - New arguments Refine and RefineNiter: move each merged source to the median position of its
  detections, merge sources closer than the matching radius and re-match all epochs, so that faint sources are not
  split into two entries (issue #591)
* celestial.healpix.pix2ang - Accepts int64/uint64 pixel indices without conversion to double, so it is exact above
  Nside 2^24; the latitude near the poles is computed as in the HEALPix C library; an invalid pixel index gives NaN
  and an invalid Nside is an error. The Windows .mexw64 files were removed and need a rebuild (issue #578)
* celestial.healpix.ang2pix - The mex functions agree with healpy up to Nside 2^29: the nested indices were wrong
  above Nside 2^16 and the ring indices near the poles above 2^24; non-double coordinates are converted to double.
  The Windows .mexw64 files were removed and need a rebuild (issue #1519)
* celestial.healpix.isInside - Works again (it called pixBoundries, which always fails): a point is inside when
  ang2pix assigns it to the pixel; Index may be a scalar or one per point (issue #1519)
* celestial.healpix.coneSearch - The pixel centres (2nd and 3rd outputs) are correct above Nside 2^24 (issue #648)
* AstroWCS - Supports the Hammer-Aitoff (AIT) projection in xy2sky and sky2xy; pixels outside the map ellipse give
  NaN (issue #737)
* __AstroWCS.celestialPole__ - Celestial coordinates of the native pole from CRVAL, LONPOLE and LATPOLE (static;
  issue #737)
* AstroWCS.phitheta2alphadelta - RA is returned in [0, 2pi), so the catalog RA is no longer negative or above 360
  deg for images near RA=0 or containing the pole; the visit centre in pipelineII, the field centre in
  imProc.match.match2Galaxies and the median RA in lcUtil.reportMatchedSource are now correct across RA=0 (issue
  #528)
* imProc.transIm.register - The reference may be a bare AstroWCS (output size from RefCCDSEC, or that of the input
  image); RotatePSF works and rotates in the right direction (it failed, and the sign was reversed for LAST images)
  (issue #884)
* imUtil.astrometry.cdmatrix2rotScale - The call with a single 2x2 CD matrix works (issue #884)
* imProc.sources.forcedPhot - FLUXERR_PSF is the flux error of the PSF fit in flux units (it was 1/SN) and
  MAGERR_PSF is 1.086/|SN|, not negative for a negative flux; forcedPhotNew, used by the pipeline, was already
  correct (issue #529)
* imProc.sources.multiIterExtractor - The output catalog keeps its JD: it was empty in all the epoch and coadd
  catalogs (issue #555)
* imUtil.calib.resid_vs_mag - Method 'poly' works (it failed on an undefined variable); method 'fitpred' is
  implemented: a fit of rms^2 = A + B/F + C/F^2 to the binned data, with the new argument FitMinNperBin (default 5)
  and the parameters in Res.FitPar; 'bin' is unchanged (issue #399)
* tools.math.stat.rstd - Algo 1 and 2 give correct results with NaN values and with fewer than 4 values; Dim=[1 2]
  means the whole array (issue #314)
* imUtil.frt.transformRadonCoo - IsTranspose=true is taken into account (it was ignored, so steep lines came back
  with a wrong slope and intercept); a vertical line gives A=Inf, B=NaN, Theta=90 (issue #192)
* imUtil.psf.stamp2full - New 'CenterPosition' option 'pixcorner': as 'corner', but the PSF center is pixel
  ceil(N/2) also for an even stamp size, with no fractional shift; used by the AstroZOGY Pr_hat/Pn_hat/Pd_hat
  getters (issue #736)
* ImageIO, AstroImage, AstroHeader - A string file name or template is accepted like a char one; in AstroImage a
  string array is a list of files (issue #622)
* ImageComponent - Reading .Image (and the AstroImage Image/Back/Var/Mask) is several times faster when there is no
  rescaling (issue #735)
* telescope.obs.nearZenithFarFromMoon - The returned RA is in [0, 360) deg; new arguments Method ('farthest',
  default, as before; 'minDist': the zenith unless the Moon is up and closer than MinMoonDist) and MinMoonDist
  (default 30 deg) (issue #723)
* Installer.installSingle - On Windows the files are downloaded with websave (there is no wget), and
  db.Db.connectCH_Java stops with a clear message when the ClickHouse jar is not found (issue #704)
* Configuration.loadYaml - A missing YAML file gives only the log entry, without a MATLAB warning (issue #9)
* pipeline.last.pipes.VisitVariability - getLC keeps only the source nearest to the target when several lie within
  SearchRadius (plotLC failed on them); plotLC labels the Gaia neighbours with their G magnitude and is about 3
  times faster (issue #731)
* ultrasat.usim - The sky background no longer has fake single-pixel spikes (about 3 per image) when the sky level
  is in single precision (issue #1517)

## Eran Ofek (2026 Nov 30)

* __lcUtil.findAstrometricFlare__ - Search for flares whose centroid shifts along the parallactic direction.

## Dana Kovaleva (2026 Nov 30)  
* __pipeline.generic.subtractPairs__ - A block of the modular PipelineII. Image subtraction of registered (New, Ref) AstroZOGY pairs: the proper subtraction image D, then the Gabor, S, Scorr and translient Z2 images. 

## Dana Kovaleva (2026 Nov 29)   

* __pipeline.generic.registerPairs__ - A block of the modular PipelineII. Registers the Ref to the New in each (New, Ref) AstroDiff pair, reports per pair the zero points, the overlap fraction (over the whole New and over the pair's owned part) and the PSF presence. 
* __pipeline.generic.makeDiffPairs__ -  A block of the modular PipelineII. Makes the (New, Ref) image pairs for image subtraction, one AstroZOGY object per row of a RefMap table, so a New may have several references. Gives each pair its own copy of a shared image. For a New with several references, reports the part of the New each one owns.

## Sasha Krassilchtchikov (2026 Nov 29)

* imUtil.psf.readULTRASATlabDB - Builds the lab PSF library from the de-folded PSFs where they exist and from
  ELOP's files elsewhere, all on one canvas (216 x 216 at 1/5 pixel by default), with a Status map (0 delivered, 1
  de-folded, 2 de-folded and uncertain, 3 folded); new arguments RawDir, UnfoldedDir, NotRecalculatedFile,
  Uncertain, ImRes (default 5), Canvas, OutDir, Verbosity (issue #1486)
* ultrasat.usim - New catalog columns PSF_UNC (the share of a source's counts from uncertain or folded PSFs) and
  PSF_FLAG (set above the new argument PSFUncertainLevel, default 0.01), and header keywords PSFLIB, PSFSTAT,
  PSFNUNC, PSFFUNC, PSFRUNC (issue #1486)

## Dana Kovaleva (2026 Nov 28)  

* __pipeline.last.reference.readRefs__ - A block of the modular PipelineII. Reads the reference images listed in a RefMap table (from pipeline.last.reference.findRefsForNew), with its Mask, catalog and PSF.

## Dana Kovaleva (2026 Nov 27)  

* __pipeline.last.reference.findRefsForNew__ - A block of the modular PipelineII. The reference images of each New image. 
* __io.blosc2.read1__ - Reads a 2-D float32 image stored as a Blosc2 NDArray file (.b2nd, written by python-blosc2), with its FITS header (metadata 'FITS_HEADER'), returned as a 3-column cell or as text. Uses a MEX reader linked statically with C-Blosc2 (io.blosc2.mex.build rebuilds it).

## Sasha Krassilchtchikov (2026 Nov 26)

* __ultrasat.counts2ADU__ - Convert an image in electrons to ADU for the high or the low gain: gain, bias, read
  noise added after the gain, and the gain bit (issue #1505)
* ultrasat.usim, ultrasat.ELOPsim - The ADU images get a bias and the read noise that the camera adds after the
  gain; new arguments Bias and ReadNoiseADU ([high low] or two bias maps; defaults 398.75 / 412.80 ADU and 1.93 /
  1.99 ADU, from the DESY laboratory devices); new header keywords BIASHI, BIASLO, BIASMAP, RDNADUHI, RDNADULO,
  BIASTEMP; the electron images do not change (issue #1505)
* ultrasat.ADU2e, ultrasat.measureLabPSF - New argument Bias ([high low] ADU, default [0 0]), subtracted from an
  ADU image (issue #1505)
* ultrasat.measureLabPSF - The background is the mean after 3-sigma clipping instead of the median, which made R50
  and R80 of low-gain ADU images 10-20% too small (issue #1507); the combined PSF is no longer flattened in the
  core of bright sources (R50 was up to 38% too large); a NaN or Inf pixel no longer stops the source search, and a
  warning tells how many lie near a measured source (issue #1508)
* imUtil.kernel2.moffat - The kernel is (1 + r^2/Alpha^2)^(-Beta); it had a minus sign, so every kernel was wrong
  (issue #1506)

## Dana Kovaleva (2026 Nov 26)  

* __pipeline.generic.prepSubImage__ - A block of the modular PipelineII: prepares a New or Ref image for image subtraction, the same steps for both images, with the recipe chosen by the caller: fills empty Back/Var images, re-populates the PSF, re-fits the PSF photometry and PH_ZP, and calibrates with fitPhotCalibTrans.

## Sasha Krassilchtchikov (2026 Nov 25)

* ultrasat.measureLabPSF - R50 and the new R80 are measured from the light interpolated around the source centroid;
  the FWHM is taken from the area above the half maximum; new outputs from an elliptical Gaussian fit (FWHMopt,
  FWHMmajor, FWHMminor, Angle) and R50opt, R80opt; defocused sources are found; new arguments SrcXY, IsADU,
  CentRadius, MinSN; GainMask may be a matrix or a file; CutRadius default 12 -> 14 pix (issue #1504)
* ultrasat.measureLabPSF - Several images of the same source at different sub-pixel positions (a cube or a list of
  files), or several SrcXY in one image, are combined into one PSF on a 0.5 pix grid, which removes the R50 bias of
  undersampled PSFs (issue #1504)
* ultrasat.ADU2e - The gain of each pixel is taken from its own gain bit, or from the new argument GainMask (an
  image with both gains was converted with the high gain only) (issue #1504)

## Sasha Krassilchtchikov (2026 Nov 24)

* ultrasat.usim - Extended sources are no longer mirrored about the image diagonal (issue #1502)

## Sasha Krassilchtchikov (2026 Nov 23)

* pipeline.last.reference.buildRefImages - New argument MaxNepoch (default Inf): stack at most this number of
  epochs, the sharpest first, to limit the memory and time of very deep fields
* pipeline.last.pipes.pipelineI - Frames with no pointing (blank RA/Dec) are removed from the visit instead of
  crashing it; the visit is rejected only when fewer than MinNim images are left (issue #1485)

## Sasha Krassilchtchikov (2026 Nov 21)

* convert.date2str - The time is rounded to whole ms with a carry into the minute, hour and day, so that 59.9996 s
  is written as the next minute and not as 60.000 s (issue #1496)
* celestial.coo.convertdms - The sexagesimal string outputs round the seconds to the printed decimals with a carry,
  e.g., '01:02:00.000' instead of '01:01:60.000' (issue #1496)
* pipeline.last.insertDB.insertArchiveImageHeaders2DB - A header time written with 60 seconds is read as the next
  minute instead of 1970-01-01 (issue #1496)

## Sasha Krassilchtchikov (2026 Nov 20)

* io.fits.mex.mex_fits_table_write_image_header - The image header written after a catalog table is padded with
  blanks instead of zero bytes, so astropy no longer warns on the catalog files; existing files are not rewritten
  (issue #1494)

## Sasha Krassilchtchikov (2026 Nov 19)

* pipeline.generic.prePrep - The ACF is measured only on frames not already rejected, and imUtil.psf.fwhm_fromACF
  sets all its outputs in its saturated branch: a frame with a band of lost data crashed the whole visit (issue
  #1493)

## Sasha Krassilchtchikov (2026 Nov 18)

* pipeline.last.reference.buildRefImages - An epoch whose input files are missing (e.g., old visit coadds deleted
  after the reprocessing) is skipped with "input files not found" and counted in the new Info.CounterMissing,
  instead of being read as empty images and reported as a bad WCS (issue #1492)
* pipeline.last.reference.buildRefImages - The ClearInputBits default also clears HighRN and FlatHighStd in the
  input epochs: combined over all epochs these bits were set on most pixels of a reference (issue #1463)
* pipeline.last.reference.buildRefImages - New argument InputVersion ('v1', default: the reprocessed coadds, table
  last1.image_visit; 'v0': the old coadds, table last.visit_images), which sets the defaults of SearchTable, Fields,
  GroupByFields, BasePath and QueryFilter; for v1 the files are found by the table's filename column under several
  base paths, and the epochs are grouped by night and visit folder (issue #1461)
* pipeline.last.reference.buildRefImages - New argument MaxEpochFWHM (5 arcsec for v1): an epoch is used only if the
  median FWHM of its crops covering the reference is below it; if none is, the reference is made from the sharpest
  epoch; new counter Info.CounterFWHM (issue #1461)
* pipeline.last.reference.buildRefImages - Default PhotZPMethod is now 'header': the epochs are scaled by the PT_ZP
  of their headers (PH_ZP if there is no PT_ZP) before stacking (issue #1121); default NsideSearch 2^7 -> 2^6, which
  finds the crops overlapping only a corner of the reference (issue #1461)

## Eran Ofek (2026 Nov 17)

* __tools.listener.execListener__ - Watch a directory for MATLAB script files, run them, and archive them. An "execute scripts dropped into a folder" loop.

## Dana Kovaleva (2026 Nov 17)  

* __VO.prep.buildHTMfromTiles__ - Build a catsHTM catalog from HDF5 tile files, each holding the sources of one RA/Dec tile plus a margin around it (larger than the HTM cell radius); then the index is written. Resumable (completion log <CatName>_completed.mat) (issue #1483).

## Sasha Krassilchtchikov (2026 Nov 17)

* tools.git.getVersion - A git call that fails gives an empty part instead of its error text, which went into
  PIPEVER when MATLAB ran as another user than the owner of the AstroPack tree (issue #1489)
* io.Syslog - The UDP socket is no longer saved with the objects that carry the logger, and
  pipeline.last.load.loadEpochCatMat loads older proc_Head/proc_Cat MAT files without the UDPPort warning
  (issue #1490)

## Sasha Krassilchtchikov (2026 Nov 16)

* pipeline.last.insertDB.dailySummary - New 'HtmlUrl' option: the Markdown summary links the HTML report by its web
  address instead of its path on euclid; a median without values is shown as a dash instead of NaN

## Sasha Krassilchtchikov (2026 Nov 15)

* pipeline.last.pipes.pipelineI - A visit whose images have no pointing (blank RA/DEC: the mount did not report
  its position) is rejected right after prePrep, like a prePrep rejection, instead of failing in the astrometry;
  skipped when the caller gives the coordinates (issue #1485)

## Sasha Krassilchtchikov (2026 Nov 13)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB, pipeline.last.insertDB.insertArchiveSourceCatalogs2DB -
  Insert into full table names (db.table): the ClickHouse mex reopens the connection on the default database
  after some errors, and later inserts failed with "Table default.image_visit does not exist"

## Sasha Krassilchtchikov (2026 Nov 12)

* imProc.psf.fwhm - PSF_ERR is NaN, instead of a complex number, when the PSF-weighted variance ratio under the
  square root is negative or not finite; seen in epochs whose PSF stars were crossed by a bright satellite streak
  (issue #1479)

* db.mex.clickhouse_mex - An insert of complex data raises the error ClickHouse:complexData instead of crashing
  MATLAB; the connection keeps working

* pipeline.last.insertDB.insertArchiveImageHeaders2DB - A complex header value is stored as NaN

* pipeline.last.insertDB.insertArchiveImageHeaders2DB, pipeline.last.insertDB.insertArchiveSourceCatalogs2DB -
  New argument 'StampFile' (default '.ingested'): the ingestion stamps are written to this file in the visit dir,
  not to .status, which the daily last-backup --remove on the nodes overwrites with the node's copy (the visit was
  then inserted again); .status is still read for the transfer check

## Sasha Krassilchtchikov (2026 Nov 11)

* __pipeline.last.insertDB.dailySummary__ - Summary of one day of ingestion into the image_visit / image_proc
  tables, from DB queries: counts of visits, coadd, epoch and raw images per night and telescope, histograms of
  LIMMAG, FWHM, PT_ARMS and AST_ARMS, per-telescope medians with outliers flagged; writes an HTML and a Markdown
  file (issue #1398)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB, pipeline.last.insertDB.insertArchiveSourceCatalogs2DB -
  New argument 'TransferStamp' (default "transfered"): only visits whose .status says the transfer has finished
  are ingested; the .status arrives before the other files, so a visit still being copied could be ingested
  incomplete and stamped

* imUtil.art.addSources - The stamps of a cell input are counted with numel: in R2026a a 1xN cell failed ("Colon
  operands must be real scalars"), in older versions only its first stamp was injected; the cell and cube inputs
  accept non-square odd stamps (separate X and Y half-sizes), and an even stamp size is rejected (issue #1478)

* Installer (config/Installer.yml) - The LAST data set includes the reference image grid
  LAST_RefIm_Grid_v3.mat (with LAST_FieldsID.txt and RefGrid/); the old LAST_RefIm_Grid.mat is dropped; download
  URL fixed to LAST/LAST.tar (issue #1045)

## Sasha Krassilchtchikov (2026 Nov 10)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB, pipeline.last.insertDB.insertArchiveSourceCatalogs2DB -
  New argument 'Version' (default 1, replaces 'MinVersion'): only the visit dirs HHMMSSv<Version> are ingested;
  the stamps name the database ("Injected into <DbName>.<table>")

* pipeline.last.insertDB.ingestLogger - New argument 'ChLog' (default true): the log lines also go to the
  ClickHouse central log (io.chlog.ChLogger); 'ChLogProcess' sets the process name (default 'insertDB')

## Dana Kovaleva (2026 Nov 9)   

* __ultrasat.dut.buildPowerLawCatalog__ - A synthetic source catalog of a DUT set: the same columns as ultrasat.dut.buildSourceCatalog.
* __ultrasat.dut.sedColors__ - U - G(Vega) and U - NUV of an SED ('BB<Teff>' or a Pickles template) by synthetic photometry in the ULTRASAT, Gaia G and GALEX NUV bands.

## Sasha Krassilchtchikov (2026 Nov 4)

* imProc.stack.stitchCrops - The overlap bands that belong to no crop of the set (their direct neighbour is
  missing) are filled from another crop covering them, instead of staying NaN; the catalog rows follow the same
  pixel ownership, so the sources of these bands are included once; a full grid of crops is unchanged (issue #1472)

* io.files.writeCsv - An error when the matrices do not match the column names or differ in type, instead of a
  MATLAB crash in the mex; empty matrices are skipped, so an empty first catalog no longer selects the wrong type

## Dana Kovaleva (2026 Nov 4)   

* __ultrasat.dut.readTruth__ - The truth catalog of a DUT image: the star truth catalog of its star image (header keyword STARCAT) joined with its own transient rows.

## Sasha Krassilchtchikov (2026 Nov 3)

* pipeline.last.pipes.PipelineDemon - In StaticRAWDir mode (reprocessing computers) a group of exactly MinInGroup
  images is processed, as in production; every 10-frame visit was skipped before

# Oct 2026

## Sasha Krassilchtchikov (2026 Oct 31)

* imProc.stack.coadd_Proper - New argument 'UnitVar' (default true): the variance of the proper and rproper
  coadds is set to 1, their noise by construction, instead of the backVar measurement, which on dense fields
  changes with a half-pixel shift of the same coadd; VARMTHD code 40 'unit' (issue #1466)

* imProc.sources.multiIterExtractor - In the 'unipsf' bright-star halo step the star's wing is measured at 10-12
  pix above the local level at 40-50 pix (new argument 'BS_FarAnnulusR', default [40 50]) instead of above twice
  the sky, and the trigger noise from the same measurement at random positions (new argument 'BS_TrigNoise',
  'local' (default) or 'white'); in dense fields nearly every star triggered a halo and faint stars were lost
  (issue #1470)

* imProc.sources.multiIterExtractor - The CleanSN and RA/Dec steps are skipped when the catalog has no sources,
  instead of an error (issue #1469)

* celestial.healpix.pixRadius - Correct radii: the equal-area radius was pi times too large; the maximal radius
  is now the healpy max_pixrad; works element-wise on an array of Nside (issue #1467)

* celestial.healpix.coneSearch - Sample spacing follows the corrected pixel radius; new argument 'Oversampling'
  (default 2: no pixel missed against healpy query_disc in 240 cones); the cone centre is always sampled
  (issue #1467)

* celestial.healpix.healpixVertices - Correct corners (they were 0.4-0.9 rad from the pixel centre): rewritten
  with the standard HEALPix face mapping, matches healpy.boundaries to < 3e-14 rad; longitudes in [0, 2*pi);
  'ring' input allowed up to Nside 2^16 (issue #1468)

* catsHTM.catalogs - The GAIADR3spec description mentions the new FCONT column (issue #1454)

## Sasha Krassilchtchikov (2026 Oct 30)

* imProc.stack.coadd_Proper - The transparency 1./FluxMatch is passed as F to the proper coadd and to the
  EffectiveGain formula, so an epoch with a lower zero point gets less weight, not more (issue #1462)

* imUtil.properCoadd.combine_proper - The coadd is zero at the frequencies where the coadd PSF transform is
  exactly 0, instead of 0/0 = NaN spread by ifft2 over the whole image (issue #1464)

* imUtil.psf.stamp2full - In 'corner' mode the PSF centre goes to the pixel that ifftshift moves to (1,1), so on
  an even grid the proper coadd is no longer shifted by half a pixel (issue #1465)

* pipeline.last.reference.buildRefImages - New argument 'ClearInputBits' (default {'CoaddLessImages','NaN'}):
  these mask bits of the input epochs are cleared before the coaddition, so the reference sets them from its own
  count of images per pixel instead of the OR of all input masks (issue #1463)

## Dana Kovaleva (2026 Oct 30)  

* __VO.prep.GAIA.dr3.gaiaFcont__ - Light of the Gaia DR3 neighbors falling into the photometric aperture of each source, relative to its own (FCONT) (issue #1454).
* __VO.prep.GAIA.dr3.addFcontGAIADR3spec__ - Appends FCONT (from gaiaFcont) to GAIADR3spec as a new column (issue #1454).



## Sasha Krassilchtchikov (2026 Oct 29)

* pipeline.last.reference.buildRefImages - 'StackMethod' accepts several methods, e.g. ["wrobust","proper"]: one
  reference per method from the same stitched epochs, written to OutputDir/<method>/ ('Write2DB' must be false);
  the output is an AstroImage array, one row per field and one column per method

* AstroWCS.populateSucess - No success, instead of an error, when the fitted stars span less than one test bin
  of the regional test (issue #1460)

## Sasha Krassilchtchikov (2026 Oct 28)

* astro.extinction.extinction - F99 warns only when R_V is not 3.1, through warning() with the id
  astro:extinction:F99Rv, instead of printing on every call


## Dana Kovaleva (2026 Oct 27)  

* __imProc.cat.coneTable__ - RA, Dec and selected columns of raw catalog cones, one table per cone, for an array of cones.

## Dana Kovaleva (2026 Oct 26)  

* __ultrasat.dut.config__ - The configuration of a DUT simulation set (transient detection after the All-Sky Survey).
* __ultrasat.simconfig.toArgs__ - The key,val cell of one stage of a simulation configuration, for the function of that stage, with further key,val appended (the last value wins).
* __ultrasat.simconfig.compare__ - The field paths in which two simulation configurations differ (recursive; the run record is ignored).
* __ultrasat.simconfig.write__ - Save a simulation configuration as .mat and .json with a run record (time, host, MATLAB release, git commit and status, and the default expressions of the functions it does not fully set).
* __ultrasat.simconfig.read__ - Read a configuration saved by ultrasat.simconfig.write.
* __ultrasat.simconfig.funDefaults__ - The default expressions of the name-value arguments of a function, read from its arguments block (metafunction, MATLAB R2024a or later).


## Sasha Krassilchtchikov (2026 Oct 26)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB, pipeline.last.insertDB.insertArchiveSourceCatalogs2DB -
  Log through MsgLogger to the screen and to one file per night,
  ~/matlab/log/last/insertDB/<yyyy>/<yyyy-mm-dd>/insertDB_tables.log: run start, each visit (rows and stage
  times), skipped visits with the reason, errors that stop the run, .status stamps and the totals; new argument
  'Logger'; the *_no_status_dir.txt files are no longer written (see
  [LAST DB image and source tables ingestion](LAST-DB-image-and-source-tables-ingestion))

* pipeline.last.insertDB.ingestLogger, pipeline.last.insertDB.ingestLog - New: create the logger of the two
  ingestion functions, and write one line to it (works around the MsgLogger problems of issue #1456)

* pipeline.last.insertDB.discussion2sql - New arguments 'Indexes' (default false: columns only - types,
  defaults, PARTITION BY, ORDER BY - and no ALTER script), 'IndexFile' (the ALTER script with the indexes and
  projections) and 'Materialize' (default true); the folder pipeline/+last/+insertDB/sql/ holds the CREATE TABLE
  scripts of image_visit, image_proc, src_visit and src_proc (see
  [LAST DB image and source tables ingestion](LAST-DB-image-and-source-tables-ingestion))


## Dana Kovaleva (2026 Oct 25)   

* __ultrasat.detectorModel__ - Synthetic fixed pixel maps of one ULTRASAT tile, repeatable with Seed.
* __ultrasat.simulateCalibFrames__ - Simulate ULTRASAT dark or flat calibration frames with the detector maps of ultrasat.detectorModel (no sources).
* __ultrasat.simulateCatalogField__ - Simulate an ULTRASAT tile image of a sky field from a source catalog.
* ultrasat.usim - New 'SaveSrcImage' and 'AddSrcImage': save the noiseless source image of a run with its geometry, and add a saved one to the sources of a later run.
* imUtil.image.sparse2full, imUtil.background.backVar, imProc.background.backVar, pipeline.last.pipes.pipelineI - New 'ExtrapMethod' option: 'linear' extrapolates the background map with the gradient of the last two block centers out to the image edges ('nearest', the default, kept it flat there, up to ~1 ADU off on a sloping sky); with 'linear' the variance is floored at the lowest block variance. pipelineI uses 'linear' for the epochs and the coadds.

## Sasha Krassilchtchikov (2026 Oct 25)

* imProc.mask.maskSaturated - A saturation or non-linearity level that is not a positive number (missing, NaN,
  or a blank keyword that the mex FITS reader returns as 0) counts as missing; new arguments 'DefSatLevel' and
  'DefNonLinLevel' (default [], no fallback) give fallback levels, written to the header when used; before, every
  pixel of the early-2022 raw images with blank SATURVAL/NONLIN was flagged and their photometric calibration
  failed (issue #1452)

* pipeline.last.pipes.pipelineI - Default 'basicCalibArgs' sets the fallback levels to 60000 / 50000 ADU;
  pipeline.generic.basicCalib and pipeline.generic.singleRaw2proc pass 'maskSaturatedArgs' on (issue #1452)

* ultrasat.usim - An empty catalog (0, zeros(0,2), [] or an empty AstroCatalog) gives an image with background
  and noise only (dark and flat frames); 'DarkCurrent' and 'ReadNoise' accept 4738 x 4738 maps (rows = Y), with
  the header keywords DARKMAP / RDNMAP; pixels with zero background are no longer left blank; the defaults are
  unchanged (issue #1450)

## Dana Kovaleva (2026 Oct 24)   

* __ultrasat.simulateRefSet__ - Simulate a set of ULTRASAT reference images.
* __ultrasat.simulateNewSet__ - Simulate a set of ULTRASAT "new" images.

## Sasha Krassilchtchikov (2026 Oct 24)

* ultrasat.usim - New arguments 'ExtLaw' ('CCM89', default, or 'F99') and 'Rv' (default 3.08): the extinction
  law and R_V used to redden the point and the extended sources, written to the header as EXTLAW and EXTRV; with
  the defaults the output is unchanged; F99 is coded for R_V = 3.1 only, so 'F99' needs 'Rv',3.1 (issue #1449)

* ultrasat.simulateGaiaField - 'ExtLaw' and 'Rv' are passed to ultrasat.usim, so any law usim supports can be
  used (before, anything but CCM89 with R_V = 3.08 stopped with an error) (issue #1449)

* imProc.astrometry.astrometryVisitSubImage - If no sub image of the first epoch is solved, the next epochs are
  tried in turn as the reference epoch (new argument 'MaxStartEpoch', default 2) and all the other epochs are
  solved from it; before, all the epochs of such a visit failed (issue #1448)

* __io.files.chooseMatVersion__ - The MAT-file version for saving a struct: '-v7.3' if a variable is estimated
  to be larger than 1.8e9 bytes (the data held in handle objects included), otherwise the requested one
  (issue #1447)

* io.files.saveMat, io.files.saveAsync - Variables over 2 GB are saved as -v7.3 (a dense-field epoch catalog
  failed with "The file could not be closed"); saveAsync saves such a file synchronously; normal visits keep -v7
  (issue #1447)

## Sasha Krassilchtchikov (2026 Oct 23)

* ultrasat.usim - New argument 'ADUOutput' for the ADU image(s) of a single-exposure run: 'threshold' (default,
  unchanged: one 14-bit _ADU.fits with the gain flag in the top bit), 'raw' (_ADU_HI.fits and _ADU_LO.fits, every
  pixel read with each gain) or 'production' (a 13-bit _ADU.fits without the gain bit and an 8-bit _GAIN.fits map
  of the gain used, 1 = low gain) (discussion #1384)

## Sasha Krassilchtchikov (2026 Oct 22)

* ultrasat.usim - New argument 'Vignetting', default 'ELOP': the 2-D map of the obscured part of the aperture
  (ELOP, 2022) replaces the radial obscuration for the sources (a 0-4% change) and scales the zodiacal, Cherenkov
  and stray light by the map over its tile mean (10-14% less light at the far corner); needs
  ObscurationMapELOP.mat in the ULTRASAT data folder, otherwise usim stops with an error; 'none' turns it off
  (discussion #1384)

* ultrasat.lowCountNonLin - No longer a placeholder: Q_out = Q*exp(-D/Q), with one parameter, the charge deficit
  D [e-/pix/frame] (default 15), fitted to the lab photon-transfer curves; usim keeps 'LowCountNonLin' = 'none'
  by default (discussion #1384)

* ultrasat.usim - A source with a non-finite flux is dropped with a warning; a Phoenix star in the empty part of
  the model grid gets the highest log(g) with models at its Teff, and a star outside the grid the nearest edge

* astro.stars.tlogg2picklesClass - The luminosity class is set by log(g) (V >= 3.9 > IV >= 3.5 > III >= 1.5 >
  II >= 1.0 > I) and the nearest-Teff template of that class is used, with all the I-V templates of the library;
  new output field .Fallback; giants with log(g) <= 3 were refused before; about half of the stars get a
  different template

* ultrasat.weightedPSF - The Pickles log(g) grid has one value per luminosity class

* ultrasat.simulateN3, ultrasat.simulateOmegaCen, ultrasat.simulateKeplerField - Read the catalog by its full
  path instead of changing the working folder; simulateN3 no longer raises log(g) to 3

* imProc.background.backVar - 'AddHeaderInfo' = false is honoured (the background keywords were always written);
  imProc.sources.multiIterExtractor 'UpdateHeaderDataBkgVar' now defaults to true, so the headers written by
  default are unchanged (issue #1441)

* catsHTM.catalogs_html - Corrected references and descriptions of several catalogs; exact source counts (the
  totals above 2^24 were rounded)

## Sasha Krassilchtchikov (2026 Oct 21)

* __pipeline.last.insertDB.insertArchiveSourceCatalogs2DB__ - Insert the source catalogs of archived visits into
  the src_visit (coadd) and src_proc (epoch) tables, with the columns of discussion #1411 and the computed columns
  (IDs, row number, jd, bjd and baryvel per source, ingestion time, poisson_bias_mag); per-stage times in the
  output, 'StampStatus', 'DryRun' (discussion #1411)

* pipeline.last.insertDB.discussion2sql - New argument 'TableTag': builds one table of a discussion that proposes
  two tables in one column list (#1411 src_visit/src_proc), with catalog columns, the "Columns added at ingestion"
  table and PARTITION BY (discussion #1411)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB - New field 'Time' of the output (seconds of each stage per
  visit) and new argument 'StampStatus' (default true; false inserts without stamping .status); a text column
  empty in every row of a visit is left to the DB default instead of stopping the insert

* __ultrasat.lowCountNonLin__ - Placeholder for the low-count detector non-linearity (charge trapping), to be passed
  to ultrasat.usim as 'LowCountNonLin'; returns the charge unchanged until the model is chosen

* ultrasat.usim - Background as rates 'Zodi' (or 'model'), 'Cherenkov', 'Stray', 'DarkCurrent'; read-out noise
  ('ReadNoise') and cross-talk ('CrossTalk') are noise terms, no longer background components; new arguments
  'JitterPar', 'LowCountNonLin', 'LowCountNonLinPar', 'DateObs', 'Seed' and 'Verbosity' (default 0: silent);
  per-source PSF rotation (issue #1424); faster spectra, synthetic photometry and PSF weighting; the source PSFs
  as one multi-dimensional AstroPSF in the image orientation; 'NoiseReadout', 'PostModelingFindSources' and the
  'FFTshift' injection removed

* imUtil.psf.specWeight - New argument 'Method': 'interpn' (default) or 'slices' (the same interpolation in radius
  as a weighted sum of two radius slices: same result, much faster, less memory); errors instead of returning
  without a result

* ultrasat.jitter - The blur widths, given for a 300 s exposure, scale as sqrt(Exposure/300) (were linear in the
  exposure); different numbers of sources and PSFs raise an error

* ultrasat.measureLabPSF - Detects the source with Gaussian templates of 0.1-1.5 pix (new argument 'PsfFunPar'),
  suited to the undersampled ULTRASAT PSF, and measures the brightest one; the S/N is computed in an aperture of
  radius R50, S/sqrt(S + pi R50^2 B); new output fields .X, .Y, .FWHM, .X2, .Y2, .XY

## Sasha Krassilchtchikov (2026 Oct 20)

* imProc.quality.noiseExcess - Default 'MaxRatio' 4 -> 2.3: raw images with more than 2.3 times the expected pixel
  noise are rejected (issue #1400)

* imUtil.psf.fwhm_fromMoments - New argument 'Method': 'moment2' (default, as before) or 'moments'
  (imUtil.sources.moments), with 'MaxRadiusM2', 'StampHalfSize' and 'Annulus' (issue #1083)

* pipeline.last.pipes.pipelineI - The check of the background differences between the sub images of an epoch
  (MaxFracGrad) uses the median of the background map instead of the image mean, so one very bright star no
  longer rejects the epoch (issue #1437)

* imProc.sources.multiIterExtractor - 'ReCalcBackIter' lists the iterations k after which the sky of the working
  copy is re-estimated (issue #1095)

* imProc.astrometry.astrometryCore - For an AstroCatalog input: the header is not updated (issue #1440), and the
  reference catalog is queried within at least the bounding radius of the input catalog (issue #1300)

## Dana Kovaleva (2026 Oct 19)  

* __Installer.installCatsHTM__ - Download catsHTM catalogs (HDF5/HTM) from the catsHTM server, each into its own sub-directory of OutDir as on the server; MD5-checked and resumable (issue #1425).
* __Installer.catsHTMList__ - List the catsHTM catalogs that Installer.installCatsHTM can download.
* __PhotCalibTrans.initNormFromData__ - Data-driven start for Norm: predicted counts scale linearly with Norm, so one model evaluation gives Norm0 * median(F_obs/F_pred) over the calibrators (issue #1431).
* __PhotCalibTrans.normFromModel__ - The fitted Norm (effective collecting area, m^2) of a transmission model, found by the handle of its Normalization function; NaN when there is none.
* __PhotCalibTrans.convertLegacyNorm__ - Convert a Norm restored from a header or report written before issue #1431 (dimensionless, relative to LAST's collecting area) to the effective area in m^2.
* PhotCalibTrans, imProc.calib.fitPhotCalibTrans - No geometric collecting area (issue #1431): the fit constrains Aperture x Norm, so Norm is now the effective collecting area [m^2]. The 'Aperture' and 'FluxErrorNorm' arguments are obsolete (accepted and ignored with a log warning). The calibrator spectral error is the relative error of the synthetic flux, propagated from the Gaia XP spectrum through the band of the run. New header keywords: PT_NORMU = 'm2' (headers without it are older, and their Norm is converted on reading; report rows carry NormUnit) and PT_FNORM = Norm / CollectingArea, a dimensionless throughput ('CollectingArea' argument of fitPhotCalibTrans / photCalibTransToHeader, default PhotCalibTrans.CollectingAreaLAST = pi*0.1397^2 m^2; always written, blank when Norm is undefined).

## Sasha Krassilchtchikov (2026 Oct 19)

* __io.files.saveMat__ - Save the fields of a struct as variables of a MAT file and check with whos('-file') that
  every variable was written; a variable too large for '-v7' is saved again as '-v7.3' (issue #1417)

* __pipeline.last.load.loadEpochCatMat__ - Load the epoch catalogs (AstroCatalog) and headers (AstroHeader) of a
  visit, Nepoch x Ncrop, from its proc_Cat/proc_Head MAT files (issue #1417)

* __pipeline.last.disp.ds9_crops__ - Display all crops of an image in one ds9 frame, as a WCS mosaic ('mosaic') or
  stitched by imProc.stack.stitchCrops ('stitch'), and mark the catalog sources by X/Y and by RA/Dec (issue #958)

* pipeline.last.pipes.PipelineDemon - New arguments 'SaveEpochCatFormat' (default "mat"), 'SaveEpochCatMethod'
  ("saveAsync"), 'SaveEpochCatType' ("object") and 'SaveAsyncTimeout' (600 s): the epoch catalogs and headers of
  a visit are written as two MAT files (proc_Cat, proc_Head) instead of 480 proc_Cat FITS files; "fits" gives
  the old output (issue #1417)

* imProc.io.saveProductMat - New arguments 'MatVersion' (default '-v7.3') and 'Method' ('save' | 'saveAsync'),
  and a third output, the Future of a background save (issue #1417)

* io.files.saveAsync - The '-struct' form works; uses backgroundPool if available, else the running process
  pool, else a plain save (issue #1417)

* AstroFileName - "Head" added to the list of products (issue #1417)

* pipeline.last.insertDB.insertArchiveCatalogs2DB - Reads the epoch catalogs from the proc_Cat MAT file when a
  visit has one; new argument 'DryRun' (default false); when it searches for visits itself it now takes the
  HHMMSSv1 directories (it took only v0 ones) (issue #1417)

* pipeline.last.insertDB.insertArchiveImageHeaders2DB - The image_proc headers are read from the proc_Head MAT
  file when a visit has one (new argument 'ProcHeadMat') (issue #1417)

* pipeline.last.queryDB.loadProducts, loadTable, pipeline.last.load.loadVisitCatHdr, findVisits - Read (find)
  the epoch catalogs and headers from the MAT files when a visit has them. loadTable works again (several
  typos fixed), and coadd.zogyD loads the image of the row's crop (issue #1417)

* imProc.stack.coadd_WRobust - New argument 'EqualizeBack' (default false; with SubBack=false only): all images
  are brought to the same (median) sky level before the rejection, so a sky change during a visit no longer
  leaves low pixels in the coadd. Forwarded by pipeline.generic.procCoadd; on in pipelineI (issue #1355)

* imUtil.psf.buildPSF - PSF stars whose stamp sums to <= 0 are dropped before normalizing (they entered the
  stack upside down); their number is returned in Result.NnonPosNorm (issue #1355)

* imProc.stack.coaddHeader - New keyword MAXBCKD: the max - min of the MEDBCK of the coadded images (issue #1355)

* pipeline.generic.procCoadd - 'CorrectVarByNcoadd' is now on by default and multiplies the coadd variance by
  median(CoaddN)./CoaddN (was (mean(CoaddN)./CoaddN).^2, off); 'wrobust' only (issue #1166)

* pipeline.last.pipes.pipelineI - The known-asteroid matching runs after the photometric calibration, so the
  Asteroids.Known magnitudes are calibrated; DistMP becomes the last column of the coadd catalog (issue #1423)

* imProc.io.saveProductStreak - Each AllStreaks entry also has ORIGSEC, LIGHTSEC and CROPID of its crop, so the
  full-frame row is Y + ORIGSEC(3) - 1 (issue #1415)

* imProc.stack.stitchCrops - The astrometric fit of a stitched image is judged crop by crop; L-shaped sets of
  crops were falsely rejected (issue #1432)

* imProc.astrometry.astrometryRefine - For AstroCatalog input, RA/Dec given as header keyword names are ignored
  and the catalog bounding circle is used (issue #1055)

* celestial.coo.boundingCircle - Returns the longitude in [0, 2*pi); the default mex path returned (-pi, pi]
  (issue #1428)

* imUtil.streaks.mex.sliceGaussianProfile_mex, imUtil.streaks.streak_photometry - The slice range of the streak
  ends is clamped to the streak; ends outside it read past the arrays (mex) or failed (issue #1389)

* AstroSpec - The FluxUnits setter converts FluxErr, Back and Cont from their own values; it copied the
  converted Flux into them (issue #1186)

* imUtil.psf.buildPSF, imUtil.sources.moments - A PSF can be built from a cube of cutouts given without X/Y or S/N;
  the S/N of each stamp is then estimated from the flux within 'RadiusPSF' and the annulus noise (issue #1435)

* imProc.astrometry.astrometryCore - New argument 'MaxAstSources' (default 3000): at most this many of the
  brightest sources go into the pattern matching (issue #1400)

## Sasha Krassilchtchikov (2026 Oct 18)

* __pipeline.last.insertDB.discussion2sql__ - Build the ClickHouse CREATE TABLE script from a table-design
  discussion (e.g. #1409 image_visit, #1413 image_proc)

* __pipeline.last.insertDB.insertArchiveImageHeaders2DB__ - Insert the headers of the archived coadd and epoch
  images into the image_visit and image_proc tables, visit by visit, and stamp the visit .status file

* pipeline.last.pipes.pipelineII - New argument 'OrbEl' (default [] = load as before); PipelineDemon passes the
  orbital elements it loaded at start, saving ~0.4 GB and 1-3 s per visit (issue #1392)

* FITS.read1, FITS.writeTable1 - The file is closed when an error occurs (issue #1392)

* io.fits.writeThreadMexFITS, io.fits.DataKeeper - The threaded FITS writer keeps the image until the write has
  finished (it was freed after 30 s) and reports failed writes with the file name (issue #1391)

* pipeline.last.pipes.pipelineI - LEVEL = proc is set in the epoch images before ID_PROC is made; LEVEL and the
  level field of ID_PROC, ID_PROCF, ID_PROCL said raw (issue #1412)

* imProc.streaks.addSkyCoo - Streaks.IsEdge is set from the first/last accepted slice of Streaks.Curve
  instead of the line-segment ends; 'EdgeDist' default 10 -> 20 (issue #1416)

* catsHTM.cone_search - Selects columns only when 'Columns' is given; the PGC galaxy matching of pipelineII
  failed on every visit (issue #1422)

## Dana Kovaleva (2026 Oct 18)  

* __astro.stars.gaia2picklesClass__ - Pickles template per star from Gaia BP-RP, G and parallax, with the luminosity class taken from the star's position in the Gaia CMD.
* __astro.stars.buildLumClassBoundaries__ - Luminosity-class boundaries in the Gaia CMD from PARSEC isochrones, for gaia2picklesClass (the V/III line runs midway across the dwarf-giant gap at red colors).
* __ultrasat.simulateGaiaField__ - Simulate an ULTRASAT tile image of a sky field from Gaia DR3 stars, with Pickles templates chosen from the Gaia CMD.

## Sasha Krassilchtchikov (2026 Oct 17)

* celestial.Kepler.xyz2elements, celestial.OrbitalEl.nu2posOrbitalFrame - Correct for hyperbolic and
  parabolic orbits (gave complex values); elliptic orbits unchanged (issue #1410)

* pipeline.last.pipes.PipelineDemon - New argument 'MaxOrbEccen' (default 1): orbits with this or a larger
  eccentricity are dropped from the known-asteroid matching (issue #1410)

* pipeline.last.pipes.pipelineI - The known-asteroid matching runs per sub image; a failure leaves that sub
  image unmatched and is logged instead of failing the visit (issue #1410)

* imProc.sources.forcedPhot, forcedPhotNew, pipeline.last.phot.forcedPhot - 'UseSourceNoise' default 'off' ->
  'last', so FLUXERR_PSF includes the source Poisson noise; new 'Gain'/'KeyGain' arguments (issue #1408)

* imProc.quality.noiseExcess - The noise ratio is the worst of a grid of boxes, new argument 'Nbox' (default
  [4 6]); [1 1] gives the old centre box. Used by pipeline.generic.prePrep (LAST_issues #242)

## Dana Kovaleva (2026 Oct 17)  

* __astro.stars.bprp2teff__ - Effective temperature and log(g) from Gaia BP-RP, G and parallax, uniformly for all stars.
* catsHTM.cone_search - Each loaded HTM cell is trimmed to the cone before concatenation ('Method','percell', default; 'joined' keeps the original path): about half the peak memory and a third less time for wide cones, identical output. New optional 'Columns' returns only the requested columns, in the requested order (issue #1403).


## Sasha Krassilchtchikov (2026 Oct 15)

* pipeline.last.pipes.PipelineDemon - New argument 'PipelineIIMaxAgeDays' (default Inf): visits older than
  this get pipelineI only. startBatchLASTPipeline sets it to 2 days for v1 production

## Dana Kovaleva (2026 Oct 15)  

* __VO.ZTF.read_ZTF_cat__ - Read a ZTF per-epoch catalog (SExtractor sexcat and/or PSF psfcat) into a LAST-like AstroCatalog/AstroImage (issue #1393).
* __VO.ZTF.read_ZTF_inventory__ - Read an IRSA ZTF inventory CSV and key it by product file name.
* __VO.ZTF.ztf_prop2filename__ - Construct a ZTF per-epoch product file name from its properties (the inverse of VO.ZTF.ztf_filename2prop).
* __VO.ZTF.flags2LastMask__ - Translate SExtractor FLAGS into a LAST bit mask.
* __VO.ZTF.pixScale__ - ZTF plate scale and readout-quadrant size.
* __pipeline.last.quality.fieldCalibrators__ - Expected number of photometric calibrators per crop for every LAST field (measured crop area and calibrator survival fraction).


## Sasha Krassilchtchikov (2026 Oct 14)

* celestial.time.barycentricJD - Correct results for vector input (every correction was divided by ~sqrt(N));
  JD, RA, Dec are scalars or vectors of the same length (issue #1395)

* imProc.stack.stitchCrops - New arguments 'RecoverKeysFromProjName' and 'KeyProjName': NODENUMB, MOUNTNUM,
  CAMNUM missing in old coadds are taken from PROJNAME (issue #1375)

* pipeline.last.reference.buildRefImages - Finds coadds named with a time other than in the DB (issue #1375)

## Dana Kovaleva (2026 Oct 14)  

* __astro.transmission.filterTransmission__ - Tabulated transmission of a named mission/survey band, interpolated onto the requested wavelength grid and zero outside the band; CompositeFun-compatible. 'Source' selects the filter store (AstroTransmission, default, or AstFilter) (issue #1393).
* __PhotCalibTrans.missionDefaults__ - Per-mission calibration conventions (reference spectrum, calibrator magnitude window) in one table: the settings that belong to the instrument rather than to the transmission model.
* imProc.calib.fitPhotCalibTrans, PhotCalibTrans.calibrate - New 'Mission'/'Band' arguments calibrate a non-LAST band with its tabulated filter curve (MissionFunList and the Mission_* optimization sequences), and 'FilterSource' picks the filter store; LAST (the default) is unchanged. Every mission uses the same calibrator window G = [12 16], set by the calibrator catalog (issue #1393).


## Sasha Krassilchtchikov (2026 Oct 13)

* imUtil.image.histAnomaly - New argument 'MaxSky' (default 3000 ADU): above this sky level the check is not
  done and the image is reported good, since on a bright (moonlit) sky the sky gradient splits the sky peak and
  gives false alarms. MaxSky=Inf restores the old behaviour (issue #1179)

* imProc.db.insertCatalog - With the 'native' connector: an empty 'Schema' is no longer passed to the
  connector (every native insert failed), and the numeric columns are cast to the type of their table column
  (Int16, Float32, ...), using the table schema fetched once per call (issue #1396)

* db.mex.ClickHouseClient.insert - With a known table schema, NaN in a non-Nullable Float32/Float64 column is
  stored as NaN; before, any NaN made the column Nullable and the insert was refused (issue #1396)

* startBatchLASTPipeline - v1 production now sets 'InjectTCL2' to true (transient candidates are written to
  the database) and, since Oct 7, 'TransferTransients' to true; both only for visits younger than the demon's
  TransferMaxAgeDays (2 days) (issue #1396)


## Eran Ofek (2026 Oct 11)

* __new package: +ts__ - ts (time series that will replace +timeSeries) - currently both exist.
* __ts.timedelay.lightCurveFitTimeDelay__ - Fit time delay to a light curve with red power spectrum (Springer & Ofek).
* __ts.timedelay.unitTest_lightCurveFitTimeDelay__ - unitTest for lightCurveFitTimeDelay.
* __imUtil.image.rollingShutterTime__ - Correct image time for rooling shutter effects.
* __imUtil.streaks.mex.radonCenter__ - Sum image values along lines passing through the stamp center (Radon).
* __imUtil.streaks.AstroStreak.convert2json__ - Convert AstroStreak object(s) to a JSON string.
* __ts.fitps.lightCurveFitPowerLawPowerSpec__ - lightCurveFitPowerLawPowerSpec - Fit a power-law PSD using a time-domain likelihood.
* __ts.fitps.unitTest_lightCurveFitPowerLawPowerSpec__ - unitTest for lightCurveFitPowerLawPowerSpec
* __ts.fitps.lightCurveFitKalmanDRWPowerSpec__ - lightCurveFitKalmanDRWPowerSpec - Damped-random-walk (DRW) fit via an O(N) Kalman filter.
* __ts.fitps.unitTest_lightCurveFitKalmanDRWPowerSpec__ - unitTest for lightCurveFitKalmanDRWPowerSpec.


## Sasha Krassilchtchikov (2026 Oct 11)

* io.fits.mex.read_image, read_header, read_catalog - The FITS file is closed before any error is raised
  (failing reads left the file open) (issue #1388)

* io.fits.mex.mex_fits_write_image_thread - Frees its buffers when the file cannot be opened or the image type
  is not supported, and reports the failure on stderr (issue #1388)

* imUtil.streaks.mex.sliceGaussianProfile_mex - Memory leak of the per-slice arrays fixed (issue #1388)

* pipeline.last.pipes.pipelineI - The full-frame images are freed after the cut into sub-images, lowering the
  peak memory by about 9 GB (issue #1367)

## Dana Kovaleva (2026 Oct 9)  

* __PhotCalibTrans.fitNormOnly__ - Re-fit the zero point alone after a clipping step dropped the calibrator pool below MinCalibrators: the 8-parameter transmission model is then unsupported (Reduced calibration mode, issue #1381).

## Sasha Krassilchtchikov (2026 Oct 7)

* imProc.match.match2Stars - No longer fails when a sub-catalog has no star near a candidate, or a single pair
  fails the distance threshold; the no-match result is returned instead (issue #1257)

* pipeline.last.pipes.pipelineI - With UseParfor, maskHoles, fwhm and fitPhotCalibTrans now run on the
  parallel workers (pipelineI ~325 -> ~300 s per visit); products unchanged (issue #1256)

## Dana Kovaleva (2026 Oct 7)  

* __pipeline.last.quality.harvestNight__ - Collect per-crop quality metrics from all visit-coadd headers of one observing night, walking every camera directory under a LAST data root.
* __pipeline.last.quality.nightReport__ - One-night quality report as self-contained HTML from the harvestNight table: session summary, median +/- 5-95% metric table, per-camera breakdown, anomaly census, and distribution / run-of-the-night figures.
* __pipeline.last.quality.specDensityMap__ - Spectral-calibrator surface density over the LAST field grid.
* __PhotCalibTrans.blankCalibKeys__ - Assign every calibration keyword blank in advance (issue #1252).

## Sasha Krassilchtchikov (2026 Oct 5)

* __io.files.verifyTextFile__ - Verify that a text file is readable, plain ASCII, within a size bound, contains a
  given string ('MustContain') and that every non-empty line matches a caller-supplied regular expression
  ('LinePattern'). Never throws: it returns OK and a short Reason, so a caller in a service loop can log and
  continue (issue #1376)

* imUtil.image.histAnomaly - With 'HistEdges'=[] (new default) the bin width scales with the sky level
  (new arguments 'BinWidthFrac' 0.01, 'MinBinWidth' 5, 'MinHistMax' 5000); the sky level is the median minus
  the overscan median ('OverscanSec', new) or 'Offset' (new). Explicit 'HistEdges' keep the old fixed
  histogram (issue #1179)

* imUtil.quality.backgroundLevel, imProc.quality.backgroundLevel - New arguments 'RelThresholdBack' (default
  1.2, threshold relative to the image median) and 'MaxThresholdBack' (default 40000); 'RelThresholdBack'=[]
  restores the absolute 'ThresholdBack' (issue #1179)

* pipeline.last.quality.raw - Same relative background threshold, and the overscan median is passed to
  histAnomaly as 'Offset' (issue #1179)


## Sasha Krassilchtchikov (2026 Oct 4)

* Tran2D.fitAstrometricTran - AssymRMS (header AST_ARMS; ErrorOnMean = AST_ERRM) is now the smallest median
  residual among magnitude bins with at least 'MinNperBin' (new, default 3) sources, searched only in the bins
  that start within the brightest 'BrightFrac' (new, default 0.5) of the sources. It was the minimum of the
  extrapolated residual-vs-mag curve: ~20% too low and sometimes negative (issue #1373)

* imUtil.calib.resid_vs_mag - New output fields BinMag, BinMeanResid, BinStdResid and BinN: the magnitude-bin
  table of the 'bin' method (issue #1373)

* pipeline.generic.prePrep - The first ACF FWHM measurement is now made in a cutout really centred on the image
  (the 'ACF_HalfSize' cutout used to land in the corner); if it is outside [MinFWHM, MaxFWHM) it is repeated in
  'CCDSEC2', now [2701 3700 1501 2500] (halfway to the edge, was [1 1000 1 1000]). New argument 'MinFWHM'
  (default 0.7): smaller values are not a reliable measurement. 'MaxFWHM' default 5 -> 6 (issue #1362)


## Eran Ofek (2026 Oct 4)

* __timeSeries.period.cleanPowerSpec__ - CLEAN/prewhitening spectrum for unevenly sampled data.
* __timeSeries.period.unitTest_cleanPowerSpec__ - unitTest for cleanPowerSpec.
* __timeSeries.period.cleanestPowerSpec__ - CLEANest-style spectrum for unevenly sampled data.
* __timeSeries.period.unitTest_cleanestPowerSpec__ - unitTest for cleanestPowerSpec.
* __timeSeries.period.aliasIdentifier__ - Diagnose frequency (alias) ambiguities among periodogram peaks.
* __timeSeries.period.unitTest_aliasIdentifier__ - unitTest for aliasIdentifier.



## Sasha Krassilchtchikov (2026 Oct 3)

* imProc.calib.photometricZP - The Vega-to-AB offsets of the colour bands ('RefColNameMagBands') were taken in the
  order of the offsets table, not of the band columns, so the bands got each other's offsets (issue #1370)

* pipeline.last.pipes.pipelineI - New TableRaw columns, per raw image: NsubNoPSF (sub images without a PSF,
  failed-background ones included), NsubNoSrc (sub images without sources), NsubGood (good sub images) and NsrcSum
  (total number of sources) (issue #1372)

* pipeline.last.pipes.pipelineI - 'MaxFracGrad' default 1.0 -> 1.5; normal visits reach ~1.45 (issue #1372)

* imProc.quality.noiseExcess - 'MaxRatio' default 5 -> 4 (issue #1359)

* __ultrasat.lab.PTCAnalysis.localSpread__ - (Static) pixel-to-pixel spread of a map: the residual to a Block x
  Block median (default 32), with a known per-pixel measurement sigma removed in quadrature (DSNU / PRNU without
  the large-scale structure)

* __ultrasat.lab.PTCAnalysis.accumulateFit__ - (Static) add one ladder step to the running sums of a weighted
  per-pixel straight-line fit

* __ultrasat.lab.PTCAnalysis.solveFit__ - (Static) solve the weighted per-pixel fit, chi2 and residual rms from
  the sums of accumulateFit, with no second pass over the frames

* ultrasat.lab.PTCAnalysis.perPixelFits, stepFixedPattern - Now also work in full mode, streaming one step at a
  time over the whole die (combineSteps not needed, except for 'Select','linlimit')

* ultrasat.lab.PTCAnalysis.badColumns - New arguments 'NoiseMap' and 'RespMap', to run the test on read-noise
  and response maps measured earlier and stored

* ultrasat.lab.PTCAnalysis - Full mode ignored the 'Gain' and 'Orient' properties (it always loaded the high-gain
  half in the DESY orientation)


## Sasha Krassilchtchikov (2026 Oct 2)

* __imProc.quality.noiseExcess__ - Flag raw images with excess pixel-to-pixel (salt-and-pepper) noise: the robust
  noise of adjacent-pixel differences in a central patch, against the noise expected from the sky level, gain and
  read noise; default 'MaxRatio' 5 (issue #1359)

* pipeline.generic.prePrep - New arguments 'NoiseExcess' (default true) and 'noiseExcessArgs': reject frames
  flagged by imProc.quality.noiseExcess; new TableForDB columns NoiseRatio and NoiseRatioOK (issue #1359)

* celestial.coo.proper_motion - NaN parallax is replaced by 1e-4 mas and NaN proper motion and radial velocity
  by 0, so a source without measured motion (e.g., Gaia 2-parameter solutions) keeps its catalog position
  instead of becoming NaN (issue #1369)


## Sasha Krassilchtchikov (2026 Oct 1)

* Tran2D.fitAstrometricTran - New 'MinDof' argument (default [] = the number of parameters per axis, i.e. 20
  sources for poly3): with fewer good sources than Npar+MinDof, AssymRMS and ErrorOnMean are NaN, so an (almost)
  exact fit can no longer win the candidate selection of imProc.astrometry.astrometryCore (issue #1366)

* AstroWCS.populateSucess - New 'MinNgood' argument (default 20): a WCS fitted with fewer sources is not a
  success (issue #1366)

* tools.interp.interp1crossVal - The monotonic envelope is now a running min/max, so a bumpy (e.g. defocused,
  ring-shaped) profile no longer returns a crossing at 0; a vector that never crosses returns the end position
  (issue #1364)

* pipeline.last.pipes.pipelineI - A coadd with sources whose astrometry failed (no RA/Dec) keeps its image but its
  catalog is dropped, instead of aborting the visit; reported in the new Status.CoaddNoWCS (issue #1364)

* pipeline.last.pipes.pipelineII - New coadds without a catalog are skipped and counted in the new
  Status.NnoCatalog (issue #1364)

* __ultrasat.lab.PTCAnalysis.budgetCurve__ - (Static) per-pixel noise budget and SNR against charge, in electrons,
  from plain scalars; the formula shared by noiseBudget and later re-evaluations

* ultrasat.lab.PTCAnalysis.noiseBudget - Only a positive charge threshold removes charge: the collected charge is
  Q - max(T,0) (was max(Q-T,0), which overstated the limiting signal of setups with a negative threshold)

* ultrasat.lab.PTCAnalysis.zeroNoiseStats - Now also works in full mode (the whole die); new argument 'Maps'
  (default false) returns the per-pixel Bias, Sigma and SigmaRaw maps

# Sep 2026

## Sasha Krassilchtchikov (2026 Sep 30)

* __imProc.cat.coneCovers__ - Check whether a raw catalog cone (the 4th output of
  imProc.cat.getAstrometricCatalog) covers a circle on the sky (issue #1348)

* __imProc.cat.findCone__ - Find, among raw catalog cones, one of the same catalog that covers a circle on the sky,
  so that it can be reused instead of a new catalog query (issue #1348)

* imProc.cat.getAstrometricCatalog - New 4th output RawCone (the raw catalog cone, before any cut or proper
  motion) and new arguments 'Cone' (cut a given raw cone instead of searching), 'RawConeRadiusFactor' and
  'RawConeCols'; after the proper motion the Epoch column is set to EpochOut (issue #1348)

* imProc.astrometry.astrometryCore, astrometryRefine, astrometrySingleImage, astrometryAllSubImage,
  astrometryVisitSubImage - New 4th output: the raw Gaia cone(s), computed only when requested (issue #1348)

* imProc.astrometry.astrometryRefine, pipeline.generic.procCoadd - New 'AddColorRefCat' argument
  ('astrometric' | [] | AstroCatalog per sub image): the reference catalog of the colour (issue #1348)

* imProc.calib.photometricZP - New arguments 'GaiaCone' (cut the reference from a covering raw cone) and
  'EpochOut' (apply the proper motion; empty - not applied, as before) (issue #1348)

* imProc.sub.smearTemplate - New arguments 'StarCone' and 'StarProperMotion' for the star selection (issue #1348)

* pipeline.last.pipes.pipelineI - New argument 'RefCatName' (default 'GAIADR3'), one reference catalog for the
  whole visit; new 8th output GaiaCone and arguments 'GaiaConeRadiusFactor' (1.35) and 'GaiaConeCols': the
  colour reuses the astrometry's Gaia cone instead of a new query (issue #1348)

* pipeline.last.pipes.pipelineI - When no sub image of the visit is solved and the mount pointing is far from the
  FIELDID grid centre, the astrometry is retried once at the grid centre (new header keys AST_RTRY, AST_HOFF;
  new argument 'AstRetryFieldID'); new Status.NnoWCS with the failed sub images per crop (issue #1350)

* pipeline.last.pipes.pipelineII - New arguments 'GaiaCone' (reuse pipelineI's cones; default [] - search as
  before) and 'GaiaProperMotion' (default true); the reference catalog is taken from the New images' AST_CAT
  (issue #1348)

* pipeline.last.pipes.pipelineII - New argument 'DumpComplexPath' (default '' - off): a sub image whose ZOGY D
  or Pd comes out complex is saved there for offline replay (issue #1360)

* lcUtil.positionDrift - New argument 'MinFracEpoch' (default 0.5): only sources measured in at least half the
  epochs are used, so hot pixels chained into short tracks no longer bias the drift; NaN shifts when no source
  qualifies (issue #1361)

* imProc.match.match2Stars - The unused 'StarCatName' argument was removed

* pipeline.last.pipes.PipelineDemon - New argument 'SendSlackAlerts' (default false): Slack transient alerts
  are off by default

* __ultrasat.lab.PTCAnalysis.rawColGeom__ - Raw readout-column index per image row / column of the stored image

* __ultrasat.lab.PTCAnalysis.badColumns__ - Flag and mask the bad raw readout columns: excess read noise, or a dead
  or weak light response

* __ultrasat.lab.PTCAnalysis.zeroNoiseStats__ - ZE frames: bias common mode, fixed pattern, read noise and its
  intrinsic pixel-to-pixel spread

* __ultrasat.lab.PTCAnalysis.perPixelFits__ - Weighted per-pixel ladder fit, with the analytic fit noise of every
  parameter removed from the pixel-to-pixel spread

* __ultrasat.lab.PTCAnalysis.stepFixedPattern__ - Fixed-pattern non-uniformity (PRNU / DSNU) of every ladder step,
  with the temporal noise removed

* __ultrasat.lab.PTCAnalysis.perPixelThreshold__ - Per-pixel charge thresholds and dark current, with the fit noise
  propagated and removed from their spread

* __ultrasat.lab.PTCAnalysis.noiseBudget__ - Noise budget and SNR curve of one setup, per pixel, in electrons

* __ultrasat.lab.PTCAnalysis.varSpread__ - (Static) intrinsic pixel-to-pixel spread of a per-pixel variance
  estimate (chi2 deconvolution)

* __ultrasat.lab.PTCAnalysis.paramSpread__ - (Static) intrinsic pixel-to-pixel spread of a fitted parameter, with
  the fit noise removed

* imUtil.calib.resid_vs_mag - When the binning gives fewer than two magnitude bins (magnitudes spanning less than
  1.5 BinSize), the mean and std of the residuals are taken over all sources instead of crashing in interp1;
  empty input returns empty outputs (issue #1365)

* Tran2D.fitAstrometricTran - AssymRMS is NaN, not empty, when no source survives the fit (issue #1365)

## Sasha Krassilchtchikov (2026 Sep 29)

* imProc.quality.updateProcStatus - four new status bits (NO_RELZP, NOT_GOOD, FEW_SRC, HIGH_BKGRAD); the
  per-epoch quality flags are now passed in as optional arguments, NO_BKG also covers a failed background
  estimation, and PSTATUS is written as an integer card (issue #1318)
* pipeline.last.pipes.pipelineI - the PSTATUS processing-status bit mask is written into every epoch and
  coadd header at the end of the visit (issue #1318)

* __imProc.cat.catalogNameStr__ - Return the name of a reference catalog, given by name or as an AstroCatalog, as
  a string for header keywords (AST_CAT, PT_CAT, PH_CAT) (issue #1347)

* imProc.astrometry.astrometryCore, astrometryRefine, imProc.calib.photometricZP,
  PhotCalibTrans.photCalibTransToHeader, imProc.calib.fitPhotCalibTrans - The reference catalog is written to the
  header: AST_CAT, PT_CAT, PH_CAT; imProc.cat.getAstrometricCatalog stamps the catalog name in Result.Name
  (issue #1347)

* Gaia EDR3 -> DR3 - The remaining GAIAEDR3 defaults are GAIADR3 (singleRaw2proc, procMergeCoadd,
  astrometrySubImages, astrometryCheck), the MergedCat bit label is 'GAIA-DR3', and VO.TopCat's "GAIA-DR3" entry
  points to gaiadr3.gaia_source (issue #1347)

* VO.TopCat - A table name is double-quoted only when ADQL needs it, so schema.table names such as
  gaiadr3.gaia_source work again (issue #1351)

* pipeline.generic.procCoadd - The WCS-fallback registration uses the reference image, not its AstroWCS
  (issue #1353)

* AstroFileName.reorderEntries - JD is subset with the files when it holds one value per file (issue #1356)

* pipeline.last.archiveMaintenance.cleanVisitsVer - New default method 'keepLatest' (keep the highest version of
  each visit), 'removeNon1' added, version parsed from the directory name only, DryRun default true (issue #1357)

* pipeline.last.reference.buildRefImages - Works with RefID given as a column vector (issue #1349)

* imProc.match.match_catsHTM_multiInsertFlag - Retired to image/obsolete (an unfinished draft that did not parse;
  use imProc.match.match_catsHTMmerged)

## Sasha Krassilchtchikov (2026 Sep 28)

* tools.find.groupCounter - A group is a maximal run of +1 counter steps (equal counters no longer form a group)
  (issue #1342)

* AstroFileName.groupByCounter - A group never spans a change of FieldID (issue #1343)

* lcUtil.zp_meddiff - Returns a NaN ZP (and Nsrc=0) instead of crashing when no epoch qualifies; lcUtil.relZPfit
  does not apply an all-NaN ZP (issue #1339)

* imProc.sub.findTransients - A blank/NaN LIMMAG no longer defines the chi2 magnitude bins (issue #1346)

## Eran Ofek (2026 Sep 27)

* __imProc.quality.updateProcStatus__ - Update the PSTATUS (processed status) bit mask in image headers.
* __imUtil.poissNoise.poissThresholdPanjer__- Threshold of a linear filter under Poisson noise, using the Panjer recursion.
* __imUtil.poissNoise.poissThresholdFFT__ - Threshold of a linear filter under Poisson noise, using the FFT (characteristic-function) method.
* __imUtil.poissNoise.poissThresholdSimulations__ - Threshold of a linear filter under Poisson noise, estimated from simulations.
* __imUtil.poissNoise.unitTest_poissThreshold__ - Unit test for the Poisson-noise false-alarm threshold functions.


## Sasha Krassilchtchikov (2026 Sep 27)

* pipeline.last.pipes.PipelineDemon - 'DBConnector' default is 'native' (ClickHouse client to DbHost:DbPort); a
  DB outage is logged and the demon runs without a DB

* db.Db.connectLASTdb - The java branch honours the 'Host' argument

## Sasha Krassilchtchikov (2026 Sep 26)

* imProc.sources.multiIterExtractor - a new catalog column SN_ITER1: the S/N of the first-iteration matched-filter image, maximum within 1 pix of XPEAK/YPEAK (for MITER>1, SN_ITER1/SN > 2 marks a likely residual of a PSF-subtracted galaxy (issue #1113))
* pipeline.last.pipes.pipelineI - SN_ITER1 is also carried into the MergedMat product (Args.MatchedCols) 

## Sasha Krassilchtchikov (2026 Sep 24)

* __pipeline.last.pipes.PipelineDemon.readCalibFrames__ - read raw dark/flat frames into an AstroImage: .fz/.gz frames are read with the mex reader and the stale tile-compression and CHECKSUM/DATASUM keywords are removed (issues #1323, #1324).

## Sasha Krassilchtchikov (2026 Sep 23)

* __AstroFileName.selectByPropVal__ - select file names by comparing a property with a value (ported from FileNames, issue #1315).

* imUtil.psf.pseudoFWHM - widths are taken from interpolated level crossings and no longer quantized to whole pixels (issue #1310).

## Dana Kovaleva (2026 Sep 23)   

* __imProc.cat.usableColor__ - Return a source's color based on the Gaia match: the gate for the nearest-neighbor color of imProc.cat.addColor (issue #1306).

## Dana Kovaleva (2026 Sep 21) 

* __imProc.cat.starsSpatialDensity__ - Quantiles of the per-bin source counts on an NbinX x NbinY grid over the image: a smooth field gives close quantiles, a localized overdensity (artifact clump, ghost halo) separates them (issue #1274).
* __PhotCalibTrans.evalColorTermDelta__ - DeltaMag at one or more slope offsets (alpha - RefSpecSlope).

## Eran Ofek (2026 Sep 18)

* __astro.accretion.accDisk<various functions>__ - functions to calculation accretion disks proerties.

## Sasha Krassilchtchikov (2026 Sep 16)

* __ultrasat.lab.PTCAnalysis__ - a class reproducing the DESY PTC / dark-current / threshold analysis of one lab device, per gain half, with fits, plots, a summary and FITS export (issue #1283)

* __ultrasat.lab.writeFITS__ - Export the DESY lab TIFF frames of one device as FITS files, one per gain half (issue #1283)

* io.files.moveFiles - New Ok and Msg outputs with the per-file move status, and an 'ErrorOnFail' argument (default true, as before; false reports failures in Ok/Msg and moves the remaining files) (issue #1286).

## Dana Kovaleva (2026 Sep 16)  

* __imProc.calib.applyColorTerm__ - Apply the per-star color correction to calibrated magnitudes: the zero point is built from ONE reference spectrum, so a star of different spectral slope is mis-calibrated by an amount that grows with airmass (issue #1287).
* __PhotCalibTrans.evaluateColorTerm__ - Measure the image's photometric sensitivity to the reference-spectrum slope by re-evaluating the fitted model at a second slope.

## Dana Kovaleva (2026 Sep 15)  

* __imProc.cat.addColor__ - Cross-match a source catalog against Gaia and attach, for the nearest match, the requested Gaia columns, its separation and a neighbor count.

## Sasha Krassilchtchikov (2026 Sep 15)

* __io.tiff.read1__ - Read one page of a TIFF file, in its native class and TIFF row order, with optional CCDSEC (partial read) and FlipUD, returning a FITS-style header (issue #1283)

* __io.tiff.readHeader1__ - Build a FITS-style 3-column header (NAXIS*, BITPIX, NPAGES, TIFFPAGE, COMPRESS, PHOTOMET,
  ORIGFILE, FILEDATE in UTC, SOFTWARE, DATE-OBS/IMGDESC when the tags exist) from the metadata of a TIFF file

* ImageIO.read1 - Files with a .tif/.tiff extension are dispatched to io.tiff.read1 (HDU is the page, CCDSEC and
  ReadData=false honoured), so AstroImage('*.tif') now carries a header; other non-FITS formats still go through imread

* __ultrasat.lab.readPTC__ - Read the TIFF frames of a DESY lab PTC test of one device into an AstroImage array, with LOTID/WAFERID/DEVICE/FRMTYPE/STEP/FRMINDEX/EXPTIME/INTENS/DATE-OBS and configuration keys taken from the sidecar files; also returns a per-frame inventory table and the parsed sidecars

* __ultrasat.lab.readResult__ - Parse a DESY lab *_Result.txt file into an Info structure, a table of test results
  and a Trailer structure

* __ultrasat.lab.readLog__ - Read a DESY lab test log (Time, ID, Text) into a table

* __ultrasat.lab.readPTCConfig__ - Read a DESY lab PTC_Config.xlsx Key|Value sheet into a structure, with decimal-comma numbers and [N]{...} lists converted to numeric

* __ultrasat.lab.parseFrameName__ - Parse a DESY frame name into Lot, Wafer, Device, Test, Step, FrameType and FrameIndex

## Dana Kovaleva (2026 Sep 13)

* __imProc.calib.snChi2__ - Estimate the systematic floor of the PSF-fit chi2 and write it to the header as SNCHI2 (issue #1271).

## Eran Ofek (2026 Sep 13)
* __imUtil.psf.psf2mtf__ - Convert a PSF to MTF and OTF


## Dana Kovaleva (2026 Sep 12)

* __pipeline.last.reference.rebuildRefProducts__ — Rebuild reference-image products (background, PSF, catalog, PH_ZP/PT_ZP calibration) with the v1 chain. 

## Sasha Krassilchtchikov (2026 Sep 10)

* __imProc.cat.shiftXY__ - Shift the X/Y coordinate columns of a catalog by a constant offset. 
  Accepts an AstroCatalog, an AstroTable or an AstroImage and its subclasses (AstroDiff/AstroZOGY shift their
  CatData), singly or as an array, with a scalar shift or one shift per element.

## Eran Ofek (2026 Sep 9)
* __tools.math.fit.fitLineErrXY__ - Fit a straight line with Gaussian errors in X and Y using full LogLikelihood.

## Sasha Krassilchtchikov (2026 Sep 7)

* imUtil.trans.mex.shift_lanczos3 - The interpolation taps are normalized, so that the kernel conserves flux
  (issue #1258). The raw Lanczos-3 taps do not sum to unity for a general fractional shift, which cost up to 1.1%
  of the flux per half-pixel shift and left a photometric error depending on the sub-pixel phase.

* imProc.sources.forcedPhotNew, imProc.sources.multiIterExtractor, pipeline.last.pipes.pipelineII - The PSF fit
  shifts the model with the FFT again ('ShiftMethod','fft'), measured against known truth to be unbiased where
  lanczos3 costs about 1 mmag and grows with the sub-pixel offset (issue #1258). imUtil.psf.buildPSF and the mask
  shift in imUtil.sources.aper_phot_cube_interp deliberately keep lanczos3.

## Sasha Krassilchtchikov (2026 Sep 5)

* imUtil.psf.buildPSF - The weight cube follows Args.ShiftMethod like the data cube, so that one call no longer
  mixes two interpolation kernels (issue #1258).

* imUtil.sources.aperPhotCube - The 'SubPixShift' default changes from 'fft' to 'lanczos3' (issue #1258).

## Sasha Krassilchtchikov (2026 Sep 2)

* pipeline.last.pipes.pipelineII - The PSF-fit method is chosen explicitly through a new 'PsfPhotMethod' argument,
  default '2DGN', instead of inheriting imProc.sources.psfFitPhot's 'legacy' default (issue #1259).

# Aug 2026

## Sasha Krassilchtchikov (2026 Aug 27)

* __imUtil.psf.combinePSF__ - Combine a set of PSF stamps into a single weighted-mean stamp (issue #1233).
  Each input is normalized first, so that stamps carrying different total fluxes contribute according to the
  requested weights only; the variance is propagated as that of a weighted mean, Var = sum(W_i^2*Var_i).

* __PhotCalibTrans.nanFillMagCols__ - NaN-fill the MAG_*/MAGERR_* columns of an uncalibrated catalog (issue #1161),
  so that a crop or epoch whose photometric calibration did not run does not ship instrumental magnitudes under
  calibrated column names.

* imProc.stack.stitchCrops - New 'PSFMethod' argument, 'none' (default, as before) | 'central' | 'wmean', which
  propagates the PSF of the crops to the stitched image (issue #1233). 'central' copies the AstroPSF of the crop
  nearest the centre; 'wmean' combines the crop PSFs weighted by the area each contributes, through
  imUtil.psf.combinePSF. pipeline.last.reference.buildRefImages gained its own 'PSFMethod', default 'wmean'.

## Sasha Krassilchtchikov (2026 Aug 26)

* __pipeline.last.quality.raw__ - Measure quality metrics of LAST RAW images and flag anomalous frames (issue #1228).
  Per image: ACF FWHM [pix], background and variance of the light region and of the overscan, and the derived
  background/variance anomaly flags.
* __pipeline.last.quality.removeRaw__ - Remove LAST RAW images selected by quality cuts, with a dry run option
  (issue #1228). Consumes the table produced by pipeline.last.quality.raw. 

## Dana Kovaleva (2026 Aug 26)  

* __pipeline.last.quality.photCalib.compareRMS2MagErr__ - Per-source light-curve RMS (plain and robust) against the catalog magnitude error, to validate the aperture-photometry error formula (issue #1134).


## Dana Kovaleva (2026 Aug 25)

* __imProc.cat.addPrimary__ - Add a 'primary' ownership column to catalogs of overlapping image crops: 1 for the copy whose
  exact X,Y is inside the crop's UNIQSEC, 0 for the duplicates (issue #1180)
* __pipeline.last.quality.masks.overlapFlagTally__ - Tally the 'Overlap' mask bit over RA/Dec cross-matched source pairs of
  neighbouring crops (both/one/neither, pooled per interface and visit)
* __pipeline.last.quality.masks.compareMaskToSection__ - Pixel check of a geometric mask bit against its header section
  (flag_ccdsec prediction vs actual mask; 'UNIQSEC' or 'EXCLSEC')


## Sasha Krassilchtchikov (2026 Aug 24)

* __imProc.background.isFailedBack__ - Check which elements of an object have a failed background estimation
  (issue #1226). The failure is recognized from the NaN fill left in Back/Var by imProc.background.backVar, so it
  is visible to callers that pass subsets or single elements, for which backVar's own index output is unusable.

* __imProc.cat.fillEmptyCatColumns__ - Give the column-less catalogs in an object the column set of the others
  (issue #1226). An image that extracted no sources has a catalog with neither rows nor columns, which cannot be
  written as a FITS binary table; with columns and no rows it is a valid product recording that nothing was found.

* __imUtil.background.backDictionary__ - Dictionary of background/variance estimation methods and their uint8 codes
  (issue #1223), for the BCKMTHD/VARMTHD header keywords and the data base. Codes are allocated in blocks and are
  never reused: 1-9 joint background+variance functions, 10-19 mex implementations, 20+ the options of
  imUtil.background.backgroundOption.

* imProc.background.backVar - The BCKMETH keyword is replaced by the coded BCKMTHD/VARMTHD keywords, which record
  the background and the variance method separately through imUtil.background.backDictionary (issue #1223).

## Eran Ofek (2026 Aug 24)

* __telescope.geometry.vignettingCircFilter__ - Calculate geometrical vignetting due to a circular filter.
* __telescope.geometry.vignettingRectFilter__ - Calculate geometrical vignetting due to a rectangular filter.

## Dana Kovaleva (2026 Aug 23) 

* __imProc.psf.visitWingProfile__ - One visit-level PSF wing SHAPE profile per crop from bright stars, replacing the per-epoch wing re-estimation (phase 1 of the single-PSF scheme).

## Dana Kovaleva (2026 Aug 16) 
* __catsHTM.catalogSignature__ - computes a fingerprint of the catalog's current build (hashes for number of rows, ColNames, documented checksum)
* __catsHTM.checkCatalogSignature__ - reads summary of catalog's fingerprint and defines whether it changed and how (whether pointers remain valid)

## Eran Ofek (2026 Aug 12)

* __imUtil.agis.*__ - AGIS astrometric solver (several functions)

## Dana Kovaleva (2026 Aug 12)  

* __PhotCalibTrans.evaluatePhotZP__ - Photometric zero point of the image at its center -> Obj.PhotZP: the magnitude of a source whose total flux over the full exposure is 1 count.
* __PhotCalibTrans.fluxToMag__ - Flux -> magnitude dispatching on MagType: 'lup' (luptitude, finite for negative flux) or 'mag' (NaN for Flux<=0), with the shared Flux0 = 10^(0.4*ZP).


## Dana Kovaleva (2026 Aug 9) 
* PhotCalibTrans.calcAperCorr - Positional fitting mode added (uses imUtil.calib.fitPositionalDiff)
* __PhotCalibTrans.applyAperCorr__ - Applies the aperture correction to a catalog 
* __PhotCalibTrans.aperCorrToHeader__ - Writes median aperture correction and/or bilinear coefficients to the FITS header
* __PhotCalibTrans.evalAperPos__ - given polynomial coefficients and CCDSEC, reproduces the bilinear aperture correction at (X,Y) 
* __PhotCalibTrans.fluxCol2AperCorrKeys__ - Maps a flux column name to respective aperture correction header keyword set
* __PhotCalibTrans.aperTag2MagCol__ - Maps an aperture tag ('A1', 'PS') to its respective magnitude column name
* __pipeline.last.quality.photCalib.plotAperCorrPositional__ - (optionally) fits and visualizes per-crop positional aperture correction
* __pipeline.last.quality.photCalib.mapAperCorrGradients__ - full-frame map vizualization for positional aperture correction 
* __PhotCalibTrans.applyCalibQuality__ - Apply per-source quality cuts to a calibrator-candidate table
* __PhotCalibTrans.auditCalibCandidates__ - Pre-filtering of doubtful calibrator candidates based on characteristics in Gaia and LAST
* __PhotCalibTrans.findCalibCandidates__ - Find candidate calibrators in a catsHTM catalog
* __imProc.cat.joinCropsToCatalog__ - Build a single full-frame AstroCatalog from an N-crop AstroImage array with overlap dedup 
* __pipeline.last.load.hdToTable__ - Flatten an extractHeaderData struct plus its filename grid into a one-row-per-file table (header sweep -> CSV).


## Dana Kovaleva (2026 Aug 6)
* __catsHTM.renameCat__ - Rename a catsHTM catalog in place (file renames + rewrite internal HTM dataset name)
* __catsHTM.insertColumns__ - Append one or more columns to a catsHTM catalog in a single pass


## Dana Kovaleva (2026 Aug 3)
* __catsHTM.crossIDCatsHTM__ - Build a cross-identification index table between an anchor catsHTM catalog and all/selected others over a field.
* __catsHTM.gatherCrossIDData__ - Materialize a crossIDCatsHTM index T into a per-source data table.
* __catsHTM.sourcePointer__ - the source's stable storage address (HTM leaf-cell id + row-in-cell) from (CatName, RA, Dec).
* __catsHTM.catRowID__ - collapses the pointer pair (HTM leaf-cell id + row-in-cell) into per-catalog unique scalar index.
* __catsHTM.catRowID2Pointer__ - inverse to catsHTM.catRowID (converts (CatName, CatRowID) to [CellID, RowInCell]).
* __catsHTM.gatherByPointer__ - reads the cell rows addressed by pointers (grouped by cell). 

## Dana Kovaleva (2026 Aug 2)  

* __pipeline.last.quality.photCalib.overlapPairStability__ - Per-source epoch-to-epoch stability of the sources shared by two neighboring crops, in three scenarios (crop A only, crop B only, random per-epoch pick), to expose inter-crop calibration drift.
* __pipeline.last.quality.photCalib.overlapPoolStability__ - overlapPairStability pooled over every crop interface of the tiled focal plane (LASToverlaps), with the three-scenario STD-vs-magnitude plot.


## Eran Ofek (2026 Aug 1)

* __celestial.healpix.statHealpix__ - Calculate statistics of values in healpix.


# Jul 2026

## Dana Kovaleva (2026 Jul 30)  

* __pipeline.last.quality.masks.plotOverlapFlagHist__ - 1D histograms of a chosen field (default XFULL, YFULL) for the overlapFlagTally source pairs, split by Overlap-flag category (both / one / neither).
* __pipeline.last.quality.masks.plotOverlapFlagSources__ - Scatter of the overlapFlagTally matched sources colored by Overlap-flag category, in sky (RA/Dec), crop-pixel (X/Y) or full-frame (XFULL/YFULL) coordinates.
* __pipeline.last.quality.photCalib.diffPhotStabilityHeatmap__ - Pixel-wise difference or ratio of two plotPhotStabilityXY heatmaps (structs or saved .mat files).

## Dana Kovaleva (2026 Jul 27)  

* __pipeline.last.quality.photCalib.plotPhotStabilityXY__ - 2D focal-plane map of per-source photometric scatter: each source at its median (X,Y), color-coded by its epoch-to-epoch STD.
* __pipeline.last.quality.photCalib.stabilityAllCrops__ - One MatchedSources per crop over the same set of visits (epochs matched within the crop): the per-crop analogue of stabilityN3.
* __pipeline.last.quality.photCalib.plotCurvesMS__ - Overlay per-source curves of ANY MatchedSources quantity against ANY per-epoch quantity (airmass, JD, hours, or any MS column), gated by epoch count and by a median window on a selection field (was plotMagAirmass -> plotMagCurves).

## Dana Kovaleva (2026 Jul 22)  

* __pipeline.last.quality.LASToverlaps__ - The crop-pair (neighbor interface) index table of LAST's 24-crop focal plane; 'new' (current) and 'old' (pre-2025) tilings.
* __pipeline.last.quality.photCalib.batchOverlapSources__ - Bulk overlap-source comparison across many coadd visits: loads the crops, per-crop calibrates them, runs overlapSources, and aggregates per interface and per visit.
* __pipeline.last.quality.photCalib.plotPhotStabilityMap__ - Per-source photometric scatter versus detector position as two 1D marginal panels (std-vs-X, std-vs-Y) with a binned-median band.
* __pipeline.last.quality.photCalib.report2table__ - Flatten a batchPhotCalibTrans Report struct array into a table, with the Tran2D Chebyshev coefficients expanded one per column.

## Dana Kovaleva (2026 Jul 16)  

* __pipeline.last.quality.photCalib.bulkCalibrate__ - Bulk-calibrate LAST coadd catalogs and write the calibrated catalogs as FITS with the header preserved; resumable (skips existing outputs unless 'Force').
* __pipeline.last.quality.photCalib.stabilityN3__ - Photometric stability over a set of calibrated catalogs: glob, header pre-pass (FWHM and airmass cuts), cross-match, per-source statistics and binned trends.
* __pipeline.last.quality.photCalib.plotCalParams__ - Scatter any calibration quantity against another with a binned median and an optional Q1-Q3 or MAD band; input may be a fitPhotCalibTrans CalibTrajectory, a table or an AstroCatalog.
* __PhotCalibTrans.calibrateCropFromJointFit__ - Apply a joint (full-frame) fit, whose Tran2D lives in XFULL/YFULL, to one crop's own native catalog.
* __PhotCalibTrans.cloneTransModel__ - Independent clone of a CompositeFun transmission model (CompositeFun is a handle class and not Copyable, so a copied PhotCalibTrans would share it).


## Eran Ofek (2026 Jul 16)

* __tools.math.matrix.blockCirculant__ - Generate a right block-circulant matrix from blocks.
* __imUtil.properSub.properSubtractionLinear__ - Proper image subtraction (ZOGY) as a real-space weighted linear system.


## Sasha Krassilchtchikov (2026 Jul 15)

* __celestial.polygon.checkPolygonCoverage__ - Check whether a set of sky polygons provides sufficient coverage (def. 99.9%) of a reference sky polygon by one of two methods: rasterizing to healpix (more robust, based on celestial.healpix.mex.rasterize_polygon) or analytic calculation of the overlap area (faster, based on celestial.polygon.areaPolyIntersection, for convex polygons only) 

## Dana Kovaleva (2026 Jul 13)  

* __pipeline.last.quality.photCalib.batchPhotCalibTrans__ - Multi-config PhotCalibTrans campaign over the coadds beneath a path: discovers visits (24 crops each) and runs every (RunMode x OptSeqName) combination, one Report row per config.
* __pipeline.last.quality.photCalib.plotResidualsFromReport__ - Residuals-vs-X plot pooling every surviving calibrator from the CalibTrajectory snapshot of each selected Report row.
* __pipeline.last.quality.photCalib.plotResidualsEvolutionFromReport__ - Stage-evolution of the quality metrics along the CalibTrajectory (post-stage snapshots), one curve per requested quantity.
* __pipeline.last.quality.photCalib.rebuildPCFromReportRow__ - Reconstruct a PhotCalibTrans (TransModel, Tran2DObj and observation metadata) from one row of a batchPhotCalibTrans Report.
* __PhotCalibTrans.absorbTran2DCenterIntoNorm__ - Post-fit relabelling of the (Norm, Tran2D-DC) gauge freedom so that Tran2D at the field center is 0 and the offset sits in Norm.

## Dana Kovaleva (2026 Jul 6) 

* __astro.transmission.atmParFromAirmass__ - Degree-2 polynomial fits of the median atmospheric parameters versus AIRMASS (from 835 LAST visits, airmass 1.28-1.92): physics-based initial values.


## Eran Ofek (2026 Jul 5)

* __imUtil.background.mex.backBertinLowerRMS__ - Mex function to calculate the background and variance of an image using the SExtractor/Bertin method, with the variance from the lower-side RMS.
* __imUtil.patternMatch.matchPatternPairs__ - Match two catalogs related by unknown shift+rotation(+flip) using pair voting.
* __imUtil.properCoadd.properCoaddLinear__ - Proper image coaddition (Zackay & Ofek 2017) as a real-space linear system.
* __astro.dispersionMeasure.ne2025__ - Galactic free-electron dispersion measure from the NE2025 model.
* __imUtil.calib.fitPositionalDiff__ - Fit a positional difference model as a function of X,Y.
* __celestial.polygon.areaPolyIntersection__ - Calculate the intersection area of convex spherical polygons.
* __celestial.polygon.mex.areaPolyIntersection__ - Mex for calculating the intersection area of convex spherical polygons.
* __imUtil.properCoadd.properCoaddFFT__ - Proper coaddition of images in a cube (self-contained, convention-pinned).
* __plot.plotImagesGrid__ - Plot a cell array of images in a rectangular grid.


## Sasha Krassilchtchikov (2026 Jul 1)

* MsgLogger - augmented MsgLogger with a SuppressDispLevel property allowing to write messages to the log file, but not to the terminal 

* pipeline.last.reference.buildRefImages - added an option to make a reference-like deep image at any given sky point (or a set of images for a list of points) and of a requested size (in LAST pixels)

# Jun 2026

## Dana Kovaleva (2026 Jun 28)

* __VO.prep.GAIA.dr3.buildGaiaClassprobHTM__ - Build a local catsHTM of Gaia DR3 classprob from a pre-downloaded VOTable
* __VO.prep.GAIA.dr3.mergeGAIADR3spec__ - Append selected Gaia DR3 columns to GAIADR3spec in one pass
* __VO.prep.GAIA.dr3.checkGAIADR3specMerge__ - Post-merge sanity check: non-NaN fraction of the appended Gaia columns
## Dana Kovaleva (2026 Jun 28)   [APPEND]
* __PhotCalibTrans.plotCalibratorWeightHist__ - Histogram of the calibrator weights aggregated over crops.
* __PhotCalibTrans.resolveOverlay__ - Extract X / Y / UsedFlag from a SourceData catalog for the plotZPMap overlay.

## Eran Ofek (2026 Jun 28)

* __imUtil.psf.wingsFix__ - Fix PSF wings using various methods.
* __imProc.psf.aperFrac__ - Calculate fraction of light within aperture in PSF, and write to header. 
* __imUtil.background.mex.backBertin__ - Calculate the background and variance of an image using the SExtractor/Bertin method.


## Sasha Krassilchtchikov (2026 Jun 28)

* __celestial.healpix.pixCoversPolygon__ - given a sky polygon, yield a raster to healpix at a given angular resolution and a list of (low-res) pixels for image search in the DB which can be overlapping with the input polygon

## Eran Ofek (2026 Jun 18)

* __imUtil.background.histogramModel__ - Model the histogram of pixel values for a background + power-law stars.
* __imUtil.background.modeVar_LeftHist__ - Estimate the global image background mode and variance via a left-flank fit.
* __imUtil.background.mex.modeVar_LeftHist__ - Mex for Global image background mode and variance via a left-flank histogram fit.
* __imUtil.poissNoise.fitPoissPSF__ - Poisson (Cash-statistic) PSF photometry and source-detection test.
* __imProc.cat.addXYfull__ - Add X and Y coordinates in the original (full) image.
* __imUtil.psf.radiusAtFraction__ - Radius of PSF at which its relative height equal to some threshold.
* __imUtil.filter.shiftFromXCorr__ - Find the Sub-pixel translation between two images from their cross-correlation.
* __telescope.TelescopeScheduler__ - A new scheduler calss / in progress.

## Eran Ofek (2026 Jun 17)

* __celestial.polygon.meanCoo__ -  Calculate mean of RA, Dec coordinates along some dimension.
* __pipeline.last.reference.refId_fromCoo__ - Search for LAST Reference ID from coordinates.
* __imUtil.psf.extendPsfPowerLaw__ - Extend an odd-sized centered PSF using a power-law wing.
* __celestial.healpix.convertHealPixNsideNested__ - Convert nested HEALPix pixel IDs to another NSide.
* __celestial.healpix.convertHealPix2highNsideNested__ - Convert low-NSide nested HEALPix pixel to a range of high-NSide nested pixels.
* __imUtil.poissNoise.poiss_threshold_analytical__ - Analytical flux threshold for a Poisson matched filter, given a false-alarm prob.
* __imUtil.poissNoise.poiss_threshold_analytical_fft__ - Fast (FFT) analytical flux threshold for a Poisson matched filter.
* __imUtil.sources.mex.fluxAtRadius__ - Measure the median flux at annuli around selected positions in an image.
* __celestial.healpix.radius2NSide__ - Given angular radius, find the most appropriate NSide for cone search.
* __celestial.healpix.coneSearch2PixRanges__ - coneSearch2PixRanges  Convert cone search to HEALPix nested pixel ranges.
* __imUtil.psf.mex.cosbellTaper__ - Apply a circular cosine-bell taper to a 2D image or 3D cube.
* __imProc.calib.limmag__ - Calculate limiting magnitude from catalog magnitude and S/N.
* __imProc.calib.backmag__ - Estimate background surface brightness and add it to the image header.
* __imUtil.poissNoise.backEstimator__ - Robust background estimation for low-count (Poisson) images, e.g. X-ray.

## Dana Kovaleva (2026 Jun 3)

* __pipeline.last.load.findVisits__ -  Find LAST visit directories filtered by coordinates, field, and/or time.
* __PhotCalibTrans.evaluateLimMag__ - LimMag calculation
* __PhotCalibTrans.evaluateBackMag__ - BackMag calculation
* _AstroTable.insertCol_ - update adding argument OmitValidation (bypasses class/size guards of insertCol, *3 times faster - for controlled use) 
* __PhotCalibTrans.selectCalibratorsPythonLike__ - calibrator selection using catsHTM (GAIADR3spec + GAIADR3) with optional TAP classprob filter via TopCat.

## Eran Ofek (2026 Jun 2)

* __telescope.geometry.obstructionModel__ - General sky-obstruction model for a telescope within an enclosure.
* __VO.prep.addZ2cat__ - Add redshift to catalog.
* __pipeline.last.quality.forcedLC__ - Return the light curves of a forced phot source and its unforced counterpart.
* __celestial.earth.satelliteMag__ - Estimate satellite apparent magnitude of a satellite and trail dilution.
* __tools.os.removeFirstNdirsKeepLast__ - Remove everything up to and including the N-th delimiter.
* __imUtil.external.run_SExtractor__ - Run SExtractor on a FITS image and return the catalog as a MATLAB table.
* __imUtul.external.install_SExtractor__ - Install SExtractor on the current computer.

# May 2026

## Sasha Krassilchtchikov (2026 May 24)

* __imProc.cat.addNdet__ - add the number of detectons at inidividual epochs to Coadd catalogs
* __AstroImage.isemptyCatalog__ - a vector of logicals showing if the AstroCatalogs attached to AstroImages in a stack are empty 

## Eran Ofek (2026 May 23)

* __timeSeries.fit.fitPiecewiseLinear__ - Globally optimal weighted N-segment piecewise linear fit.
* __timeSeries.fit.mex.fitPiecewiseLinear__ - Fast mex for Globally optimal weighted N-segment piecewise linear fit.
* __celestial.artSat.fitGeocentricOrbit__ - Simple fit of a Keplerian geocentric orbit to topocentric observations.
* __imUtil.psf.mex.fitGauss2D__ - Fast mex for fit 2D Gaussian with a known center, using linear fit and moments fallback.
* __imUtil.sources.mex.aper_phot_cube_interpstamp__ - Fast mex for aperture photometry with shifted PSF to a constant mask
* __AstroTable/getColMulti__ - Get single or multiple columns from AstroTable. (getCol doesn't treat missing columns).
* __tools.math.stat.mex.sigmaClipCubeN__ - Iterative sigma-clipped (weighted) mean and variance of a cube.
* __imUtil.psf.buildPSF__ - Build a master PSF from an image (or a cube of stamps).
* __imUtil.cut.mex.imageCutouts__ - Extract square cutouts from a 2-D image at specified positions, with padding near boundaries.
* __imUtil.psf.fwhmOfStamp__ - Given a cube of image stamps containing PSFs, directly calculate the FWHM and FWHE of PSFs.
* __VO.Chandra.buildChandraObsIDcat__ - Build a catalog of all Chandra ObsID observations via the CXC TAP service.

## Dana Kovaleva (2026 May 23)  

* __pipeline.last.quality.masks.compareMaskBitsPipelines__ - Compare two pipeline outputs at the bitmask-aggregate level, without pairing individual files: maskBitStatistics on each path, then a per-bit comparison table.
* __pipeline.last.quality.masks.plotMaskBitsComparison__ - One point per mask bit, old-pipeline versus new-pipeline aggregate pixel fraction.
* __pipeline.last.quality.photCalib.plotPhotForcedMatch__ - Paired RMS comparison of FORCED=1 against FORCED=0 sources.

## Dana Kovaleva (2026 May 20) 

* __pipeline.last.quality.photCalib.runPhotDiagnostics__ - One-stop runner: calibrates a set of visits (calibrateVisits), optionally cross-matches them (matchEpochs), and dispatches a user-selected list of plot families.

## Dana Kovaleva (2026 May 18)  

* __pipeline.last.quality.photCalib.calibrateVisits__ - Run imProc.calib.fitPhotCalibTrans on every visit and return the PhotCalibTrans objects, the calibrated catalogs, and per-crop fit diagnostics (fit RMS, center values).
* __pipeline.last.quality.photCalib.matchEpochs__ - Cross-match the catalogs of all epochs into a flat per-crop MatchedSources.
* __pipeline.last.quality.photCalib.plotARMSHistograms__ - Histograms of the per-crop ARMS produced by batchARMSHistograms; accepts a Result struct, a bare ARMS table, or a cell of them (overlaid).
* __pipeline.last.quality.photCalib.plotPhotSeries__ - One or more per-crop quantities versus epoch: central crops bold/solid, peripheral thin/dashed, cross-crop median overlaid, one figure per quantity.

## Dana Kovaleva (2026 May 15)  

* __pipeline.last.quality.photCalib.batchARMSHistograms__ - Per-crop ARMS distributions across many visits, for one or two cohorts (same visit-discovery API as the other batch tools).
* __pipeline.last.quality.photCalib.compareStabilityMS__ - Overlay the binned Std-vs-Median trend lines of two or more MatchedSources sets (e.g. two calibration runs) for any named quantity.
* __VO.prep.nedPretypeNames__ - The canonical NED 'pretype' object-type list (extragalactic and galactic) used to encode the NEDTAP.objdir pretype string column as positional integer codes.
* __pipeline.last.quality.photCalib.compareTran2D__ - Compare the position-dependent transmission surfaces of two paired PhotCalibTrans arrays, evaluated at a reference wavelength on a grid covering each crop.
* __catsHTM.addSource__ - Insert new sources into a catsHTM catalog: the source catalog (BaseDir) is read but never written, the result goes to OutDir.
* __catsHTM.removeSource__ - Remove sources from a catsHTM catalog by cone match, with the same read-only-source / OutDir contract.

## Sasha Krassilchtchikov (2026 May 14)

* __io.fits.mex.read_header__ - a native cfitsio-based reader for FITS headers (also from compressed files) 
* AstroHeader - added a 'UseMex' option for a native cftisio-MEX reader, so now it is possible to read headers from compressed FITS files

## Eran Ofek (2026 May 13)

* __tools.math.fun.fermiFun__ - Generate Fermi-Dirac function.
* __imProc.streaks.addSkyCoo__ - Add sky coordinates to AstroStreak structure/object
* __imUtil.streaks.parfit2curve__ - Compute pixel-coordinate curve from parabolic offset parameters.
* __imUtil.streaks.parfit2mask__ - Logical mask of image pixels within SemiWidth of a parabolic streak curve.
* __imProc.streaks.addStreak2Mask__ - Set Streak bit in MaskData for every detected streak in an AstroImage.
* __imProc.cat.applyProperMotionSimple__ - Apply proper motion without radial velocity and parallax.

## Dana Kovaleva (2026 May 9)  

* __catsHTM.removeColumn__ - Drop a column (matched by name) from every htm_<id> dataset of a catalog and update the ColCell .mat.
* __catsHTM.delete_dataset__ - Unlink a dataset from an HDF5 file in place with H5L.delete (the file does not reclaim the freed space).
* __catsHTM.getNsrcMeta__ - Per-cell source counts from the HDF5 dataspace metadata only (same output as catsHTM.get_nsrc, without reading the data).
* __catsHTM.load_colcell_from_dir__ - Load <CatName>_htmColCell.mat from a given directory, for a read-only BaseDir that is not on the MATLAB path (e.g. /euclid/catsHTM).
* __catsHTM.project_to_colcell__ - Project an AstroCatalog (matched by column name) or a numeric matrix onto the ColCell order; missing columns become NaN, extras warn.
* __catsHTM.resolve_cat_paths__ - Resolve BaseDir (argument, then ASTROPACK_CATSHTM_PATH, then /euclid/catsHTM) and the catalog subdirectory (then catsHTM.catalogs) for a catalog name.
* __pipeline.last.quality.photCalib.calibratorRejectFraction__ - Local calibrator rejection rate: sorts the calibrators by one named characteristic (e.g. nearest-neighbor distance) and slides a fixed-size window over the sorted vector.

## Dana Kovaleva (2026 May 7) 

* __pipeline.last.quality.photCalib.calibratorAudit__ - Pool every calibrator of one calibrated visit and compare the used against the non-used ones over LAST-side and Gaia-side neighbor and quality metrics.
* __pipeline.last.quality.photCalib.compareCalibSpectra__ - Compare calibrator spectral SHAPES (each spectrum normalized at a pivot wavelength) for the Used and NonUsed sub-populations, pooled over all crops of a visit.
* __pipeline.last.quality.photCalib.plotAuditDiff__ - Compare two calibratorAudit results for the SAME image at different strictness and highlight the calibrators rejected only by the stricter run.

## Dana Kovaleva (2026 May 6)  

* __pipeline.last.quality.photCalib.plotPhotParamMosaic__ - Per-crop mosaic map of one or more fitted PhotCalibTrans parameters for a single epoch.

## Dana Kovaleva (2026 May 4)   

* __pipeline.last.quality.photCalib.plotPhotMagCompare__ - Pairwise scatter of catalog magnitudes from two AstroImage arrays of equal crop count (two coadds, versions or pipelines), cross-matched per crop by sky position.
* __pipeline.last.quality.photCalib.plotPhotParamCompare__ - Pairwise scatter of one named PhotCalibTrans quantity from two PC arrays of equal crop count.

## Dana Kovaleva (2026 May 2)  

* __pipeline.last.quality.photCalib.plotHeaderScatter__ - 2D scatter of two FITS header keywords pooled over many visit directories (discovery one level or recursive; Cat + Header loaded, no pixels).


# Apr 2026

## Dana Kovaleva (2026 Apr 29) 

* __pipeline.last.quality.photCalib.plotHeaderHist__ - Histogram (or several overlaid) of one or more FITS header keywords pooled over many visit directories, with optional summary statistics.
* __pipeline.last.quality.photCalib.plotPhotCatHist__ - Histogram of one or more catalog columns pooled over many visit directories.

## Dana Kovaleva (2026 Apr 25)  

* __pipeline.last.quality.photCalib.plotPhotParamHist__ - Histogram of one named photometric-calibration quantity, one value per (epoch, crop).

## Eran Ofek (2026 Apr 23)

* __imProc.io.saveProductStreak__ - Save streaks data stored in AstroImage object.

## Sasha Krassilchtchikov (2026 Apr 27)

* db.Db.connectLASTdb - with the option 'Client','native' you will connect through the new native client 

## Eran Ofek (2026 Apr 23)
* __celestial.polarAlign.polarAlignmentDrift__- Predict image drift caused by polar misalignment and refraction.
* __imUtil.art.mex.addBrightSourceProfile__ - Add bright-source radial profiles to a 2D image
* __CelCoo__ - A new class that handles celestial coordinates, including conversions and plotting.
* __celestial.time.riseSet__ - Next rise and set times for fixed equatorial coordinates.

## Dana Kovaleva (2026 Apr 22)

* __pipeline.last.quality.catalogFlagStatistics__ - per-bit source statistics over a set of FITS catalog files
* __pipeline.last.quality.plotCatalogFlagStatistics__ - plots 2D distribution/histograms for catalogFlagStatistics
* __pipeline.last.quality.maskBitStatistics__ - per-bit pixel statistics over a set of FITS mask files
* __pipeline.last.quality.plotMaskBitStatistics__ - plots 2D distribution/histograms for maskBitStatistics
* __pipeline.last.quality.plotOutliersScatter__ - diagnostic plots for outliers on Mag-vs-Std diagram
* __pipeline.last.quality.checkMaskPropagationOper__ - Check whether a named mask bit survives an operation on AstroImage(s).
* __pipeline.last.quality.plotPhotParamScatter__ - 2D scatter plot for any two named quantities in photometric model (PhotCalibTrans) of fitted transmission parameters, parameters from header, fit-quality parameters 
* __VO.prep.createCatalogWgetList__ - Generate the wget list and the md5 checksum file for all *.hdf5 and *.mat files of one catsHTM catalog directory.
* __pipeline.last.load.benchLoaders__ - Benchmark loadVisitCatHdr and loadMergedMat against the AstroPack loaders on the same visit directory, to pick a loader on measured timings.

## Eran Ofek (2026 Apr 22)

* imUtil.sources.psfPhotCube - Updated version based on imUtil.sources.psfPhotCube_NEW (moved to +obsolete) + the original code is now called 
 imUtil.sources.psfPhotCube_legacy, and can be called from the updated function using 'PsfPhotMethod'='legacy'.
* __tools.math.fun.mex.fastLogLUT_double__ - Fast mex and approximate (better than 10^-5) log base-e function for double numbers
* __tools.math.fun.mex.fastLogAVX2_single__ - Fast mex and approximate (better than 10^-5) log base-e function for single numbers
* __tools.math.fun.logApprox__ - Fast mex and approximate (better than 10^-5) log base-e function 
* __tools.sum.mex.sumPowers_mex__ - Returns the sum(X^n) for all n=1..MaxPower, NaN ignored.
* __tools.sum.sum2_mex__ - Sum of array.^2 over one of the dimensions, ignore NaNs.
* __tools.sum.mex.sumPowers_mex__ - Returns the sum(X^n) for all n=1..MaxPower, NaN ignored.
* __tools.math.stat.mex.rstd1_mex__ - Fast mex for robust std using 0.25-0.75 quantiles.
* __tools.array.mex.allocateUninit__ - Array memory allocation without initialization.
* __AstroTable/insertMultiCol__ - Insert data in multiple columns into AstroTable object.
* __imUtil.background.modeVar_SampleHist__ - The mode and robust variance of a sample based on its fitted histogram (+mex interface).
* __imUtil.background.mex.modeVar_SampleHist_mex__ - Fast mex for the mode and robust variance of a sample based on its fitted histogram.
* tools.array.bitsetFlag - with a new mex, no its another x1.8 faster (for uint32).
* __tools.array.mex.bitsetFlagMulti__ - Set multiple bit val of selected elements in an array (Fast MEX function)
* __tools.array.mex.bitsetInd__ - Set bit val of selected elements, given by indices, in an array (Fast MEX function; only slightly faster).
* __celestial.polarAlign.polarAlignmentDrift__ - Predict image drift caused by polar misalignment and refraction.

## Dana Kovaleva (2024 Apr 16)
 
 * __PhotCalibTrans.applyPhotCalibShifts__ - Propagate coadd photometric calibration to individual epoch images.
 * __pipeline.last.quality.testPhotPropagation__ - test coadd-to-epoch calibration propagation
 * __pipeline.last.quality.testPhotStability__ - a wrapper for calculations and diagnostic plots to test magnitude stability   
 * __pipeline.last.quality.testPhotFitQuality__ - a wrapper for calculations and diagnostic plots to test relations and correlations between PhotCalibTrans parameters and various characteristics
 * __pipeline.last.quality.plotPhotFWHM__ - FWHM (or other parameter written in the header) vs epoch, per crop number
 * __pipeline.last.quality.plotPhotFittedParams__ - Fitted parameters (Tau_500, PVW, Norm, Center_Ang) vs epoch, per crop number
* __pipeline.last.quality.plotPhotParamCorr__ - correlation of fitted parameters 
* __pipeline.last.quality.plotPhotParamSynchrony__ - synchrony of change of fitted parameters between crops
* __pipeline.last.quality.plotPhotShapeSynchrony__ - same as plotPhotParamSynchrony, but only for transmission shape-defining atmospheric parameters (Norm = 1)
* __pipeline.last.quality.plotPhotAsympRMS__ - asymptotic RMS for calibrated vs initial magnitudes vs epoch
* __pipeline.last.quality.plotPhotResidualsRMS__ - RMS of calibrator residuals vs magnitude
* __PhotCalibTrans.derivePC__ - Deep copy of a PhotCalibTrans with its transmission parameters replaced by reference values, optionally keeping this crop's own Norm and absorbing the Tran2D center offset.
* __VO.prep.decalsSweepToHdf5__ - Download the DECaLS DR10 sweep FITS files from NERSC and convert each into an HDF5 file holding the extracted 23-column numeric matrix.


## Eran Ofek (2026 Apr 14)

* __tools.string.removeChars__ - Remove all specific chars (default is blank) from char, cell, string array.
* __celestial.conjunctions.nearestPoint2Arc__ - Find nearest point on a continuous spherical arc to sky positions.
* __celestial.INPOP/forceAllHelio__ - Calculate the heliocentric force on Solar System objects.
* celestial.INPOP - Class was changed heavily in order to make it faster (~30%).
* __imUtil.cut.mex.image2cube__ - Extract sub-images from an image into a cube.
* __imUtil.cut.mex.cube2image__ - Insert non-overlapping parts of sub-images (in a cube) into a full image.
* __imProc.stack.coadd_Proper__ - Proper coaddition (Zackay & Ofek 2017) of registered images stored in AstroImage object.
* __celestial.convert.properMotionParallax__ - Barycentric ICRS positions to observer-frame ICRS using proper motion, parallax, and radial velocity.
* __imUtil.trans.mex.imrotate_sinc__ - Rotate a 2-D image around its center using separable sinc interpolation.
* __imUtil.sources.mex.psfPhotCube_step2dgn_mex__ - A fast mex helper function for imUtil.sources.psfPhotCube 2D gauss-newton solver.
* __imUtil.sources.mex.psfPhotCube_step2d_mex__ - A fast mex helper function for imUtil.sources.psfPhotCube 2D gradient descent.
* __imUtil.sources.mex.psfPhotCube_chi2flux_mex__ - A fast mex helper function for imUtil.sources.psfPhotCube chi^2 calculations.
* __imUtil.sources.psfPhotCube_NEW__ - The core function for PSF-fitting photometry. _THIS IS A TEMPORARY NAME_ - Will be modified.
* __imUtil.psf.stamp2full__ - stamp2full : Pad an PSF stamp or cube into a larger image/cube and pad by zeros.
* __imUtil.psf.mex.cosbellCorners__ - Fast mex for corner-base cosine-bell taper to a full image of a PSF in which the PSF is in the corner.
* __imUtil.psf.mex.radalProfile_mex__ - Fast mex for calculating the radial profile of a 2-D image or a cube around a given center.
* __tools.interp.interp1crossVal__ -  Return the interpolated position where a monotonic sampled vector crosses a specified value.
* __imUtil.match.mex.matchCatalogs__ - Fast mex for match two spherical-coo catalogs using nearest-neighbor search.
* __imUtil.match.mex.matchCatalogsXY__ - (matchCatalogsXY) Fast mex for match two planar-coo catalogs using nearest-neighbor search.
* __imUtil.psf.suppressWings__ - Suppress PSF wings by a cosbell with inner radius set dynamically from radial profile.
* __imProc.cat.catalog2MatchedSources__ - Build MatchedSources from matched AstroCatalog objects.
* __imProc.match.unify__ - Unify an AstroCatalog object with multiple catalogs (e.g., different epochs).
* __imUtil.match.mex.matchTwoCats__ - Match two catalogs of [RA, Dec] spherical coordinates using a radius search.
* __imUtil.match.mex.matchTwoCatsXY__ - Match two catalogs of [X, Y] planar coordinates using a radius search
* __imUtil.match.mex.matchSelfCat__ - Match a catalog of [RA, Dec] coordinates to itself (excluding searched object), using a radius search
* __imUtil.match.mex.matchSelfCatXY__ - Match a catalog of [X, Y] planar coordinates to itself (excluding self object), using a radius search
* __imProc.match.matchInd__ - Match sources in AstroCatalog/AstroImage by coordinates and return the matched indices.
* __imProc.match.matchCat__ - Match catalogs by coordinates and return matched sub-catalogs.
* __tools.array.mex.selectIndNaN__ - Fast mex for selecting rows from a 2D matrix, and insert NaN rows for NaN indices.
* __imUtil.sources.moments__ - Measure weighted first/second moments and aperture photometry in image cutouts. TO REPLACE: imUtil.image.moment2
* __celestial.healpix.healpixVertices__ - Return the 4 exact vertices of HEALPix pixels.


## Sasha Krassilchtchikov (2026 Apr 04)

* AstroFileNames - added some support for compressed files with file names like *.fits.fz, *.fits.bz2, *.fits.gz (there become new FileType's along with plain 'fits')
* improc.io.saveProductImage - added an argument for compressed file output (still without a real implementation on the low level)
* AstroImage - added an argument for compressed file output (still without a real implementation on the low level)
* Tran2D.forward - changed interface 

# Mar 2026

## Eran Ofek (2026 Mar 31)

* __tools.math.stat.margenlizeChi2__ - Marginalize an N-D \chi^2 grid over selected dimensions, including priors.
* __imProc.stack.getFluxMatch__ - Return the flux matching factor required to multiply images to bring them into common flux. 
* __timeSeries.xcorr.structFun__ - Structure function of an irregularly sampled time series.
* __imProc.transIm.register__ - Interpolate/register images in AstroImage into a new reference frame. _THIS NEW FUNCTION IS REPLACING ALL THE OTHER REGISTERATION FUNCTIONS IN imProc.transIm_
* __imProc.background.populateBackVarFromHeader__ - Populate (or replace) the back/var in AstroImage from its header. 
* __pipeline.generic.procCoadd__ - massive changes, works now with regsiter and wrbust coaddition.
* __imUtil.psf.numPeaks__ - Number of peaks, and their height, in PSF stamp.
* __imProc.psf.fwhm__ - Updated - now also calculate number of peaks and their ratio and write to header.

## Sasha Krassilchtchikov (2026 Mar 28)

* __celestial.healpix.mex.coneSearch__ - a new version of healpix cone search (~25 times faster than __celestial.healpix.coneSearch__) based on a native C++ healpix library 
* __celestial.healpix.mex.rasterize_polygon__ - a new version of sky polygon rasterization by healpix pixels (~10 times faster than __celestial.healpix.rasterize_polygon__) based on a native C++ healpix library 
* __fits.read_image__ - a new version of FITS image reader capable to read both regular FITS and compressed (FITS.fz, FITS.bz2, FITS.gz) files on the fly, without any decompression to disk (based on a native C++ fitsio library)
* __fits.read_catalog__ - a new version of FITS catalog reader capable to read both regular FITS and compressed (FITS.fz, FITS.bz2, FITS.gz) files on the fly, without any decompression to disk (based on a native C++ fitsio library); NB: the function allows to read at a time a catalog from one HDU and a header from another HDU. The AstroCatalog file reader with 'UseMex',1 is ~ 2 times faster than with 'UseMex',0.
*  FITS.read1 - added an argument 'UseMex' to use __fits.read_image__ instead of matlab.io.fits, propagated this argument upwards to ImageIO.read1 and AstroImage.
*  FITS.read1 - added a possibility to correctly read FITS.fz images with the standard **matlab.io.fits.readImg**
* __pipeline.last.pipes.unitTest__ - a unit test for **both the new and the production pipeline**, for the first time allowing to reprocess an arbitrary set of archive FITS.fz images from a read-only directory tree on Marvin with the relevant calibration data (also from Marvin) and write the output (visit) directory to a local machine  

## Dana Kovaleva (2026 Mar 26)

* pipeline.last.quality.testPhotCalib  - converted into a wrapper function to check quality of photometric calibration. Loads visit data, runs calibration, evaluates magnitudes for different transmission modes (per crop, per image, per set of epochs, etc), matches sources across epochs, and generates diagnostic plots. Each step is delegated to a standalone function in +pipeline.+last.+quality.
* __pipeline.last.load.loadVisitCatHdr__  — load FITS into AstroImage arrays
* __pipeline.last.load.loadMergedMat__ - load MergedMat.hdf5 into MatchedSources object
* __pipeline.last.quality.calibratePhotModes__ — a wrapper for experiments with unified photometric model: run calibration, calculates magnitudes, compute FitRMS/ZPcenter
 * __pipeline.last.quality.plotPhotScatter__    — mag vs std mag for the same source: scatter of magnitudes over epochs
 * __pipeline.last.quality.plotPhotStdDiff__    — difference in scatter per epoch for various methods of magnitude calculation
 * __pipeline.last.quality.plotPhotMosaic__     — RMS/ZP mosaics and ZP maps
 * __pipeline.last.quality.plotPhotResiduals__  — calibrator fit residuals vs magnitude
 * __pipeline.last.quality.plotPhotResidualsColor__ — calibrator residuals vs GAIA BP-RP color
 * __pipeline.last.quality.plotPhotResidualsBg__ — residuals vs 1/Flux (additive background check)
 * __pipeline.last.quality.plotPhotResidualsVs__ — residuals vs X, Y position (potentially other catalog parameters)
 * __pipeline.last.quality.plotPhotResidualsAirmass__ — residuals vs airmass
 * __pipeline.last.quality.plotPhotTransmission__ - transmission per wavelength per mode/crop/epoch
 * __pipeline.last.quality.plotPhotIntegralT__ - integral T mosaic + T vs epoch


## Eran Ofek (2026 Mar 25)

* __imUtil.sources.findRings__ - Find rings in image using match filter template bank.
* __imUtil.psf.radialAnnulusStatsByAngle__ - Calculate statistics in annulus-angle sectors.
* __imUtil.psf.findMeasureOutFocusAnnulus__ - Find out-of-focus-rings in an image and measure their radial/angular properties.
* __celestial.polyon.isSpherePolyIntersect__ - Test intersection of convex spherical polygons (default calling mex).
* __celestial.polygon.mex.isSpherePolyIntersect_mex__ - Fast mex for test intersection of convex spherical polygons.
* __tools.math.stat.weightedIntrinsicVarMLE__ - Maximum likelihood estimator for the intrinsic variance of a sample.
* __imUtil.trans.mex.polyRadialDistortion__ - Fast polynomial radial-distortion term evaluation for X (or Y) coordinates.
* __celestial.polygon.whichPolygonsTilesPoly__ - Determine a minimal subset of spherical convex polygons Poly2(:,I) whose union fully covers the spherical convex polygon Poly1.
* __celestial.polygon.mex.whichPolygonsTilesPoly_mex__ - Fast mex for Determine a minimal subset of spherical convex polygons Poly2(:,I) whose union fully covers the spherical convex polygon Poly1.


## Dana Kovaleva (2026 Mar 19)
* __pipeline.last.quality.testPhotCalib__  - Compares PhotSys modes (crop-dependent, one for an image - different implementations) by epoch-to-epoch photometric repeatability 
* __VO.prep.buildHTMfromFiles__ - Downloads the source file(s) via HTTP or from local disk, uses catalog-specific PostReadFun to convert to numeric matrix, passes it to VO.prep.build_htm_catalog to build HTM
* __VO.prep.getNsrcFast__ - Builds N sources per HTM cell matrix from hdf5 metadata, avoiding reading datasets. Faster than HDF5.get_nsrc for large catalogs, can be used before the index exists (unlike catsHTM.nsrc)  


## Eran Ofek (2026 Mar 18)

* __imPoc.cat.checkColumnsInRange__ - Check that columns in AstroTable or AstroCatalog in AstroImage are pre-defined in range. 
* __pipeline.last.load.loadVisit__ - Load all visit-related files into AstroImage/AstroCatalog/MatchedSources objects.
* __tools.struct.structarray2struct__ - Convert a struct array containing scalars into a structure of arrays.
* __io.files.findDirBySubString__ - Find all directories that contain a substring (linux only).
* __pipeline.last.archiveMaintenance.move_raw2new__ - Move raw images from /YMD/raw/ dir to the new/ dir and uncompress.
* __tools.math.stat.mex.minGlobal_mex__ - Fast mex for global min of an array over all dim.
* __tools.math.stat.mex.maxGlobal_mex__ - Fast mex for global max of an array over all dim.
* __tools.math.stat.mex.minmaxGlobal_mex__ - Fast mex for global min and max of an array over all dim.
* __tools.math.stat.mex.meanStd__ - Fast mex for global mean and std over all elements in an array.
* __celestial.SolarSys.mpcChecker__ - Query the Minor Planet Center mpchecker service.
* __celestial.coo.position_angle__ - Calculate the position angle between two positions on the sky.
* __astro.microlensing.weakML__ - Predict the astrometric shift due to microlensing in the weak regime.
* tools.math.stat.wmean - change in the algorithm - why the results are different?
* __celestial.stat.sphericalSF__ - Structure function on the celestial sphere.
* __pipeline.last.quality.visitQuality__ - Extract visit quality directly from info in visit directory.



## Dana Kovaleva (2026 Mar 9)

* __PhotCalibTrans.calcAperCorr__ - Calculate aperture corrections from FLUX_APER_N / FLUX_REF ratios (with fitPhotCalibTrans, written to Header if Args.CalcAperCorr (default = true), applied to magnitudes if Args.ApplyAperCorr (default = false))
* PhotCalibTrans.plotZPMap - an additional option for plotting 2D map of position-dependent zero point corrections over the image as a whole, depending on photometry system mode 

## Eran Ofek (2026 Mar 8)

* __timeSeries.period.periodPhaseEntropy__ - The phase entropy of a time series as a function of frequency.
* __celestial.galaxies.isInsideM33__ - Check if coordinates are within the M33 footprints.
* __celestial.galaxies.isInsideM31__ - Check if coordinates are within the M31 footprints.
* __celestial.galaxies.insideEllipse__ - Test if sky targets fall inside on-sky ellipses (tangent-plane).
* __imUtil.cat.match2Galaxies__ - Match positions to known galaxies and redshift.
* __tools.table.addStructFields2TableCols__ - Add struct fields into new/existing columns in table.
* __tools.array.selectFirstNotNaN__ - Given arrays with NaN/values create a new array that contains the non-NaN element that appears in the first input array.
* __tools.math.fun.funPowerLawExpCutoff__ - Generate a power-law function with exponential cutoff.



# Feb 2026

## Eran Ofek (2026 Feb 27)

* __tools.interp.mex.interp2_nearest_mex__ - Fast mex for 2D nearest interpolation.
* __tools.interp.mex.interp2_bilinear_mex__ - Fast mex for 2D bilinear interpolation.
* __tools.interp.mex.interp2_cubic_mex__ - Fast mex for 2D cubic interpolation.
* __tools.interp.mex.interp2_lanczos2_mex__ - Fast mex for 2D lanczos2 interpolation.
* __tools.interp.mex.interp2_lanczos3_mex__ - Fast mex for 2D lanczos3 interpolation.
* __tools.interp.interp2__ - interp2 with additional methods, including fast mex interpolation.




## Dana Kovaleva (2026 Feb 26)

* PhotCalibTrans - an option added to enable use of per-source airmass in calculation of transmission and evaluation of magnitudes.
* __PhotCalibTrans.integralTransmission__ - integrates the transmission curve over wavelength and normalizes the result to the area corresponding to 100% transmission.
* PhotCalibTrans.plotTransmission - now optionally plots a comparison of a number of transmission curves
* __VO.TopCat.splittedQuery__ - downloads catalog via TopCat TAP splitting it into spatial chunks, then merges on request

## Eran Ofek (2026 Feb 22)

* AstroImage - Added Streaks property populated by multiIter and the new functions in imUtil.streaks (written by Enrico).
* __celestial.healpix.nest2xyf__ - Convert HEALPix nested pixel index to (X,Y,Face).
* __celestial.healpix.xyf2nest__ - Convert (NSide, X, Y, Face) to HEALPix nested pixel index.
* __celestial.healpix.findNeighbors__ - Return the 8 (or 9 incl. self) neighbors of HEALPix NESTED pixels.
* celestial.healpix - some non-working functions moved to +obsolete. unitTest was updated.

## Dana Kovaleva (2026 Feb 18)

* imProc.calib.fitPhotCalibTrans - a local helper function added, defines a set of arguments for fitPhotCalibTrans accepted for a given task as quasi-constant set. 
* __telescope.optics.LASTTransmissionFixed__ - merges fixed LAST telescope transmission functions and caches joint transmission over wavelength grid.   

## Eran Ofek (2026 Feb 17)

* __tools.find.mex.binarySearch__ - A fast mex function for multi-value simultaneous binary search on a sorted vector.
* __imProc.calib.getGaiaMagColor__ - Extract GAIA magnitude and color with quality selection and system conversion.
* __AstroCatalog/getCatData__ - Return self. Useful because getCatData function also exists in AstroImage.
* __AstroImage/getCatData__ - Get catalog data (CatData) from AstroImage.
* __AstroCatalog/setCatData__ - Update the object with another object. Useful because it exists in AstroImage.
* __AstroImage/setCatData__ - Set catalog data (CatData) into AstroImage.
* __imProc.cat.addAirMass__ - Add/update airmass (and Healpix) column to AstroCatalog or AstroImage based on time and position.
* __imUtil.ccdsec.xy_crop2full__ - Convert XY coordinates in the cropped image to XY in the full image.
* __tools.table.reorderAddMissing__ - Reorder table columns according to column names template and add missing 
* __tools.table.columns.addMissingColsDefault__ - Add to table missing columns with default (no reorder).


## Sasha Krassilchtchikov (2026 Feb 15)

* __AstroWCS.buildSimpleWCS__ - builds a simple WCS from the ref. pixel sky position, pixel size, axes lengths, and rotation angle (optional)
* __tools.math.geometry.overlapRectangles__ - determine the presence of overlapping rectangles from each side of each one of a set 
* __pipeline.last.quality.overlapSources__ - provide a diagnostic of astrometric and photometric stability in crop overlap regions
* __celestial.healpix.mex.neighbors_nested__ - a version of HEALPIX search neighbors function based on a native C++ HEALPIX library 

## Eran Ofek (2026 Feb 13)

* __imUtil.spec.lines.filterLines_WhittakerIRLS__ - Filter spectral lines from 1D spectrum based on iterative Whittaker smoothing + IRLS reweighting.
* __VO.VizieR.read_mrt_table__ - Read CDS/VizieR MRT (Machine Readable Table) fixed-width tables.
* __astro.spec.interpSpec2logWave__ - Interpolate spectrum into a log-wavelength grid.


## Dana Kovaleva (2026 Feb 10)

* __pipeline.last.quality.checkMaskConsistency__ - checks that Mask bits are consistent with the pixel data in Image and Catalog 
* __pipeline.last.quality.checkMaskPropagationToCoadd__ - checks that mask bits are properly propagated from proc to coadd files
* VO.prep.buildHTMfromTopCat - implements async parallel mode using parfeval, decouples the HTM level used for downloading from the HTM level used for output.
* __celestial.htm.saveHTMIndexFast__ - buildes HTM index HDF5 file, fast alternative to HDF5.save_htm_ind. Computes the HTM index Data matrix from the level number using vectorized level-by-level subdivision.
* __tools.math.stat.sigmaClip__ - Sigma clipping of residuals to identify and reject outliers


## Eran Ofek (2026 Feb 5)

* __astro.stars.rotationFlattening_freePrecession__ - Rotation induced flattening of a rigid body and free-precession period
* __imProc.header.addAirMass__ - Add/update airmass keyword to AstroImage header based on time and position.
* AstroImage/getImageVal - Added a ReturnNaN option that returns NaN, instead of [], if pixel is outside the image.
* __imUtil.image.mex.sub2ind_mex__ - Fast mex for convert 2D matrix subscripts to linear index (not faster than sub2ind_fast).
* __imUtil.image.mex.ind2sub_mex__ - Fast mex for convert linear index to 2D matrix subscript (faster than all other, for N>100).
* __tools.array.bitsetFlag__ - new options and default is new mex.
* __tools.hist.mex.hist1reg_mex__ - Fast mex 1D histogram with regular step size.
* __tools.hist.mex.hist2reg_mex__ - Fast mex 2D histogram with regular step size.
* tools.hist.mex.hist2d_VVtrans - New faster version.
* tools.interp.interp_diff - Speed improvment for array inputs.


## Eran Ofek (2026 Feb 4)

* __imUtil.trans.mex.shift_lanczos3__ - Fast mex for shifting images using lanczos3 interpolation
* __imUtil.sources.mex.moment1_cube__ - A fast mex for calculating the Gaussian weighted 1st central moments of images in a cube.
* __imUtil.sources.moment1_cube_mle__ - Poisson-MLE-like Gaussian-weighted centroids for stamps/cubes.
* __imUtil.sources.mex.annulus_median__ - Calculate median and std in annulus around center of images in a cube, and subtract the background from each slice.
* __imUtil.sources.mom12_cube_once__ - Single-pass (no iteration) intensity moments on a stamp or cube of stamps
* __imUtil.sources.mex.mom2_cube__ - Fast mex for calculating 2nd central moment for each slice in a cube of images
* __imUtil.sources.aper_phot_cube_interp__ - Aperture photometry with shifted constant mask.
* __imUtil.sources.mex.aper_phot_cube_simple__ - A fast mex for a simple pixelized aperture photometry around position
* __imUtil.sources.mex.aper_phot_cube_interp__ - Fast mex for aperture photometry with shifted constant mask
* __imUtil.sources.moment2_cube__ - 2nd moment on a cube of images using various algorithms
* __imUtil.sources.moment1_cube__ - 1st moment on a cube of images using various algorithms


## Dana Kovaleva (2026 Feb 3)
* tools.math.fun.CompositeFun.costFun - proper handling of weighted data for calibrators is added
* __tools.math.fun.CompositeFun.hasErrors__, __tools.math.fun.CompositeFun.hasWarnings__, etc. - status logging utilities
* PhotCalibTrans.calibrate - proper handling of weighted data for calibrators is added
* __PhotCalibTrans.propagateCalibratorMagErr__ - propagate calibrator spectral and flux errors into per-star magnitude uncertainties
* __PhotCalibTrans.resampleCalibratorSpectra - Resample calibrator reference spectra onto the transmission model wavelength grid
* __pipeline.last.quality.checkMaskPropagationToFlags__ - checks that mask bits are properly propagated to catalog FLAGS
* __pipeline.last.quality.compareMasksPipelines__ - compare masks between two pipeline outputs


# Jan 2026

## Sasha Krassilchtchikov (2026 Jan 26)

* FITS - added column names vaidation and repair (e.g., matlab table column names must start with letters, which is not always the case with external catalogs we wish to read into an AstroCatalog) 

## Eran Ofek (2026 Jan 24) 

* __astro.binary.nodal_precession__ - Approximate nodal precession of binary due to third massive object.
* __pipeline.last.load.directLoad__ - Direct search and load images in LAST directory tree (No DB).
* __MsgLogger/writeLog__ - Write a log (or error stack) message to screen and log file.
* __tools.math.integral.mex.trapzmat_mex__ - Trapezoidal numerical integration on columns or rows of matrices (mex).
* tools.math.integral.trapzmat - default now calls the mex version (x6-8) times faster.
* __AstroFileName/duplicateCrop__ - Given file names, duplicated them Ncrop times with running CropID.
* __io.files.mkdir__ - mkdir for a list of directories (check if they exist before creation).
* __tools.math.stat.mex.chi2_sigmaclip__ - Fast mex for calculating Chi^2 with sigma clipping.
* __tools.math.stat.mex.sigma_clip_cube__ - Fast mex for sigma clipped mean of a cube of images.
* tools.array.mex.countNaN - new faster version.
* __tools.array.mex.bitand_dim__ - Fast mex for bit-wise and operation along a specific dimension in an array.
* __tools.array.mex.bitor_dim__ - Fast mex for bit-wise or operation along a specific dimension in an array.
* tools.array.bitand_array - new version - calls new mex.
* tools.array.bitor_array - new version - calls new mex.

## Dana Kovaleva (2026 Jan 14)

* __PhotCalibTrans/writePhotCalibTrans__ - writes the results of photometric calibration to the header 
* __PhotCalibTrans/populatePhotCalibTrans__ - reads the results of photometric calibration from the header and creates PhotCalibTrans object with these properties
* __imProc.calib.fitPhotCalibTrans__ - upper level wrapper for PhotCalibTrans class

## Sasha Krassilchtchikov (2026 Jan 12)

* AstroTable.merge - added support for column units (both from the input tables and from arguments)
* __AstroTable.colind2unit__ - get column units from indexes
* __db.mex.insert2__ - a first working version of direct bulk insert from Matlab to a ClickHouse DB through a native C++ interface

## Eran Ofek (2026 Jan 09) 

* __imUtil.psf.gaussianSigma2SemiAxis__ - Given a Gaussian SigmaX, SigmaY, Rho, calculate A, B, Theta.
* __imProc.header.writeStat2Header__ - Write image statistics to header.
* __astro.accretion.magneticDipole__ - Dipole magnetic field strength as a function of R and Theta.
* __astro.accretion.alfvenRadius__ - Estimate of the Alfvan radius in the equatorial plane of an aligned NS.

## Dana Kovaleva (2026 Jan 08)

* __PhotCalibTrans__ - A class for transmission-based absolute photometric calibration
* __VO.prep.build_large_htm_catalog__ - Build an HTM catalog in HDF5 format by downloading in segments (uses VO.TopCat) (requires renaming?)

## Sasha Krassilchtchikov (2026 Jan 07)

* db.mex.query - improved stability (no crashes in 1000 function calls) 

## Eran Ofek (2026 Jan 03) 

* __PhotonsList/pi2energy__ - Convert Swift-XRT PI column to energy (approximate)
* __imUtil.swiftXRT.parseSwiftXRTFilenames__ - Extracts ObsID, Instrument, Window, Mode from Swift-XRT filenames.
* __imUtil.swiftXRT.getSwiftXRT_RawCorners__ - Get RAW coordinates CCDSEC for Swift-XRT given file name literals.
* __imUtil.ccdsec.listNearEdges__ - Given a list of [X,Y] coordinates and image boundaries, flag near edge positions.
* __PhotonsList/markEventsNearBoundries__ - Mark events near image bounderies.
* __astro.dispersionMeasure.plasmaFreq__ - Calculate the electron plasma frequency (nu_e/omega_e).
* __astro.dispersionMeasure.dispersionDelay__ - Time delay due to dispersion measure.
* __astro.accretion.windAccretionRate__ - The accretion rate from a wind.
* __astro.accretion.bondiHoyleDensity__ - The density as a function of radius for spherical accretion.
* __astro.accretion.bondiHoyle__ - Bondi-Hoyle-Lyttleton spherical gas accretion.
* __astro.accretion.transonicRadius__ - Calculate te transonic radius for a spherical accretion at zero velocity.
* __imUtil.cut.gridSubImage__ - Compute CCDSEC tiles (with overlap) + non-overlap cores in full-image coordinates and in each subimage's local frame.
* __imUtil.filter.fft_size_timing__ - Test the speed of 2D fft as a function of image size.

# Dec 2025

## Eran Ofek (2025 Dec 30)

* imUtil.streaks.addLineToImage - can now also add curved lines.
* __lcUtil.positionDrift__ - Measure the mean X,Y position drift as a function of time in MatchedSources object.

## Sasha Krassilchtchikov (2025 Dec 28)

* __telescope.obs.plotFOVfromQueryTable__ - plot FOVs of (sub)images from a table result of a DB query (on a flat graph)
* __tools.os.copyFileOverNFS__ - copy (or move) files to a network NFS drive with user spoofing

## Eran Ofek (2025 Dec 23)

* io.files.findFiles - changes in default parameters and one extra output.
* MatchedSources.read - treat multiple files.
* DS9analysis - MatchedSources property added.
* pipeline.last.disp.ds9_nightFieldCrop - load also MatchedSources object
* __DS9analysis/plotLC__ - Plot LC stored in MatchedSources property of DS9analysis object.


## Sasha Krassilchtchikov (2025 Dec 22)

* __plot.plot_polygon__ - a simple polygon plot with loop closing 
* __imProc.calib.transmissionZP_testN3__ - a test of abs. phot. processing on a sample of LAST N3 survey catalogs 

## Eran Ofek (2025 Dec 21)

* __astro.galaxy.galRectangularCoo__ - Galactic position & velocity in rectangular coordinates.
* __astro.galaxy.eqPM2galPM__ - Convert J2000 equatorial proper motions to Galactic (mu_l, mu_b).
* __VO.SDSS.sdssSpecURL__ - Generate SDSS spectrum FITS URLs (DR10–DR19, legacy or BOSS/eBOSS).
* __www.urlExists__ - Test if one or more URLs exist without downloading the file.
* __AstroSpec.read1__ - (static) Read a single file (e.g., FITS) containing a spectrum into an AstroSpec object.
* __AstroSpec.read__ - Read multiple files containing a spectrum into an AstroSpec object
* __imUtil.spec.measure.backFit__ - Given a 1D spectrum, fit the background level in some range.
* __imUtil.spec.measure.lineProp__ - Measure spectral line properties (equivalent width, lum, moments).
* __imProc.spec.measure.lineProp__ - Measure line properties in AstroSpec object.
* __imProc.sources.multiIterExtractor__ - Source finding and multi-iteration PSF fitting.
* __imProc.cat.withinPoly__ - Select sources, in AstroImage/AstroCatalog, within a convex polygon.
* __imProc.astrometry.getCooCorners__ - Get coordinates of corners of images stored in AstroImage object.
* __imProc.cat.catsHM_inImage__ - Query catsHTM catalog for all sources within an AstroImage footprint (corners).

## Sasha Krassilchtchikov (2025 Dec 17)

* __db.Db.connectLASTdb__ - establish read-only connection to the LAST DB (a one-liner shortcut)

## Dana Kovaleva (2025 Dec 16)

* __imUtil.calib.predefSeqCompositeFun__ - a helper function, prepares a set of pre-defined functions and optimization stages/sequences to be used in CompositeFun.model and CompositeFun.fitPar, facilitates calling the methods of CompositeFun. 
* tools.math.fun.CompositeFun.model - (static) builds composite transmission model of the provided list of transmission functions. Replaces imUtil.calib.transmissionModel.
* tools.math.fun.CompositeFun.costFun - calculates cost function measuring the difference between transmitted synthetic fluxes and observed fluxes. Replaces imUtil.calib.transmissionCostFun.
* tools.math.fun.CompositeFun.fitPar - performs optimization of transmission parameters for the input set of transmission functions, following the input sequence of stages of optimization. Replaces imUtil.calib.transmissionFit.


## Sasha Krassilchtchikov (2025 Dec 3)

* __imUtil.psf.fwhmFromContour__ - calculate FWHM (major and minor axes) from an elliptical contour over pixels > 0.5 max 

## Eran Ofek (2025 Dec 2)

* __imProc.sources.aperPhot__ - Perform aperture photometry on a predefined list of positions.
* __imProc.image.xcorrWithPSF__ - Cross-correlate an image in AstroImage object with its PSF.
* __imProc.image.convWithPSF__ - Convolvee an image in AstroImage object with its PSF.
* __imProc.image.subBackDivideStd__ - Subtract the background and divide the image by its Std.

# Nov 2025

## Dana Kovaleva (2025 Nov 27)
* __imUtil.calib.transmissionModel__  - builds composite transmission model of the provided transmission functions via CompositeFun class.
* __imUtil.calib.transmissionCostFun__ - calculates cost function measuring the difference between transmitted synthetic fluxes and observed fluxes.
* __imUtil.calib.transmissionFit__ - performs optimization of transmission parameters for the input set of transmission functions, following the input sequence of stages of optimization. 
* telescope.optics.correctorTransmissionLAST - polynomial approximation model for LAST corrector transmission profile. Moved to new location.
* telescope.optics.mirrorRelectanceLAST - polynomial approximation model for LAST mirror reflectance. Moved to new location.
* telescope.optics.fieldCorrectionLAST - polynomial position-dependent correction term (basis of Chebyshev polynomials). Moved to new location.

## Eran Ofek (2025 Nov 24)

* __astro.grb.dopplerFactor__ - Calculate the Doppler factor.
* __imProc.io.saveProductMatchedSources__ - Save MergedMat products from a MatchedSources object.
* Installer - add Swift/XRT caldb to config file and add treatment for tar.Z files.
* __imUtil.kernel2.king__ - create a matrix or a cube of 2D normalized King functions.
* __timeSeries.timeDelay.covMatrix_nonEvenlySpaced_PS__ - Calculate the cov matrix of a non-evenly time series with a power-law power spectrum.
* __imProc.sources.subtractSources__ - Subtract a list of sources with a PSF from an image in AstroImage.
* __imUtil.trans.shift_interp__ - Stamps/images linear shift using griddedInterpolant.
* __tools.math.filter.infoOverlapFilters__ - Calculate the information-content overlap between two weighned templates under H0.

## Eran Ofek (2025 Nov 13)

* __imProc.astrometry.astrometrySingleImage__ - Run astrometryCore/astrometryRefine on a single image.
* __imProc.astrometry.remapWCS__ - Remap WCS from one CCDSEC to another CCDSEC in the "same image".
* __imProc.astrometry.defResultFit__ - Define and allocate memory for ResultFit structure array used by astrometry solvers. [CONSIDER MAKE A CLASS].

## Eran Ofek (2025 Nov 12)

* __imProc.astrometry.astrometrySingleImage__ - Run astrometryCore/astrometryRefine on a single image.
* __imProc.astrometry.remapWCS__ - Remap WCS from one CCDSEC to another CCDSEC in the "same image".
* __imProc.astrometry.prepArgsForAstrometry__ - Preparing Args for astrometry - this function is a common block of both astrometryRefine and astrometryCore.
* improc.astrometry - astrometryCore and astrometryRefine now returns exactly the same structure array, with a new field indicating the solver.
* __imProc.astrometry.astrometrySameImage__ - Run astrometryCore/astrometryRefine on a set of images with similar pointing (few arcsec).
* __imProc.astrometry.astrometryAllSubImage__ - Solve astrometry to all sub images belonging to one image.
* __imProc.astrometry.astrometryVisitSubImage__ - Perform astrometry for all sub images in all the images in a visit.
* __VO.Swift.swiftXRT_obs_API__ - Search for Swift XRT observations around a position (VO Cone) using the VO API.
* __VO.Swift.swiftXRT_obs__ - Search for Swift XRT observations around a position using the VO API or TAP service.
* __imProc.astrometry.defResultFit__ - Define and allocate memory for ResultFit structure array used by astrometry solvers.
* __VO.Swift.swiftXRT_wget__ - Search Swift/XRT observations by coordinates and wget the obsid files.
* __imUtil.astrometry.cdmatrix2rotScale__ - Given a WCS CD matrix, return the PA, scale, and handness.
* __pipeline.last.quality.cameraRotationStatus__ - Summarize the LAST camera on sky rotations as measured from DB information.
* __celestial.polarAlign.trackingErrorRates__ - Calculate an equatorial mount tracking errors as a fun of HA and Dec.
* __celestial.polarAlign.polarAlign_fitDrift__ - Fit polar align axis shift to tracking errors (drift method).
* __pipeline.last.quality.polarAlignStatus__ - Fit polar alignment shift to drift data collected during LAST visits.

## Dana Kovaleva (2025 Nov 3)

* telescope.detector.qeLegendreLAST - Legendre polynomial model for LAST detector transmission profile
* telescope.detector.qeSkewedGaussianLAST - skewed Gaussian model for LAST detector quantum efficiency
* __astro.transmission.waterTransmission__ - water vapor transmission profile 
* __astro.transmission.umgTransmission__ - USSA gases transmission profile  
* __astro.transmission.correctorTransmission__ - transmission profile for LAST corrector
* __astro.transmission.mirrorTransmission__ - transmission profile for LAST mirror
* __astro.transmission.loadAbsorptionInterpolants__ - uploader for pre-computed interpolants for molecular absorption profiles (21 species)  

# Oct 2025

## Dana Kovaleva (2025 Oct 26)

* __tools.math.fun.CompositeFun__ - composite function class 

## Eran Ofek (2025 Oct 19)
* __celestial.search.isInsideEllipse__ - Check if list of coordinates [RA, Dec] are within any of a set of sky ellipses defined by [CatRA, CatDec, CatPA, CatA, CatE].
* __celestial.coo.mex.cosined2coo__ - Fast mex for cosine direction to coordinates.
* celestial.coo.cosined2coo - UseMex argument added. Default is true.
* __imProc.match.match_catsHTM_multi__ - Match an AstroCatalog (in AstroImage) with multiple catsHTM catalogs with flexible criteria and add information to the catalog.
* __imProc.match.matchExternal__ - Match sources in AstroImage-like objects to a suite of external catalogs.
* __tools.math.stat.binomial_ci__ - Exact Clopper-Pearson confidence interval for binomial probability.
* __pipeline.last.quality.telescopeAlignmentStatus__ - Measure LAST telescope relative position (alignment) using the DB.

## Eran Ofek (2025 Oct 16)

* __imUtil.cut.subImageFun__ - subImageFun  Apply a reducer over S-sized blocks of X (N-D), return block grid and XY positions.
* __imUtil.background.backgroundVarScalar__ - Calculate the background and variance (scalars) of an image.
* __imUtil.background.backgroundVar__ - Estimate the background and variance (image or scalar) of an image.
* __imProc.background.backVar__ - Measure background and variance and store in AstroImage object.
* AstroZOGY/subtractionScorr - Adding systematic noise term option to the Scorr + some minor fixes.
* __telescope.Scheduler.obsArcLength__ - (Static) Calculate the observability arc-length given Dec, Lat and Az/Alt constraints.
* __telescope.Scheduler/getObsArcLength__ - Calculate the observability arc-length given Dec, Lat and Az/Alt constraints.
* __telescope.Scheduler/setMinMaxHA1__ - Set the MinHA1 and MaxH1 columns.
* __telescope.Scheduler/weightDist__ - Weight targets by distance from a given position (RA, Dec).
* __telescope.Scheduler/getPrevTarget__ - Get previously observed target for a given monut.
* __convert.pressure__ - (Static) Convert pressure units.
* __celestial.convert.refraction_coo__ - Convert airless RA, Dec to refracted RA, Dec in reference to a reference atmosphere.

## Eran Ofek (2025 Oct 13)

* __lcUtil.relZPfit__ - Perform and apply relative photometry to a MatchedSources object.
* __pipeline.generic.proc2MatchedSources__ - Create a MatchedSources object from a set of AstroImage/AstroCatalog objects.
* tools.math.stat.wmedian - big fixes.
* __tools.math.stat.mex.wmedian_mex__ - Weighted median MEX function.
* __tools.math.stat.mex.wmedianStd_mex__ - Weighted median and weighted std MEX function.
* __tools.math.stat.mex.wMeanStd_mex__ - Weighted mean, std, and error of the mean MEX function.
* __tools.math.stat.mex.rstd_mex__ - Fast mex for robust std using 0.25-0.75 quantiles.
* __timeSeries.period.mex.findLocalMax1__ - Find all local maxima above some threshold value (fast MEX).
* __AstroZOGY/dSdF__ - Populate DSDF - the dS/dFn (Fr=1) derivative for ZOGY subtraction.
* __AstroFileName.getFieldIDperVisit__ - (static) Recursively find all visit dir in the path and return the FieldID of each visit.
* __AstroDiff/overlapArea__ - Calculate the overlap area and corners between New and Ref images after registration.
* __imUtil.mask.rectangularMaskCorners__ - Return the four corners of a single-filled rectangular region og true in a logical matrix.
* __imUtil.mask.mex.rectangularMaskCorners_mex__ - (MEX) Return the four corners of a single-filled rectangular region og true in a logical matrix.
* __imUtil.patternMatch.distAngPairs_mex__ - (MEX) Find distance and angle between pairs of sources.
* __imUtil.patternMatch.perfTest__ - In several places perf tests and unit tests were added\.
* __cdhome__ - cd to home directory.
* __tools.math.fit.lsqNonLinWithFixed__ - lsqNonLinWithFixed - Fit a non-linear model while holding a subset of params fixed.
* __AstroDiff/checkSubAssymetry__ - Check that the number of positive and negative pixels, in the difference image, are consistent with each other.
* __imProc.match.matchReturnIndicesMulti__ - Match two catalogs in AstroCatalog objects, and for each source in Obj2, return all the matched sources in Obj1.
* __imProc.match.matchMulti_catsHTM__ - Match an AstroCatalog object with catsHTM catalog and return (all) multiple matches.
* __timeSeries.period.periodScargleNL__ - Vectorized Lomb–Scargle periodogram (no loops).
* __timeSeries.period.mex.periodScargle_mex__ - (MEX) Lomb-Scargle periodogram.
* tools.interp.interp_diff - x50 faster version of Bedssel interpolation.
* __imUtil.sources.mex.aperPhotBackXY_mex__ - (MEX) Given a cube in which each stamp ccontains centered source, perform aperture phot and back estimation around specified XY position.
* __imUtil.sources.mex.aperPhotBack_mex__ - (MEX) Given a cube in which each stamp ccontains centered source, perform aperture phot and back estimation around stamp center.
* __tools.math.geometry.mex.smallestRadiusBoundingCircle__ - Fast MEX for calculating smallest radius bounding circle in 2D geometry.
* tools.math.geometry.boundingCircle - added interface to the mex version.
* __celestial.coo.mex.boundingCircleSpherical_mex__ - Fast MEX for smallest bounding spherical circle (cap) via Welzl algorithm
* celestial.coo.boundingCircle - added interface to the mex version.
* __imProc.match.matchStars__ - Match input catalog in AstroCatalog/AstroImage/AstroZOGY object to known stars and add information to catalogs.
* __pipeline.last.quality.pointingRMS__ - Estimate the pointing accuracy of LAST using information in the DB.
* __io.files.saveAsync__ - Asynchronous save to MAT-file (returns prompt immediately).
* __imProc.io.saveProductImage__ - Save products in AstroImage object.

# Sep 2025

## Eran Ofek (2025 Sep 30)

* __pipeline.generic.prePrep__ - pre-preparation of astronomical images (cast, quality checks).
* __imProc.header.fixJD__ - Update JD to contain mid-exposure and fix JD (i.e., if JD is round, then read from DATE-OBS).
* __pipeline.generic.basicCalib__ - Basic calibration sub pipeline for dark, overscan, flat, fringing, and header JD fixing.
* __tools.math.stat.mex.quantile1__ - Fast MEX quantile over all dimensions in the array, for a scalar quantile fraction.

## Dana Kovaleva (2025 Sep 28)

* __astro.transmission.airmassSMARTS__ - calculate airmasses for multiple atmospheric constituents
* __astro.transmission.aerosolTransmission__ - aerosol transmission profile
* __astro.transmission.ozoneTransmission__ - ozone transmission profile
* __astro.transmission.rayleighTransmission__ - Rayleigh transmission profile
* __telescope.Optics.qeLegendre__ - Legendre polynomial model for instrumental transmission
* __telescope.Optics.qeSkewedGaussian__ - skewed Gaussian model for quantum efficiency 

## Eran Ofek (2025 Sep 25)

* __imUtil.cut.mex.trimImage__ - Fast crop/trim of images or cube by CCDSEC, using MEX.
* tools.array.cropMat - moved to obsolete package.
* __tools.array.mex.countAboveVal__ - Count the number of elements in the array above some value (MEX).
* __imUtil.quality.backgroundLevel__ - Check the quality of the image background to identify images with an excessive number of high-value pixels.
* __pipeline.last.path.pathProc__ - Get path to LAST proc data in local storage.
* __pipeline.last.disp.ds9_nightFieldCrop__ - Find LAST images by date, field, crop, in local disk and display and load into DS9analysis.
* __imUtil.quality.backgroundLevel__ - Check the quality of the image background to identify images with an excessive number of high-value pixels.
* __imProc.quality.backgroundLevel__ - Check the quality of the image background to identify images with an excessive number of high-value pixels.
* __imUtil.quality.histAnomaly__ - Search for anaomlies in image histogram.
* __imProc.quality.histAnomaly__ - Search for anaomlies in image histogram.
* __AstroImage/getFileNames__ - Get stored file names from AstroImage object.
* __VO.TopCat.searchTapList__ - (Static) Search Tap URL by its name.


## Eran Ofek (2025 Sep 20)

* __tools.math.fun.mex.sincos__ - Calculate sin and cos simultaneously using a fast mex function.
* __timeSeries.period.mex.powerspec_mex__ - Fast calculation of the power spectrum using MEX.
* __timeSeries.period.mex.powerspecMatrix_mex__ - Fast calculation of the power spectrum for a matrix, ignoring NaN, using MEX.

## Eran Ofek (2025 Sep 16)

* __telescope.obs.nearZenithFarFromMoon__ - Choose a point near zenith and far from the Moon (for focus).
* __pipeline.last.pipes.PipelineDemon/isFileInList__ - Check if File name is contained within the object file names.
* __AstroFileName/isCompressed__ - Check if file name corresponds to compressed file.
* __AstroFileName/isFileInList__ - Check if File name is contained within the object file names.
* __AstroFileName/compress__ - Compress files in AstroFileName object and modify FileType accordingly.
* __AstroFileName/uncompress__ - Uncompress files in AstroFileName object and modify FileType accordingly.
* __astro.stars.wdMassRadius__ - Approximate WD mass-radius relation.
* __AstroFileName/genFullPath__ - Generate path+file name for all scenarios.

## Eran Ofek (2025 Sep 14)

* __tools.math.stat.mex.median__ - Fast median function for arrays over a single dim.
* __tools.array.mex.conditionalReplace__ - (MEX) Conditional replace: Given M,A,B,V perform: M(A>B)=V; _Old version obsolete_
* __tools.array.mex.diluteArray_MinMax__ - Fast mex function for dilute array like: Array(1:Step:end) and returning min and max. _Old version obsolete_
* __tools.array.mex.diluteArray__ - Fast mex function for dilute array like: Array(1:Step:end). _Old version obsolete_
* __tools.array.mex.bitsetFlag__ - Set bit val of selected elements in an array (Fast MEX function). _Old version obsolete_
* __tools.array.mex.bitorArray__ - (MEX) Perform a bit-wise or operation along all elements in an array. _Old version obsolete_
* __tools.array.mex.bitandArray__ - (MEX) Perform a bit-wise and operation along all elements in an array. _Old version obsolete_
* __tools.array.mex.onesCondition__ - (MEX) Performs: Result = ones(size(MatR2), ClassImage); W_Max(MatR2>Radius2) = Val
* __tools.math.stat.mex.medianMeanStd__ - Fast (mex) calculation of median, mean, and std.
* __astroView__ - Minimal DS9-style image viewer.


## Eran Ofek (2025 Sep 8)

* __plot.plotWithDensityContours__ - Plot X–Y points, but switch to density contours in bins whose point count exceeds a threshold.
* __plot.plotSignedLogY__ - Plot logarithmic Y axis for both positive/negative values, by using two subplots.
* __pipeline.last.pipes.ForcedPhotServer/selectRequest__ - Select entries from request_table using optional constraints.
* __pipeline.last.pipes.ForcedPhotServer/selectObservations__ - Select entries from forcedphotsub_output using optional constraints.
* __VO.TNS.downloadAll__ - Download the TNS public objects CSV (ZIP), unzip, and read into a table.
* __VO.TNS.queryTNS__ - Query TNS by object name OR position, with constraints.
* __tools.table.reorderColumnsGUI__ - GUI for reorder and deleting columns in table.


# Aug 2025

## Eran Ofek (2025 Aug 31)

* __VO.TopCat__ - A new class for accessing TopCat via the TAP protocol using ADSQL.
* __imUtil.frt.mex.radonCenterLine_mex__ - Calculate Radon transform through the image center (only) using mex.

## Sasha Krassilchtchikov (2025 Aug 26)

* __MatchedSources.createFromDBqueryTable__ - sort the output table of a DB query by unique epochs (defined as image ids)  and read it into a MatchedSources object 

## Eran Ofek (2025 Aug 21)

* __db.Db.addNewColumnsToExistingTable__ - Add new columns to existing table.

## Sasha Krassilchtchikov (2025 Aug 11)

* __catsHTM.getExtCatData__ - given a source table as a DB query output, retrieve source data from external catalogs according to the MergedCat mask 

# Jul 2025

## Yossi Shvartzvald (2025 Jul 31)

* __pipeline.last.reference.buildRefGrid__ - build a reference grid for LAST (not yet the reference images themselves)

## Sasha Krassilchtchikov (2025 Jul 29)

* __db.search.querySourcesByField__ - Given the sky field name(s), construct a query to search a source DB table on these fields with optional constraints on time (JD), mount, camera, subimage 

## Sasha Krassilchtchikov (2025 Jul 14)

* __pipeline.last.insertDB.insertArchiveRawImages2DB__ - populate the raw_images table (a number of differences from populating proc/coadd)

* __pipeline.last.reference.searchRef__ - for each new image from an input AstroImage stack find all the overlapping LAST reference images 
* __celestial.healpix.neighbors__ - For a given HEALPix index and resolution find indices of all the neighbors
* __celestial.healpix.pix2xyf__ - Convert a NESTED HEALPix pixel index Ipix to (X, Y, F [face number]) 
* __celestial.healpix.xyf2pix__ - Convert (X, Y, F [face number]) to HEALPix pixel index Ipix in the NESTED scheme
* __celestial.healpix.increasePixelResolution__ Given NESTED Ipix @ Nside0 calculate the corresponding indices at Nside1 > Nside0 
* __celestial.healpix.decreasePixelResolution__ Given NESTED Ipix @ Nside0 calculate the corresponding indices at Nside1 < Nside0 

## Eran Ofek (2025 Jul 9)

* tools.table.sprintf_table - added an 'AddHeader' option (to add VizieR style header).
* __imUtil.asteroids.fitMotion__ - Fit small-angle motion on sky.
* __tools.math.fit.fitPoly_PointsAndSlopes__ - Fit a polynomial using points and first-derivative constraints.
* __imUtil.asteroids.fitMotionGreatCircle__ - Fit Long(time) and Lat(time) to a great circle motion.
* __pipeline.last.asteroids.reportFastInVisit__ - Search for fast asteroids to report and generate reports
* __Component/writeLogMessage__ - write a log message to screen and log file.
* __pipeline.last.pipe.ForcedPhotServer__ - Forced Photometry Serrver class.
* __AstroFileName.getBaseFieldID__ - (static) Extract the base fieldid from a full fieldid (i.e., the first dot-seperated literal).

## Sasha Krassilchtchikov (2025 Jul 03)

* __db.mex.query__ - a new function to query a ClickHouse DB through the native port (9000) and correct output column types (note: the function requires Matlab 2023a or above)

# Jun 2025

## Eran Ofek (2025 Jun 16)

* __MatchedSources/getLC_nearest__ - Get LC and data of nearest source to some coordinates.
* __telescope.Scheduler/cleanTargets__ - Clean targets from list if StopJD exceeds current JD.
* AstroHeader/julday - Add an optional 'KeyJD' input, that allows for fast extraction of JD.
* db.Db/createTable - now supports also DEFAULTS.
* __pipeline.last.pipes.ForcedPhotServer__ - A class for forced photomery demon of LAST.
* __db.Db/isConnected__ - Check if object is connected.
* __AstroHeader/getValSimple__ - Get header keyword value / simple version (no synonyms and conversions).

## Sasha Krassilchtchikov (2025 Jun 05)

* __telescope.obs.optimalCoverageProbMap__ - optimal coverage of a sky probability map with circular FOVs (a K-D tree based algo)

# May 2025

## Sasha Krassilchtchikov (2025 May 31)

* __celestial.polygon.polygon_boolean_operations__ - check intersection and mutual containment of spherical polygons 
* __celestial.healpix.rasterize_polygon__ - rasterize a spherical polygon into HEALpix at a given resolution
* __celestial.polygon.spherical_polygon_circum_circle__ - given a sky polygon, get the approximate coordinates of the center and the radius of its circum circle 
* __db.search.imagesContainingPoint__ - given a sky point, yield a list of DB images covering the point 
* __db.search.imagesIntersectingPolygon__ - given a sky polygon, yield a list of DB images a) intersecting with it b) containing it c) contained in it  

## Eran Ofek (2025 May 3)

* __AstroDiff.convertFromAstroImage__ - (Static) convert AstroImage to AstroDiff
* __AstroZOGY.convertFromAstroImage__ - (Static) convert AstroImage to AstroZOGY
* __telescope.Scheduler/editInspectTable__ - edit and inspect scheduler list.
* __tools.args.updateParFromConfig__ - Update function arguments from a config. This function replaces the tools.code.updateParFromConfig function.
* __MatchedSources/calcRMS__ - calculate rms of a property (field) vs. its mean.
* __tools.WebServer__ - A class for running a server that insert records to DB by HTTP requests (two servers are available: python and java).
* MatchedSources/bestMag - Add a new (default) algorithm. Dividing the stars according to magnitude cut at which error of one mag type dominates.

# Apr 2025

## Eran Ofek (2025 Apr 27)

* __plot.selectPointsInPoly__ - Given a plot with data points, interatively plot a polygon and choose points inside polygon.
* __tools.table.sprintf_table__ - sprintf table values with format and latex options.
* celestial.OrbitalEl/searchMinorPlanetsNearPosition - Add optional angular speed to output table.
* __imUtil.image.getValPos__ - Get value of image at list of pixel positions.
* __tools.hist.mid__ - Return the midpoint between successive data points in a vector.
* __db.Db/fetch__ - Fetch data from DB .
* __db.Db/genQueryGroupBy__ - Generate a select group by query.
* __tools.array.notIndexVector__ - Given a vector length and a list of indices, return the list of the complement indices.
* __telescope.Scheduler/removeEntries__ - Remove entries by index or exact field name from scheduler.
* __tools.gui.editInspectTable__ - editable viewer and inspection tool for table T.
* __pipeline.last.pipes.VisitVariability.plotLC__ - (static) Given a table line, plot LC.
* __imProc.sub.properSubtraction__ - Perform ZOGY proper subtraction.
* __imProc.sub.forcedPhotSub__ - Forced photometry for subtraction images and its meta data.
* __pipeline.last.phot.forcedPhotSubLAST__ - Forced photometry on LAST subtracted images.

# Mar 2025

## Eran Ofek (2025 Mar 31)

* __imUtil.asteroids.generateReportMPC_ADES__ - Generate MPC report in new XML ADES format.
* imUtil.frt.createLine - Updated: adding partial line treatment.
* __BitDictionary/query__ - Execute a logical string-like query on bit names and return the logical result.
* __imProc.cat.findBit__ - Execute a logical findBit or a string-like query on bit names and return the logical result. The input may be an AstroCatalog, table, or a matrix.
* __imUtil.background.backgroundOption__ - Estimate background/variance of an array using pre-defined functions.
* __imUtil.background.backgroundCore__ - Estimate background and variance in a single matrix. This is the core function that is used for background and variance estimations.
* imUtil.background.background - Started modifying- use imUtil.background.backgroundCore, and add Mask, Min, Max arguments. Need to test (currently in if 1==0 block).
* __lcUtil.zp_fit2D__ - Fit a 2-D instMag-refMag surface as a function of X and Y to each epoch in MatchedSources  and subtract it from the instMag such that the instMag will be corrected for positional zp.
* MatchedSources/plotRMS - Added arguments 'RemoveFlags' and more to remove sources from plot.
* lcUtil.zp_meddiff - Added option to remove data points with specifc flags.
* __lcUtil.reportPowerSpec__ - Return max power spectra and corresponding frequency for each source in MatchedSources object.
* __lcUtil.reportPolyHyp__ - Return DeltaChi2 between 0 and N polynomials for each source in MatchedSources object.
* __lcUtil.reportMotion__ - Return proper motion fit for each source in MatchedSources object.
* __lcUtil.reportCorr__ - Return correlation coef. and p-val between selected fields in MatchedSources object.
* __lcUtil.reportFlareAboveNan__ - Search for flare events above NaN (non detection) background.
* __lcUtil.reportRunMean__ - Search flares/dips using run-mean filter.
* __lcUtil.reportRMS__ - Report the rms of each source in units of sigma above mean.
* __lcUtil.variabilityAnalysis__ - Perform variability analysis and search on a MatchedSources object.
* __imUtil.image.histAnomaly__ - Search for anaomlies in image histogram.
* __pipeline.last.pipes.VisitVariability__ - A new class for searching for variable sources in visit-level data.
* __imUtil.asteroids.fitFastMotion__ - Search fast-moving asteroids in RA/Dec matrices of epochs vs. src.
* __lcUtil.fitFastMotion__ - Search fast-moving asteroids in MatchedSources object.
* __tools.os.sudo_system__ - Execute system command with sudo.
* __SpecTrace/background__ - Populate the background and variance in Lineraized trace image
* __SpecTrace/aperphot__ - Extract aperture photometry as a function of wavelength from linearized trace image .
* __imProc.calib.applyZP_AperCorr__ - Apply ZP and aperture corrections to magnitude columns.
* __db.Db.convertClass2DB_Class__ - (static) Convert matlab class names to DB class names.
* __db.Db.generateID__ - (static) generate ID for DB.
* __AstroFileName.jd2datedir - (static) convert JD to date dir of the form: YYYY/MM/DD (changed at local noon).
* __pipeline.last.pipes.VisitVariability.getLocationFromDB__ - (static) Given a table of variable/fast moving - generate visit path.
* __pipeline.last.pipes.VisitVariability.getProductFromDB__ - (static) Given a fast moving or visit variability entry - get coadd or MatchedSources product.
* __tools.table.colClass__ - Return the classes of the columns in a table.
* __pipeline.last.pipes.VisitVariability.getLC__ - (static) Given a table of variables - get objects LC.

# Feb 2025

## Eran Ofek (2025 Feb 28)

* imUtil.relPhot - new package. Moved imUtil.calib.lsqRelPhoto to this package.
* __imUtil.relPhot.fit2Dphot__ - Fit a 2D X & Y dependent photometric zero point to instrumental mag.
* __timeSeries.period.perid_FalseAlarmRedNoise__ - Return the simulations of the power-spectrum of a light curve with a red-power-law spectrum.
* __telescope.Scheduler/plotMountConstraints__ - Plot Az/Alt mount constraints.
* telescope.Scheduler/yearlyVisibility/dailyObservability - now also accept RA/Dec
* __telescope.Scheduler/getSunSetRise__ - Get Sun rise/set above some reference altitude.
* __telescope.Scheduler/mountConstraintsAnalaysis__ - Analyze mount obscuration constraints for target visibility.

## Eran Ofek (2025 Feb 3)

* __AstroFileName/updateTime__ - Update time according to actual file real-time stamp.
* __AstroFileName/isFileExist__ - Check if files in AstroFileName object exist in their path.

# January 2025

## Eran Ofek (2025 Jan 25)
* __imUtil.spec.waveCalib.matchLines_Scale__ - Given a list of observed and reference lines, estimate the wavelength calibration scale between the two lists.
* __imUtil.spec.waveCalib.matchLines_Shift__ - Given a list of observed and reference lines with the same scale, estimate the wavelength calibration shift.
* __imUtil.spec.waveCalib.matchLines__ - Given a reference and new line lists, find the best scale and shift and match the lines.
* __celestial.healpix.pixelSons_nested__ - Given a nested pixel index, returns the 4 pixels in the next Nside level.
* celestial.healpix.coneSearchRecur - name changed (previously: celestial.healpix.coneSearch) some improvements, but this function is now not recommended (as it is a factor of 4 slower).
* __celestial.healpix.coneSearch__ - cone search for healpix pixels (fast version).
* __imProc.spec.trace.traceByCollapse__ - Find, fit and linazrize traces from spectra in an AstroImage, and output a SpecTrace object.
* __imUtil.spec.trace.traceByCollapse__ - previously: imUtil.spec.trace.trace
* __SpecTrace__ class.
* __SpecTrac/setTrace__ - Set a trace into the SpecTrace object.
* __tools.cell.cellcell2mat_nan__ - Convert array of cells of cells to numric array.
* tools.array.unique_count - now works also on strings and use several algorithms. Default algorithm is orders of magnitude faster.
* __tools.math.fft.mex.unwrap_mex__ - unwraps radian phases P by changing absolute jumps greater than pi to their 2*pi complement (20 times faster than matlab).
* __tools.hist.mex.histcounts1regular__ - 1D histogram with regular (evenly spaced) grid (mex). x2.6 faster than matlab.
* __tools.array.mex.diluteMatrix__ - Dilute an array. Select every Nth element from an arry into a column vector.
* __tools.array.mex.diluteMatrix_MinMax__ - Dilute an array and select values between Min and Max.
* imUtil.background.modeVar_LogHist - speed up.
* __db.search.queryConeSearch_Healpix__ - Given RA and Dec, construct a query to search a DB table by Healpix pixel indices.
* __db.search.queryCooBoxConstraints__ - Generate approximate constraints for a coordinates box search. (used to be in db.Db static).
* __tools.math.stat.mex.std_madmean_mex__ - Std using the mean absolute deviation (mad) function (MEX).
* __pipeline.last.coadd.checkRefStatus__ - Check that the reference image exist with all its metadata.
* __imUtil.background.modeVar_Hist__ - Mode and variance estimator based on histogram fitting. New faster function NEED TO TEST ON REAL IMAGES.
* __io.files.dirUsingFind__ - Fast, recursive, dir-like command implementing linux find function.
* __pipeline.last.queryDB.searchVisitsByCoo__ - Search LAST visits by coordinates.

## Sasha Krassilchtchikov (2025 Jan 1)

* __pipeline.last.insertDB.insertArchiveImages2DB__ - scan a tree of archive data and insert visit-level (coadd) image data into a DB 
* __pipeline.last.insertDB.insertArchiveCatalogs2DB__ - scan a tree of archive data and insert individual catalog data into a DB 
* __pipeline.last.insertDB.insertArchiveCoaddCatalogs2DB__ - scan a tree of archive data and insert visit-level (coadd) catalog data into a DB 
* __pipeline.last.insertDB.insertArchiveAsteroids2DB__ - scan a tree of archive data and insert visit-level (coadd) asteroid data into a DB

# December 2024

## Eran Ofek (2024 Dec 29)

* __pipeline.last.queryDB.table2path__ - Given table with entries from last_visits DB table, prep full path + file nemaes to images.
* __pipeline.last.queryDB.loadTable__ - Given a table output from last_visits query, load all the data products belonging to some Level/Product.
* __pipeline.last.quality.checkCoordinatesFieldID__ - Given a table of images queried from DB, check that the coordinates and fieldid are consistent with the master fieldid table.
* __pipeline.last.queryDB.coo2fieldid__ - Convert RA/Dec to LAST fieldid, CamNum, CropID that contains the coordinate.
* __db.Db.genCooBoxConstraints__ - Generate approximate constraints for a coordinates box search, taking into account poles and RA zero crossings.
* __io.files.uncompress__ - Uncompress gzip/bzip2/fz files, with an option to keep/delete compressed files.
* __pipeline.last.coadd.coadd__ - Coadd LAST images by coordinates or fieldid/camnum/cropid.
* __pipeline.last.queryDB.searchVisits__ - Search LAST visits by coordinates or fieldid/camnum/cropid.
* __plot.plotLineHoriz__ - Plot the horizontal line over current axis
* __plot.colorMarkerOrder__ - Generate a set of colors and marker types for plotting
* __celestial.healpix.nRing__ - Number of rings in healpix.
* __celestial.healpix.latitudeRings__ - Return a vector of the latitudes of healpix rings, and the number of pixels in each ring.
* __celestial.time.isUTC__ - (Linux only) Check if the computer time zone is UTC.
* __pipeline.last.path.constructRefDir__ - Construct references image directory in LAST or storage machines.
* __plot.ZoomInset__ - A class for create and control a zoom inset in existing Figure.
* __plot.ginputKeyboard__ - Click on figure using mouse and keyboard, and get position and keyboard value.
* __imUtil.spec.waveCalib.interactiveWaveCalib__ - Interactive wavelength calibration by line marking.
* __imUtil.spec.waveCalib.fitWaveCalib__ - Robust polynomial fitting of pixel position and wavelength.
* __tools.math.fit.fitLinearPoisson__ - Fit a linear model to data with Poisson noise (e.g., counts).
* __pipeline.last.coadd.findReference__ - Find reference images based on fieldid, camnum, cropid.
* __AstroImage.readProducts__ - (static) Read all products associated with an image.
* __pipeline.last.coadd.loadReference__ - Load LAST reference image.

## Yossi Shvartzvald (2024 Dec 15)

* __ultrasat.tools.calcSlew__ -  Calculate ULTRASAT's slew time between targets. Including verification of trajectory distance from Sun/Moon/Earth

## Eran Ofek (2024 Dec 14)

* __PasswordsManager/getAllData__ - Get the content of the Passwords.yml file.
* __PasswordsManager/getProjects__ - Get the list of all project names stored in the Passwords.yml file.
* __PasswordsManager/getAllKey__ - Get a specific Key (e.g., user or password) for all projects.
* __PasswordsManager/toStruct__ - Convert the Passwords.yml to a structure array of passwords.
* __PasswordsManager/getUserPassword__ - Get User/Pass for specific project and user.
* db.Db - Adding PasswordsManager treatment (using getter for the Password property).
* __db.Db/disconnect__ - db disconnect.
* __db.Db/delete__ - db destractor.
* __db.Db.genWhereClause__ - (Static) Generate SQL WHERE clause from constraints.
* __db.Db.genQuery__ - (Static) Generate an SQL query programmatically from constructs.
* __imUtil.mask.maskByPos__ -  Generate a logicals mask of good pixels based on ranges of positions to ignore.
* __imUtil.spec.trace.trace__ - Find, fit and linazrize traces from spectra in an image.


## Sasha Krassilchtchikov (2024 Dec 11)

* __pipeline.LAST.insertArchiveCatalogs2DB__ - scan a tree of LAST archive data and insert catalog data into a database with the help of db.Db class tools

## Eran Ofek (2024 Dec 04)

* __AstroHeader/deleteComment__ - Delete all comments from the header, or empty comments.
* __telescope.Scheduler/selectRows__ - Select rows from Scheduler target list.
* __telescope.Scheduler/fieldsCoverHealpix__ - Given a list of healpix pixels, return the indices of target fields that contains the healpix pixels.

## Sasha Krassilchtchikov (2024 Dec 01)

* __ultrasat.measureLabPSF__ - measure basic PSF properties in a single-source ULTRASAT image (mainly for use by ELOP)

# November 2024

## Sasha Krassilchtchikov (2024 Nov 25)

* celestial.search.isPointInsidePolygon - now can be used with a list of sky points
* __ultrasat.tools.extinction__ - get FOV-averaged A_U values for a list of sky points
* __ultrasat.tools.getFOVcorners__ - given the aimpoint, get the 4 x 2 matrix of sky coordinates of the FOV corners (w/account of the gap)
* __ultrasat.tools.getFOVcircle__ - given the aimpoint, get the 300 x 2 matrix of sky coordinates of the 7.19 deg circle around it 

## Eran Ofek (2024 Nov 25)

* __tools.math.geometry.integralShiftedGaussianInCircle__ - calculate the integral of a 2-D Gaussian within a circle shifted from the Gaussian center.
* __telescope.spec.fracOfLightWavelengthInFiber__ - Calculate the effect of color refraction on the spectrum using circular slit (fiber).
* __io.files.deleteZeroSizeFiles__ - Delete from current directory files with zero size.
* __imUtil.psf.fwhm_fromMoments__ - Estimate the FWHM of stars in image by finding stars and measuring their 2nd moment.
* __telescope.Scheduler/populateMountAltConstraints__ - populate MountAltConstraints.
* __telescope.Scheduler/searchFieldName__ - Search target list by FieldName (exact or substring).
* __telescope.Scheduler/coneSearch__ - Search indices of targets in list by coordinates
* __telescope.geometry.obstractionModelLAST__ - Construct and plot enclosure and telescope obstraction model for LAST
* __io.files.read_pkl__ - Read python pkl files into matlab.
* __tools.math.fun.vShape__ - Construct a V shape function.
* __imUtil.psf.fitVshape__ - Fit a V-shape function with two free parameters: MinX, MinY


## Sasha Krassilchtchikov (2024 Nov 18)

* __tools.class.char2int64__ - convert int64 values written as char (as FITS headers cannot be int64) back to int64 (for the needs of the DB) 
* __FITS.correctHeader__ - check and correct headers of FITS files in a given directory according to a list of keywords and values 
* __pipeline.LAST.correctFITShead__ - a wrapper to run __FITS.correctHeader__ in a tree of archive directories
* __pipeline.LAST.insertArchiveImages2DB__ - scan a tree of LAST archive data and insert image header data into a database with the help of db.Db class tools 


## Eran Ofek (2024 Nov 12)

* __getJPL_smallBodyByCoo__ - Search for small bodies near position and time using JPL horizons.
* __imUtil.psf.fwhm_fromACF__ - Estimate FWHM using the auto-correlation function.
* __telescope.Scheduler/plot__ - plot a sky map with fields position in Aitoff projection.
* __tools.string.convert2strings__ - Convert numeric or char array to strings array and remove trailing/leading spaces.
* __celestial.galaxies.isInsideLMC__ - Check if coordinates is within the LMC footprints.
* __celestial.galaxies.isInsideSMC__ - Check if coordinates is within the SMC footprints.
* __tools.table.table2cellOfCols__ - Convert a table into a cell array of columns which are numeric vectors.
* pipeline.last package - reorganization and sub-packages.
* __AstroFileName.fileTemplate__ - (Static) Generate (a single) file template name with optional wild cards based on specific literals.
* __AstroFileName.dirLiteral__ - (Static) dir-like function with user-provided literals that returns a populated AstroFileName.
* __AstroFileName/repProp__ - Make sure that the length of all FIELDS and PATH_FIELDS is the same by repmat these fields.


# October 2024

## Eran Ofek (2024 Oct 30)

* celestial.time.barycentricJD - adding options for input time in various time scales (UTC|TT|TDB).
* __imProc.db.generateImageID__ - Generate image 'unique' ID and store it in the header.
* __AstroFileName/insertWildCards__ - Generate file names with wild cards at specific literals.
* __AstroFileName/findImagesOfVisit__ - Given a single image name, find in the current dir all images in the same visit.
* __astro.atmosphere.rayleighScattering__ - Approximate Rayleigh Scattering absorption in the earth's atmosphere as a function of wavelength
* __astro.atmosphere.aerosolScattering__ - Approximate Aerosol Scattering absorption in the Earth's atmosphere as a function of wavelength
* __telescope.Scheduler.demon__ - (Static) Execute scheduler in listening mode.
* __celestial.coo.mex.hadec2azalt__ - Convert HA/Dec to Az/Alt (fast mex version).
* __celestial.coo.mex.haversine_ScalarArray__ - Spherical distance using the havesine formula (fast mex).
* __celestial.coo.mex.haversineApprox_ScalarArray__ - Small distance approximation for spherical distance (fast mex).
* __celestial.coo.mex.haversineThresh_ScalarArray__ - Above threshold spherical distance using the havesine formula (fast mex).
* tools.math.stat.rstd - Added two new (faster) algorithms. The default remains the same, but please consider switching to Algo=1
* __imProc.db.insertImages__ - Insert images (headers) to DB.
* __db.util.read_xls2tableFormat__ - Read xls file containing DB table definitions and prepare structure.
* __db.Db.table2csv__ - (Static) Convert table to csv file.
* __db.Db/insertCharDump__ - Insert entries in table object into ClickHouse table using char dump (direct insert).
* __db.Db/insertCsv__ - Insert table object or csv file into ClickHouse table using csv format insert (bulk).
* __imProc.db.insertCatalog__ - Insert catalogs in AstroImage to DB.

## Sasha Krassilchtchikov (2024 Oct 10)

* __pipeline.DemonLAST__ - introduced options to re-reduce individual raw images and custom sets of raw images outside of the standard LAST directory structure [new flags: 'NonStandardNew= '' ('non-standard new dir'), 'UpdateStatusFile' = true, 'UnpackRaw' = false, 'RepackRaw' = false] 
* __imProc.psf.fwhm__ - changed the default Step size passed to __imUtil.psf.curve_of_growth__ to 0.5 [pix] (with Step = 1 for best LAST seeing FWHM was undetermined or overestimated by ~ 10%)  

## Eran Ofek (2024 Oct 8)

* __tools.bit.bitEncode__ - Encode values as bits in integer
* __tools.string.sprintf2string__ - Given an array of numbers (or chars) create a string array using sprintf formatting.
* __tools.table.table_cell2string__ - Given a table object, convert columns in cell array format to strings
* __AstroFileName__ - New class for managing file names and paths (to replace FileNames)
   * AstroFileName, findFirstLast, genFile, genFull, genPath, genProducts, genRefPath, generateSubDir, getDateDir, groupByCounter, groupByTimeGaps, isemptyFile, julday, julday2time, juldayFun, moveImages, nFiles, readFromHeader, reorderEntries, selectByDate, selectByPropVal, selectLastJD, selectNearest2JD, setTestData, sortBy, sortByFunJD, sunAlt, validTimes, validate, write2header
* __db.Db__ - New db class to access and manipulate ClickHouse DB.
* __timeSeries.period.period_fitfourier_getH__ - Construct a design matrix for time series, harmonies, polynomials and constants to use for fitting a periodicity.

# September 2024

## Eran Ofek (2024 Sep 30)

* __imUtil.image.findMaxNearPos__ - Given an image and list of coordinates, find max values near the list of positions.
* __imUtil.ccdsec.ccdsecStr2num__ - Convert CCDSEC in string format to [Xmin, Xmax, Ymin, Ymax] matrix.
* __imUtil.header.headers2table__ - Export headers in AstroHeader/AstroImage into a table.
* timeSeries.period.period_fitfourier - updated with new capabilities.
* __MatchedSources/match2AstroCatalog__ - Match sources in MatchedSources object to sources in AstroCatalog.
* new __celestial.healpix__ package
* __celestial.healpix.ang2pix__ - Convert lon/lat to the index of the nearest healpix pixel.
* __celestial.healpix.coneSearch__ - cone search for healpix pixels.
* __celestial.healpix.isInside__ - Check if a given point (Lon, Lat) is inside a specified HEALPix pixel.
* __celestial.healpix.nPix__ - Return the number of pixels in healpix given its Nside.
* __celestial.healpix.uniqueId2pix__ - Convert healpix unique Id to Nside and pixel index.
* __celestial.healpix.pixRadius__ - Return the healpix radius, given its NSide. 
* __celestial.healpix.pixBoundries__ - Return healpix pixel boundries corners.
* __celestial.healpix.pix2uniqueId__ - Return healpix unique Id from Nside and pixel index.
* __celestial.healpix.pix2ang__ - Return the lon/lat of the centers of the healpix pixels given their index.
* __celestial.healpix.mex.pix2ang_nested__ - pix2ang/nested.
* __celestial.healpix.mex.pix2ang_ring__ - pix2ang/ring.
* __celestial.healpix.mex.ang2pix_nested__ - ang2pix/nested.
* __celestial.healpix.mex.ang2pix_ring__ - ang2pix/ring.


## Sasha Krassilchtchikov (2024 Sep 23)

* __telescope.obs.optimal_route__ - Optimize order of visits to a set of sky points in terms of distance 
* __imProc.art.simulateImage__ - Simulate a sky image from source PSF and source magnitude distribution in the field 


## Sasha Krassilchtchikov (2024 Sep 18)

* __imProc.sources.mextractor__ - a first working version of multi-iteration PSF fitting complex (iteratively find and measure objects in a stack of AstroImages)
* __imProc.sources.unitTest__ - a test case for __imProc.sources.mextractor__
* __imUtil.trans.shift_fft__ - added a new (non-default!) algorithm with Gaussian smoothing and zero-padding in the frequency domain in order to filter out parasite high frequency noise

## Eran Ofek (2024 Sep 2)

* __telescope.Scheduler/isNewNight__ - Check if new night
* __telescope.Scheduler/timeSinceSunSet__ - Time (days) since last Sunset.


# August 2024

## Eran Ofek (2024 Aug 26)

* __imUtil.interp.interp2nearest_mex__ - Fast (mex) 2D nearest interpolation for output grid defined by row and column vectors.
* __tools.math.stat.median1__ - Fast median of a vector without ignoring NaNs, using mex.
* __tools.array.conditionalReplace__ - Perform an operation of the type: M(A>B)=V, where M and A are arrays, using mex.
* tools.cell.isempty_cell - A much faster mex version. Now mex is used by default.
* tools.cell.isnan_cell - A much faster mex version. Now mex is used by default.
* tools.find.mfind_bin - Add mex option (faster) based on Dan's work.
* __tools.hist.histcounts2regular_mex__ - Fast 2D histogram in a regular grid (mex).
* __tools.math.geometry.pitagoras__ - Pitagorian distance sqrt(X.^2+Y.^2) using mex.
* __tools.array.sumInRange__ - Approximate summation of all elements that are not NaN and between MinVal and MaxVal (mex).
* __tools.array.sum2InRange__ - Sum of squares of an array for all values that are not NaN and between MinVal and MaxVal (mex).
* __tools.find.mex.findEqual__ - Find values in an array (fast mex version of find).
* __tools.hist.mex.histcounts1regular_mex__ - 1D histogram of a single/double vector in a regular, equally spaced, grid (fast mex).
* __tools.find.mex.findSmallerFirst__ - Find the index of the first element in an array which is smaller then some value (fast mex).
* __tools.find.mex.findLargerFirst__ - Find the index of the first element in an array which is larger then some value (fast mex).
* __tools.array.cropMat__ - Crop matrix using mex code. In some cases this is faster. Depands on size and type.
* __tools.math.filter.mex.conv1__ - 1D convolution (fast mex implementation).
* __tools.array.mex.countNaN__ - Count the number of NaN in an array (fast mex function).
* __tools.array.mex.countVal__ - Count the number of times Value appears in an array (fast mex). [Replacing an old slower version].
* __tools.math.stat.mex.minmax__ - Calculate the min and max of an array of any dimension in one pass (fast mex).
* __tools.array.mex.squeezeSumCubeMatNorm__ - Fast mex for the operation: squeeze(sum(WInt.*MatXcen,[1 2],'omitnan')).*Norm.
* __tools.math.stat.mex.meanStdSum_2Dcols_IgnoreNaN__ - Calculate mean std, and sum of a 2D matrix, over first dimensions, ignoring NaNs (fast mex).
* __tools.math.stat.mex.meanStdSum_AllDim_IgnoreNaN__ - Calculate mean std, and sum of an array, over all dimensions, ignoring NaNs (fast mex).
* celestial.INPOP/getPos - Expediting its speed for single evaluation, by pre-calculating Tstart, Tend, Tmid.
* __tools.math.stat.mex.squeezeStdCube_Dim12__ - Fast mex for squeeze(mean(A,[1 2],'omitnan')) and squeeze(std(A,0,[1 2],'omitnan'))
* __tools.array.mex.squeezeSumAmultB_Dim12__ - A fast mex for calculating: squeez(sum(A.*B,[1 2])).*Norm.
* imUtil.image.moment2 - Added UseMex option using: tools.math.stat.mex.squeezeStdCube_Dim12 and tools.array.mex.squeezeSumAmultB_Dim12

# July 2024

## Eran Ofek (2024 Jul 19)

* __imProc.vo.getLinkForSource__ - Get URL link for source in an AstroCatalog/AstroImage/AstroDiff/...


## Eran Ofek (2024 Jul 18)

* __imUtil.properSub.dSdPn__ - Calculate the dS/dP_n (Fn=Fr=1) derivative for ZOGY subtraction.
* AstroZOGY changes: (1) added S\_delta, S\_ext properties to store the S image for delta function and extended PSF; (2) modify AstroZOGY/subtractionS; (3) Added new arguments; (4) populate S_ext and S_delta.
* __io.files.WaitForNewFile__ class - A class for fast recursive search of files with some criteria, including files created after some reference file. Including several methods.
* __io.files.findFiles__ - Find files using various criteria (UNIX only).
* __tools.timeStamp.getTimeStamp__ - Get time stamp for now.
* __tools.timeStamp.writeMsg__ - Write Msg with time stamp to file.
* __tools.timeStamp.readMsgFile__ - Read msessages and time stamps from file.
* __telescope.Scheduler__ - A new class to replace __celestial.Targets__, including many new functions.
* __pipeline.generic.readAndQualify__ - Read a set of images into AstroImage, update their headers, and check quality.
* __pipeline.last.cleanVisitsVer__ - Clean visits in LAST archive according to their version (e.g., remove all non v0 versions').
* __pipeline.last.prepVisitCat__ - Prepare a local catalog of visits, or update the visits catalog.
* __celestial.coo.findInBox__ - Given a list of corners of multiple fields, check if a given coordinate (scalar) is within these fields.

# June 2024

## Ruslan Konno (2024 Jun 27)

* __pipeline.last.runTransientsPipe__ - Run the transients search, takes in a visit directory, performs subtraction and transients search

## Eran Ofek (2024 Jun 19)

* __telescope.sn.sn_det_psf__ - Calculate S/N for detection of a Gaussian PSF.
* __telescope.sn.sn2flux__ - Convert S/N for dtection to Flux, given background and PSF.
* __imUtil.properSub.dSdF__ - Calculate the dS/dFn (Fr=1) derivative for ZOGY subtraction.
* __AstroZOGY/get.DSDFn__ - Getter for the dS/dFn (Fr=1) derivative for ZOGY subtraction.
* __celestial.INPOP.ecliptic_2eqJ2000__ - (Static) Rotate [X;Y;Z] Ecliptic coordinates to Equatorial J2000 coordinates.

## Sasha Krassilchtchikov (2024 Jun 13)

* __imProc.art.injectSources__ - inject/subtract source images at given pixel positions of an AstroImage
* __imProc.art.unitTest__ - test of the __imProc.art.injectSources__ functionality: adding artificial sources to a real image 

## Eran Ofek (2024 Jun 3)

* __pipeline.DemonLAST.findAllVisitsDir__ - (Static) Get all proc visits directories under some base path.
* __MatchedSurces.readAndAnalyze__ - (Static) Read MatchedSources files from a list an execute an analysis function.
* __lcUtil.searchVarCoherent__ - Search for coherent (period/flaring) variable in a MatchedSources object.


## Sasha Krassilchtchikov (2024 Jun 2)

* __imUtil.art.injectStamps__ - replaced by several smaller-size functions (see below)
* __imUtil.art.injectArtSrc__ and __imUtil.art.directInjectSources__ -- as a bit ULTRASAT-specfic and not employed elsewhere, moved inside __ultrasat.usim__ ; their general functionality is now available included into the new __imUtil.art__ functions listed below
* __imUtil.psf.shift_resample_rotate__ - resample a PSF stack / cell array downto Oversampling = 1, make it odd-sized, rotate, and shift
* __imUtil.art.createSourceCube__ - given a list of source positions, their fluxes, and a cube / cell array of their PSFs, build a cube / cell array of fluxed PSF stamps, optionally rescaled, rotated, made odd-sized, and shifted to whole pixel positions
* __imUtil.art.addSources__ - inject odd-sized fluxed source images (PSFs) prepared with __imUtil.art.createSourceCube__ into whole pixel positions of an image; NB: the previous version of __imUtil.art.injectSources__ written by N. Segev is now kept an a side option ('Method','NS') 
* __imUtil.art.subtractSources__ - calls __imUtil.art.addSources__ with (...,'Subtract',true)
* __imUtil.art.addBackground__ - add single-valued or per pixel background to an image or subtract it
* __imUtil.art.addNoise__ - apply normal or poisson noise to an image of source counts (not count rates!) 
* __imUtil.art.unitTest__ - test some of the __imUtil.art__ functions 

# May 2024

## Eran Ofek (2024 May 31)

* __MatchedSources/plotLC__ - Plot LC of individual source in MatchedSources object.
* __MatchedSources/corrFields__ - Calculate the correlation between two Data fields of each source.
* __MatchedSources/setBadPhotToNan__ - set to NaN photometry with bad flags.
* __MatchedSources/runMeanFilter__ - Apply a running mean top-hat filter to data and normalize results by std.

## Eran Ofek (2024 May 15)

* __timeSeries.filter.runMeanFilter__ - Apply a running mean top-hat filter to data and normalize results by std.
* __pipeline.last.coaddVisits__ - Coadd multiple LAST visits of a single field.
* __imProc.stack.coaddHeader__ - A utility function for preparing a header of a coadd image from an AstroImage array.
* __imProc.stack.coaddW__ - Weighted Stack/Coadd images in AstroImage object, based on measured Back, Var, and ZP.
* celestial.coo.sphere_dist_fast - The code now uses the haverside formula - faster and more stable.
* __sphere_dist_fast_threshDist__ - Fast spherical angular distance calculation with distance threshold (no calculation above threshold).

# Apr 2024

## Eran Ofek (2024 Apr 27)

* __tools.math.stat.distCorr__ - Calculate the distance correlation and covariance (independent test).
* __tools.math.stat.stdBias_c4__ - Return the c4 bias in std due to finite sample size.

## Sasha Krassilchtchikov (2024 Apr 21)

* __imUtil.art.injectStamps__ - a new function to make an artificial sky image from input source stamps, fluxes, and (optional) background 
* __tools.code.updateParFromConfig__ - update function arguments from a given configuration file (read as singleton)  

## Ruslan Konno (2024 Apr 14)

* __imUtil.kernel2.gabor2d__ Moved from __imUtil.filter.gabor2d__

## Ruslan Konno (2024 Apr 10)

* __imUtil.filter.gabor2d__ Gets a Gabor filter with different wavelengths in x- and y-directions.
* __imUtil.filter.gaborFromPSF__ Derives a Gabor filter banks based local frequency minima in a PSF.
* __AstroDiff/matchfilterGabor__ - Derives a S/N matched filter image for Gabor filter(s). Useful in identifying sinusoidal patterns in difference image, i.e., ringing artifacts.

## Eran Ofek (2024 Apr 02)

* __io.files.save__ - save function to avoid Transparency violation error. Use in parfor.

# Mar 2024

## Eran Ofek (2024 Mar 28)

* __SearchMatchedSources__ - A class for searching and inspecting variable stars in MatchedSources object. Including multiple methods.
* __pipeline.DemonLAST/findAllVisits__ - Going over all processed image dir and returning a catalog of visits.
* __MovingSource/isKnownAstPopulated__ - Return true is KnownAst is populated.
* __MovingSource/findUniqueAsteroidsByNames__ - Return a list of unique asteroid names with their appearance in the MovingSource object.
* __MovingSource/calcPosCommonTime__ - Return a table of MovingSource position projected at a common time.
* __pipeline.DemonLAST/removeUnderlineFromFileName__ - Remove underline from file name and fix header.
* __MovingSource/selectGoodCand__ - Select good asteroid candidates and classify to types.
* __MovingSource/psfFitExtended__ - Fit PSF and extended PSF to all stamps and search for extended sources.
* __MatchedSources/searchOrphans__ - Search orphans in MatchedSources object.
* __pipeline.last.SearchMatchedSources/searchOrphans__ - Search orphans in MatchedSources object.
* __tools.interp.increaseCurveDensityByLocalInterp__ - Increase the sampling density of some 2D curve.
* __celestial.coo.funOnCosDir__ - Given Lon/Lat, apply a function on the cosined and convert back to Lon/Lat.
* __imUtil.asteroids.orphansOnStreak__ - Given a list of orphans, search for events with the same epoch that are on a straight line.

## Sasha Krassilchtchikov (2024 Mar 10)

* __astro.extinction.sky_ebv__ - included an option to apply the Shlafly & Finkbeiner (2011) recalibration to the classical E(B-V) map of Schlegel, Finkbeiner, and Davis (1998) and made it default (otherwise, use 'Recalibrate',false); also included an option to use a new E(B-V) map of Chiang (2023, ApJ, 958, 118).
* __astro.extinction.extinction__ - included an option to use the Fitzpatrick (1999) reddening law instead of that by Cardelli, Clayton, and Mathis (1989); still the CCM law is kept the default (for the new option use 'Model','F99')
* __celestial.grid.get_healpix_numbers__ - a new function to get HEALPIX pixel numbers from sky coordinates and the HEALPIX resolution parameter (npix); the output is a text file with pixel numbers in a row 
* __plot.skyCircles__ - plot sky circles of given radii for a given set of circle centers (on the existing "flat" sky plot)
* __plot.skyEllipses__ - plot sky ellipses of given semi-major axes, angles, and excentricities for a given set of ellipse centers (on the existing "flat" sky plot)

# Feb 2024

## Ruslan Konno (2024 Feb 29)

* __AstroDiff/splitNonTransients__ - New name of __AstroDiff/separateNonTransients__
* __AstroDiff/displayTransients__ - Displays transient candidates from CatData over new, ref, difference and other images using ds9
* __AstroDiff/cutoutTransients__ - New name of __AstroDiff/cutouts__
* __AstroDiff/matchSolarSystemCat__ - removed
* __AstroDiff/matchMergedCat__ - removed
* __AstroDiff/matchGalaxyCat__ - removed
* __AstroDiff/matchStarCat__ - removed
* __AstroDiff/matchTransients2Cats__ - removed
* __imProc.match.match2Galaxies__ Matches AstroCatalog entries to galaxies using PGC and GLADE catalogs
* __imProc.match.match2Stars__ Matches AstroCatalog entries to stars using GAIA catalogs
* __imUtil.properSub.findNearestPeakSig__ - New name of __imUtil.properSub.processStatMap__

## Sasha Krassilchtchikov (2024 Feb 22)

* __ultrasat.scheduleAllSkySurvey__ - given a sky grid, start time, and time constraints, make a survey schedule 
* __ultrasat.LCS_Placement__ - a first approach to ULTRASAT LCS fields placement  
* __AstroHeader.writeCSVforBulkInjection__ - a new function to dump an array of headers to a .csv file so that they match the structure of a particular table in a DB (without a precise match bulk injection from csv often fails)

## Eran Ofek (2024 Feb 21)

* __imProc.cat.insertCol__ - Insert columns to an AstroCatalogs in AstroImage.
* lcUtil.fitPolyHyp moved to __MatchedSources/fitPolyHyp__
* __tools.math.stat.std_outlier1__ - Std with a single outlier removal if found outside the expected range.

## Ruslan Konno (2024 Feb 20)

* __AstroDiff/findTransients__ - searches for transients candidates in AstroDiff after subtraction
* __AstroDiff/matchSolarSystemCat__ - matches found transients candidates to solar system objects
* __AstroDiff/matchMergedCat__ - matches found transients candidates to merged catalog
* __AstroDiff/matchGalaxyCat__ - matches found transients candidates to galaxy catalog
* __AstroDiff/matchStarCat__ - matches found transients candidates to star catalog
* __AstroDiff/matchTransients2Cats__ - matches found transients candidates to catalogs by calling AstroDiff/matchSolarSystemCat, AstroDiff/matchMergedCat, AstroDiff/matchGalaxyCat, and AstroDiff/matchStarCat
* __AstroDiff/measureTransients__ - measures additional properties of transients candidates based on subtraction method
* __AstroDiff/flagNonTransients__ - flags transients candidates that are likely not real transients
* __AstroDiff/findMeasureTransients__ - calls AstroDiff/findTransients, AstroDiff/matchTransients2Cats, AstroDiff/measureTransients, and AstroDiff/flagNonTransients
* __AstroDiff/separateNonTransients__ - returns two catalogs by separiting likely non-real transients from the rest, one catalog has transients and the other has non-transients
* __AstroDiff/removeNonTransients__ - removes transients candidates that are likely not real from the AstroDiff

* __imProc.sub.findTransients__ - searches for transients candidates in AstroDiff after subtraction
* __imProc.sub.measureTransients__ - measures additional properties of transients candidates based on subtraction method
* __imProc.sub.flagNonTransients__ - flags transients candidates that are likely not real transients
* __imUtil.properSub.processStatMap__ - retrieves peak statistics values from a statistics map around given positions

## Sasha Krassilchtchikov (2024 Feb 14)

* __astro.extinction.sky_ebv_new__ - a new Galactic extinction map of Gontcharov et al. (astro-ph:2402.06474) <br>
**NB**: to use it, one'd need to copy the database and its interface function to ~/matlab/data/+cats/+maps/ 

## Eran Ofek (2024 Feb 13)

* __AstroZOGY__ - AstroZOGY was created and separated from AstroDiff.
* __AstroZOGY/subtractionD__ - Calculate ZOGY D images and its PSF Pd.
* __AstroZOGY/subtractionS__ - Given D and Pd, populate S and S_hat.
* __AstroZOGY/subAsFunFn__ - Return statistics of D image as a function of Fr.
* __AstroZOGY/translient__ - Apply translient image subtraction to New and Ref in AstroFiff object.
* __AstroZOGY/knkr__ - Return kn_hat, kr_hat, kn, kr.
* __AstroZOGY/subtractionScorr__ - Calculate the ZOGY Scorr statistics - S corrected for source noise and astrometric noise.
* __io.files.dirDir__ - dir function for directories only without '..' and '.'.
* __pipeline.DemonLAST/moveRaw2New_AndDeleteProc__ - Move raw images back to new/ dir and delete the proc/ dir.
* __imProc.dark.isBiasDark__ - Check and validate that a set of images in an AstroImage object are bias or dark images.
* __pipeline.DemonLAST/checkMasterDark__ - Check if MasterDark image is good.
* __pipeline.DemonLAST/checkMasterFlat__ - Check if MasterFlat image is good.
* __timeSeries.period.period_nufft__ - Normalized classical power spectrum calculated using nufft. Return results are equivalent to period_normnl, but much faster.
* __Component/insertPropVal__ - Insert a value in property for all elements of object.
* __timeSeries.stat.searchFlares__ - Search flares and eclipses in equally spaced time series.
* __MatchedSiurces/searchFlares__ - Search flares using timeSeries.stat.searchFlares.
* __pipeline.DemonLAST/prepListOfProcVisits__ - Prepare a list of all processed visits.
* __pipeline.DemonLAST/searchConsecutiveVisitsOfField__ - Prepare a list of all fields observed consecutively.
* __tools.find.findListsOfConsecutiveTrue__ - Given a vector of logicals, return a cell array of all lists of consecutive true found in the vector.
* __MatchedSources/countNotNanEpochs__ - Count the number of not NaN epochs per source.
* __timeSeries.period.getFreq__ - Given times, get a frequency vector, over which it is recommended to search for periodicity.
* __AstroDiff/cutouts__ - Create cutouts of images around coordinates.
* __MovingSource/summary__ - Get summary for all the moving sources.

# Jan 2024

## Sasha Krassilchtchikov (2024 Jan 28)

* __Installer__ - a database of Chandra ACIS PSFs (pre-generated with the MIT/MARX tool by M. Soumagnac)
* __VO.Chandra.processChandraPSF__ - a technical tool to convert 256 MARX PSF tables into a single .mat object for each ACIS chip
* __VO.Chandra.getACIS_PSF__ - for a given position and roll angle on a given Chandra/ACIS chip, get a Chandra/ACIS PSF (at mono energy or spectrum-weighted)  
* __tools.find.findGroupOfConsecutiveVals__ - in vector A find indices of the Mth group of N consecutive elements = Val 

## Eran Ofek (2024 Jan 26)

* __imProc.mask.maskNaN__ - Mask NaN pixels in the bit mask image.
* __imUtil.image.normalize__ - Additive and multiplicative normalization of an image.
* __FileNames/selectByDate__ - Select entries by JD in some range.
* __pipeline.last.pointingModel_Solve__ - Perform astrometric solution to a list of images and keep the data needed for pointing model.
* __pipeline.last.pointingModel_Write__ - Write the results of pointingModel_Solve into a configuration file.
* __AstroDiff__ class - A class for ZOGY and Translient image subtraction.
* __AstroDiff/AstroDiff__ - Constructor for the AstroDiff class. Including setters/getters.
* __AstroDiff/register__ - Register the New and Ref images in AstroDiff using their WCS.
* __AstroDiff/estimateFnFr__ - Estimate Fn/Fr (flux matching) and return matching factors such that Fn=1.
* __AstroDiff/estimateBackVar__ - Estimate global background and variance of New and Ref images.
* __AstroDiff/replaceNaN__ - Replace NaN pixels in New and Ref with Back value or other value.

## Arie Blumenzweig (2024 Jan 24)

* Added startup for running the LAST pipeline in batch mode (`startup/startBatchLASTPipeline.m`).  Used to initiate the last-pipeline service.

## Sasha Krassilchtchikov (2024 Jan 22)

* __ds9.write_polygon_region__ - write a ds9 region file with multiple polygon lines (ds9.write_region does not produce good enough polygon files)

## Eran Ofek (2024 Jan 18)

* In __ImageComponent__ - added an IsFFT property.
* __AstroDiff__ - class for storing subtraction images (main file only).
* __pipeline.DemonLAST.prep\_zSpecial__ - (static) prep a zSpecialInst.txt file from a list.

## Sasha Krassilchtchikov (2024 Jan 17)

* added several new columns to image tables defined in **db.AstroDb** <br>
**NB:** when a new version of LAST DB is started, we need to first create the tables manually by the relevant db.AstroDB functions (the pipeline daemon does not do it by itself), and only after that start the pipeline.
* changed the time stamps for COADD filenames in **imProc.io.writeProduct** (now they always correspond to the JD of the first image of the relevant visit).

## Eran Ofek (2024 Jan 16)

* __MovingSource.read__ - (Static) Read a MovingSource object from a file.
* __MovingSource.astCrop2MovingSource__ - (Static) Convert old AstCrop structure into a MovingSource object.

## Arie Blumenzweig (2024 Jan 16)

* Added systemd notication via `tools.systemd.mex.notify_ready` and `tools.systemd.mex.notify_watchdog`.  Does nothing if environment variable **`SYSTEMD`** is not set.  The systemd expects the pipeline to use `notify_watchdod` at intervals less than half an hour.

## Sasha Krassilchtchikov (2024 Jan 15)

* time stamp in the MIDJD keyword of COADD images changed from median to weighted mean of the actual PROC images used to build the COADD 
in **imProc.stack.coadd**
* __plot.ungridded_image__ - color plot an image of Z(X,Y) when X and Y do not form a regular grid 
* __ultrasat.ULTRASAT_visibility_maps__ - calculate and plot uninterrupted ULTRASAT visibilities for the whole sky

## Eran Ofek (2024 Jan 14)

* __celestial.coo.invRefraction__ - Refracted altitude (apparent) to geometrical altitude (real).
* __MovingSource__ - MovingSources class can be used to store detection of minor planet (or any moving) objects.
* __MovingSource.readFromAstCrop__ - (Static) Read AstCrop structure (old format) into MovingSource object.
* __MovingSource/nearStatisSrc__ - Check for static sources near the moving source.
* __MovingSource/nearestKnownAst__ - Return the angular distance for the nearest known asteroid.
* __MovingSource/selectByBitMask__ - Select elements of MovingSource object that have specific BitMask.
* __MovingSource/selectMovingFromStamps__ - Create a catalog of the moving source position as a function of time.
* __MovingSource/reportMPC__ - Generate MPC report for MovingSource object.
* __MovingSource/dispInfo__ - Display moving source information on screen.
* __MovingSource/blink1__ - Display stamps along with sources, asteroid, and known minor planets positions and blink the images.
* __MovingSource/blink__ - Interactivly loop over all moving sources with blink1.
* __MovingSource/popKnownAst__ - Populate KnownAst in all elements of MovingSource object.
* __astro.spec.accretionDiskSpec__ - Calculate simplified optically thick accretion disk spectrum. (replacing: accretion_disk).
* __tools.math.stat.std_mad__ - Std using the mean absolute deviation (mad) function.
* __imProc.mask.maskCR__ - Find cosmic rays (CR) flag them in the mask image, and optionally remove from a catalog.
* __imProc.mask.peak_x1_diff__ - Set bit mask and optionally remove from catalog sources with X1 position very different than XPEAK.
* __MovingSource/lightCurveVariability__ - Create simple light curve for moving source.


## Sasha Krassilchtchikov (2024 Jan 04)

* a new function __isemptyProperty__ added to the __Base__ class - check if a given property of a given class matrix is empty (useful for various pipeline checks)

## Eran Ofek (2024 Jan 03)

* __plot.xy2axesPos__ - Given axis handle and X/Y positions, return the position in the axes coordinates.
* __MatchedSources/plotRMSint__ - plot rms vs. magnitude with interactive selection of stars.
* __celestial.convert.precessCoo__ - Precess coordinates.
* __celestial.convert.convert_ha__ - Convert HA/RA to RA/HA.
* __celestial.INPOP.init__ - (static) Create and populate celestial.INPOP object.
* __celestial.convert.j2000_toApparent__ - Calculate the apparent position of stars.
* __celestial.convert.cooResolve__ - Convert units for input coordinates or resolve object name into coordinates.
* __celestial.convert.refractedCoo__ - Apply atmospheric refraction to RA and Dec coordinates.
* __celestial.convert.apparent_toJ2000__ - Apparent coordinates to J2000 coordinates (approximation!).

## Sasha Krassilchtchikov (2024 Jan 01)

* __celestial.search.isPointInsidePolygon__ - A logical function to tell if a point on a sphere falls inside a given spherical polygon. Will work even if the polygon includes one of the poles, but not both poles at a time.
* __Installer__ - added a section for MinorPlanetsCT data (merged common epoch orbital elements)

# Dec 2023

## Eran Ofek (2023 Dec 14)

* Add property __Table__ to AstroTable - convert the catalog to table format.
* __imUtil.spec.trace.linearizeTrace__ - Given an image containing a curved trace, and the trace function, generate a linearized version of the image.
* __imUtil.spec.extract.backStd__ - Calculate the std of the background in a 2D spectral image.
* __imUtil.spec.extract.measurePSF__ - Measure line-PSF in spectral image.
* __imUtil.spec.extract.fitPSF1d__ - Given a linear spectrum in a 2D image, fit the flux of a line-PSF to each wavelength.
* __imUtil.spec.extract.aperPhot__ - Given a linear spectrum in a 2D image, extract flux in aperture from each wavelength.
* __imUtil.spec.waveCalib.fitWaveCalib__ - Robust polynomial fitting of pixel position and wavelength.
* __io.files.renameFile__ - Rename  file names using regular expression replacement.
* __FITS.fpack__ - Compress FITS files using fpack.
* __FITS.funpack__ - Uncompress FITS files using fpack
* __astro.binary.predictTransit__ - Given binary ephemeris, predict the time of transits.

## Sasha Krassilchtchikov (2023 Dec 14)

* a new sub-package **astro.extinction** created: <br>
**astro.spec.extinction** moved to **astro.extinction.extinction** <br>
**astro.spec.sky_ebv** moved to **astro.extinction.sky_ebv** <br>
* a new sub-package **celestial.grid** created for sky tessellation functions: <br>
**celestial.coo.tile_the_sky** moved to **celestial.grid.tile_the_sky** <br>
**celestial.grid.make_healpix_grid** - construct a grid of HEALPix (text file output)
* appropriate syntax changes due to functions renaming implemented throughout the AstroPack



## Sasha Krassilchtchikov (2023 Dec 13)

* **astro.extinction.extinctionGrid** - make a .mat object containing extinction (A_lam) for a given sky grid and filter (or frequency) 
* **celestial.grid.statSkyGrid** - calculate statistics of a gridded value for a given sky position and radius (employs equiareal grids of HEALPix) 
* ~matlab/AstroPack/matlab/astro/+celestial/+grid/**make_healpix_grid.py** - make a sky grid of equiareal HEALPix positions 
* **celestial.grid.make_healpix_grid** - matlab wrapper for **make_healpix_grid.py** 

## Eran Ofek (2023 Dec 11)

* __imUtil.spec.lines.xcorrLineWidth__ - Correlation coef. between data and template when the template is convolved with a filter.
* In: celestial.OrbitalEl.loadSolarSystem - added a 'merge' option - upload a merged OrbitalEl object with numbered, unnumbered, and comets with common epoch.
* __DS9analysis/plotKnownAst__ - Search for known minor bodies in image coordinates and plot their positions.
* __celestial.OrbitalEl/desig2number__ - Convert asteroid designation to number.
* __AstroSpec/getSkyArcsSpecLines__ - Get sky/arcs spectra and lines list DB.
* __AstroSpec/getSpecPhotStandard__ - Get spectrum of standard star.
* __AstroSpec/scaleWave__ - Scale wavelength axis (multiply by scale).
* __AstroSpec/shiftWave__ - Shift wavelength axis (add a shift).
* __timeSeries.peaks.localMax__ - Find local maxima in 1D time series, including pre-filtering and thresholding.
* __timeSeries.filter.filterStd__ - Calculate the 1-D std filter on equally spaced time series.
* __imUtil.filter.xcorr1_scale_shift__ - Find the best shift and scale between two time series using cross-correlation.
* __imUtil.spec.trace.fitTrace__ - Fit a trace position as a function of wavelength position.
* __pipeline.DemonLAST/specialInstruction__ - Check for pipeline special instructions and modify arguments using new instructions.

## Eran Ofek (2023 Dec 4)

* __imProc.cat.getCat__ - Get only the AstroCatalog from AstroImage or AstroCatalog and populate JD.
* __imProc.astrometry.getCooCenter__ - Get image/catalog center coordinates and radius.
* __imProc.match.match2solarSystem__ - (rewritten) Match sources in AstroCatalog object to Solar System objects.
* __ds9.isXPAexist__ - check if xpa is installed.
* __imUtil.spec.extract.fitBackground__ - Fit background to a 2D spectral image.
* __timeSeries.interp.uniformResample__ - Uniform resampling of a non-evenly spaced time series (replacing: resample_uniform)
* __tools.os.df__ - Get disk storage status (for UNIX-like systems).
* __imUtil.background.modeVar_LogHist__ - Estimate the mode and variance of an array (over all dims).


## Sasha Krassilchtchikov (2023 Dec 03)

* **imProc.psf.constructPSF** is obsoleted by **imProc.psf.populatePSF** (still can be used as a non-default option of the latter).
Appropriate call changes implemented and tested throughout the AstroPack. 

# Nov 2023

## Eran Ofek (2023 Nov 30)

* __celestial.OrbitalEl/insertElements__ - Insert orbital elements from one object into a second object.
* __celestial.OrbitalEl/propagate2commonEpoch__ - Propagate all orbital elements to a common epoch.
* __celestial.OrbitaEl/searchMinorPlanetsNearPosition__ - (fixing bugs and rewrite) Search all minor planets/comets near position on a specific date.
* __celestial.ephem.ephemKepler__ - Calculate ephemerides for OrbitalEl object.
* __celestial.ephem.ephemMultiObj__ - Generate multiple targets ephemeris for a single epoch by orbital integration.
* __celestial.ephem.ephemKeplerMultiTime__ - Calculate ephemerides for OrbitalEl object by solving the Kepler equation.
* __celestial.ephem.ephemKeplerMultiObj__ - Calculate ephemerides for OrbitalEl object by solving the Kepler equation.
* moved astro.mag.meanPhotonWeightedFlux, astro.mag.transmissionMeanWave, astro.mag.transmissionPivotWave, astro.mag.transmissionEffWave from +spec to +mag
* __astro.mag.spec2ABmag__ - Convert spectrum + transmission to AB magnitude.


## Eran Ofek (2023 Nov 24)

* __BitDictionary/showDictionaries__ - Show all avialable BitMask-related configuration files.
* __celestial.OrbitalEl.targetBaryPos__ - Target barycentric position. Calculate the target barycentric position in a rectangular J2000.0 equatorial system. The calculation can be done by solving the Kepler equation, or by direct integration of the equation of motion, under perturbations from all the planets.
* __celestial.OrbitalEl.integrateElements__ - Convert OrbitalEl object from one epoch to another via direct integration of the target given perturbations from all major planets. This can be used to convert multiple target elements that have a common epoch into a new (scalar) epoch.


## Eran Ofek (2023 Nov 21)

* __MatchedSources.rdirMatchedSourcesSearch__ - (static) Recursive search for MergedMat files and return file names. The output is a structure array in which each element contains the file name per CropID.
* __MatchedSources.readList__ - (static) Read a list of MatchedSources hdf5 files into a MatchedSources object.
* __celestial.OrbitalEl.elements2pos__ - Get rectangular coordinates and velocity from orbital elements at some epoch.
* __MatchedSources/selectGoodPhotCalibStars__ - Selects stars which are good for photometric calibration. Given a single element MatchedSources object select stars which have good FLGAS, good S/N, errors and chi^2.
* __celestial.INPOP/populateAll__ - Populate all INPOP tables.
* __tools.code.newFun__ - Create a new function in existing package.
* __celestial.SolarSys.getJPL_allOrbitalElements__ - Retrieve orbital elements as a function of time for all minor planets.
* __tools.unitTester.testAll__ - Search and execute all the unitTest functions in AstroPack.
* __celestial.Kepler.xyz2elements__ - Convert rectangular heliocentric coo. and vel. to orbital elements.


## Sasha Krassilchtchikov (2023 Nov 12)

* __AstroPSF__ - according to a request of Yossi, added an option to fill the PSF 
with a synthetic kernel immediately at the object's creation:<br>
`AP = AstroPSF('Synthetic','gauss','GaussSigma',[3 4 0],'StampSize',[15 19]);` <br>
`AP = AstroPSF('Synthetic','lorentzian','LorentzianGamma',2);` <br>
`AP = AstroPSF('Synthetic','cosbell','CosbellRadii',[6 10],'StampSize',21);` <br>
`AP = AstroPSF('Synthetic','moffat','MoffatAlphaBeta',[0.7 3]);` <br>

## Eran Ofek (2023 Nov 11)

* __timeSeries.period.periodFoldedEventsBeaming__ - Search for beaming periodicity in time tagged and energy tagged photon list.
* __celestial.SolarSys.getJPL_ephem__ - A general purpose access to JPL horizons ephemeris.
* __celestial.INPOP/compare2JPL__ - Compare INPOP to JPL horizons ephemeris.
* __celestial.OrbitalEl/ephemKeplerMultiObj__ - Calculate ephemerides for OrbitalEl object by solving the Kepler equation. This function is optimized for multi objects.
* __celestial.OrbitalEl/ephemKeplerMultiTime__ - Calculate ephemerides for OrbitalEl object by solving the Kepler equation. This function is optimized for multi times.
* __celestial.OrbitalEl/ephem__ - [New version] Calculate ephemerides for OrbitalEl object. This function calls ephemKeplerMultiObj or ephemKeplerMultiTime, or ephemIntegrate.

## Eran Ofek (2023 Nov 08)

* __tools.math.stat.medianSparse__ - Calculate the median of an array using only a sub-sample of the points.
* __imProc.stat.medianSparse__ - Return the median of AstroImage object images, using the tools.math.stat.medianSparse function.

## Sasha Krassilchtchikov (2023 Nov 07)

* __db.AstroDb.insert__ - added options for bulk injection of catalog and header data
* __pipeline.DemonLAST__ - a) added some [INF] log messages to better monitor the performance and speed; 
b) clarified and compactified the DB part 

## Eran Ofek (2023 Nov 06)

* __celestial.INPOP.forceAll__ - Calculate the Sun+Planets+Moon force on a Solar System object.
* __celestial.SolarSys.earthObserverPos__ - Earth/topocentric ecliptic position relative to the Solar System barycenter.
* __celestial.OrbitalEl.ephemKepler__ - Calculate ephemerides for OrbitalEl object by solving the Kepler equation (like ephem, but without the integration option).
* __tools.array.init__ - Initialize an array with a given value (Mex version available to potentially speed up the process).
* __plot.getInteractive__ - Get clicked positions (mouse, key, rect) interactively.
* __celestial.SolarSys.anglesFromDistances__ - Given Distances between 3 bodies, return the angles.
* __celestial.SolarSys.cart2eqAng__ - Topocentric cartesian ecliptic (or eq.) to equatorial J2000 RA, Dec.
* __imProc.instCharc.fwhmPosition__ - Measure the FWHM as a function of position in AstroImage object.

## Chen Tishler (2023 Nov 02)

* Added new functions in __tools.os__: getCmdLine(), getPid(), getProcessList(), getProcessName(), updateWatchdogFile()
* Fixes in __SnrApp__: Terminated after 8 hours, the batch file loads __python monitor__ before running the matlab process in loop

# Oct 2023

## Eran Ofek (2023 Oct 29)

* __tools.code.countLinesCode__ - Count lines of .m files code under some directory.
* __celestial.INPOP.getAll__ - Get the position and velocity for all INPOP objects.
* __celestial.SolarSys.getJPL_CloseApproachNEO__ - Get list of NEO close approaches to Earth along with their JPL ephemeris.

## Sasha Krassilchtchikov (2023 Oct 29)

* __AstroPSF__ - a new version of the class file supporting multi-D PSF stamps 
and with a number of additional properties and functions replaced the current one 
(a detailed description will be given in the git Wiki at https://github.com/EranOfek/AstroPack/wiki/AstroPSF)

## Eran Ofek (2023 Oct 28)

* __tools.rand.randInCirc__ - Generate random numbers uniformly within a circle.
* __astro.stars.limbDarkening__ - Return the limb darkening value as a function of mu and coef.
* __astro.stars.getClaret2020_LimbDarkeningWD__ - Get the Claret (2020) WD limb darkening coef.
* __cats.stars.limbDarkening.LimbDarkeningWD_4par__ - Table of 4par limb darkening for WDs from Claret (2020)

## Nora Strotjohann (2023 Oct 27)

* __pipeline.DemonLAST.getRefImage__ - implemented function. Still missing: what to do when more than one reference image available, deal with missing CropID, FieldID or coordinate string not in file name
*  __pipeline.DemonLAST.populateRefPath__ - repaired function

## Sasha Krassilchtchikov (2023 Oct 26)

* __tools.math.filter.smooth_downsample__ - smooth a 1D function with a Gaussian kernel and then downsample it by a whole factor
(this can be used, e.g., to digest collections of high-resolution spectra and produce more compact archives at lower resolution without loosing the main features and with keeping the total energy and the spectral energy balance between different bands)
* __imUtil.psf.containment__ renamed to __imUtil.psf.quantileRadius__ (with appropriate call name changes throughout the AstroPack)
* __tools.os.relPath2absPath__ - make the path of a file or of a directory absolute if it is relative 
* __imUtil.psf.oversampling__ - resample a PSF stamp to a different pixel scale 

## Sasha Krassilchtchikov (2023 Oct 25)

* __pipeline.DemonLAST.unitTest__ - a unit test for the DemonLAST pipeline: a minimal example (MWP) containing 1 x 20 standard exposures taken by LAST.01.08.03 at 2023/06/16. The test performs a single run of the pipeline up to COADD, writes the products to the disk, but does not invoke any DB manipulation (in order to be possible to run it in a wider range of environments and machines). 
An important note: before running the test, a user needs to install the dataset with the Installer class: 
`I = Installer; I.installSingle('LASTpipelineUnitTest');`
* __imUtil.psf.normPSF__ - normalize a PSF stamp or to 1 or to the rms value

## Eran Ofek (2023 Oct 24)

* __timeSeries.filter.fitFilter1D__ - Matched filter fitting of a 1-D time series with a template bank.
* __timeSeries.period.periodFoldedMatchedFilter__ - Matched filter periodicity search for unevenly spaced light curves.
* __celestial.OrbitalEl.compareEphem2JPL__ - (Static) Compare ephemeris with JPL ephemeris [see <a href="https://github.com/EranOfek/AstroPack/issues/263">issue 263</a>]
* __astro.spec.meanPhotonWeightedFlux__ - Calculate the mean flux (photon-weighted) multiplied by the response.
* __astro.spec.fLambda2fNu__ - Convert specific flux in f_lambda to f_nu units.
* __astro.spec.fNu2fLambda__ - Convert specific flux in f_nu to f_lambda units.
* __astro.spec.sourceInstSensetivity__ - Calculate the Source independent instrumental sensitivities.
* __astro.spec.transmissionPivotWave__ - Calculate the Pivot wavelength of a transmission function.
* __transmissionEffWave__ - Calculate the effective wavelength of a transmission function.
* __transmissionMeanWave__ - Calculate the mean wavelength of a transmission function.
* __pipeline.DemonLAST/populateRefPath__ - Get path for reference images location on the LAST computers.
* __pipeline.DemonLAST.getCamNumFromProjName__ - (Static) get camera number from project name.
* __timeSeries.detrend.regress__ - Detrend a time series by regression against external parameters.
* __timeSeries.detrend.cleanByExternalSigmaClip__ - Clean dataset in a matrix by selecting entries that are with N*sigma from the mean of each column.


## Sasha Krassilchtchikov (2023 Oct 19)

* __ultrasat.weightedPSFindex__ - build an array of spectra for ULTRASAT PSF weighting or find the index of a particular spectrum in this array, which is able to include any types of spectra (currently populated with the whole set of Pickles' spectra for normal metallicity and with blackbodies)
* __ultrasat.weightedPSF__ - added a section which can be used to build a "universal" weighted PSF library including all types of spectra
* __ultrasat.getULTRASAT_PSF__ - added a section to deal with a "universal" weighted PSF library 

## Eran Ofek (2023 Oct 18)

* __plot.cornerPlot4cube__ - Cut a cube to all possible 2D cuts, and plot.
* __tools.array.arrayAllCuts__ - Cut a cube to all possible 2D cuts (1 by 2, 1 by 3, ..., 2 by 3, etc.
* __tools.array.arrayMarginalization__ - For each dimension in an array, marginalize over all other dimensions. Also apply function prior and following the marginalization.
* __imProc.sources.getSrcStamps__ - Given an AstroImage, get a cube of stamps around sources.
* __AstroCube__ - A container class for Cubes of images and stamps

## Sasha Krassilchtchikov (2023 Oct 15)

* __Installer__ - added a section for the HST Low Resolution Stellar Library (http://astro.wsu.edu/hststarlib/), added support for data archives in ZIP format
* __AstroSpec.specHSTStarlib23__ - access to the spectra of the HST Low Resolution Stellar Library

## Eran Ofek (2023 Oct 15)

* __timeSeries.period.periodPoisson__ - Power spectrum (periodogram) for time-tagged events with Poisson statistics. Function created (partial testing done).
* __timeSeries.period.periodFoldedEvents__ - Search periodicity in time-tagged events by folding and sin fitting.
* __VO.Chandra.getSrcPhotons__ - Get Chandra photons of a single source over all ObsIDs.


## Sasha Krassilchtchikov (2023 Oct 13)

* __ultrasat.weightedPSF__ - construct a library of spectrum-weighted ULTRASAT PSFs based on Pickles' stellar spectra or black body spectra
* __ultrasat.getULTRASAT_PSF__ - get a weighted PSF stamp either from a prepared library of Pickles' or black body spectra or to directly produce a weighted PSF stamp for a given stellar class and angular distance of the source

## Sasha Krassilchtchikov (2023 Oct 8)

* __astro.stars.tlogg2picklesClass__ - Get a star's spectral class and luminosity class from its Teff and log(g)
* __AstroPSF1__ - a development version of AstroPSF capable of dealing with multi-D PSF stamps 

## Eran Ofek (2023 Oct 7)

* __imProc.psf.populatePSF__ - Populate PSF in an AstroImage (to replace constructPSF).
* __astro.stars.mass_radius_lum__ - Return the mass-radius-effective T, logg, Lum, for the main sequence.
* __astro.binary.self_microlensing__ - Calculate the self microlensing for binary stars.
* __MatchedSources/searchFlags__ - Identify specific flags in MatchedSources matrix.
* __MatchedSources/countFlags__ - Count specific flags per source or per epoch.
* __MatchedSources/lsqRelPhot__ - Perform relative photometry calibration using the linear least square method.






