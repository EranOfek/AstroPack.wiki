# Merged Catalog bit mask

Sources are matched against a list of external catalogs. The `MergedCatMask` column in the [source catalogs](https://github.com/EranOfek/AstroPack/wiki/LAST_DP_PipeI_Catalogs) contains information on such matches. This is a 32-bit flag, in which each bit corresponds to a different catalog, and this bit is open if the source has a counterpart in this external catalog.

## The bit mask catalog description

| Catalog name | Bit index | Description |
|---|---:|---|
| GAIADR3 | 0 | GAIA-DR3 |
| unWISE | 1 | unWISE (Schlafly et al. 2019) |
| TMASS | 2 | 2MASS (Skrutskie et al. 2006) |
| GLADEp | 3 | GLADE |
| PGC | 4 | PGC galaxy catalog (Paturel et al. 1989) |
| SDSSDR10 | 5 | SDSS-DR10 sources |
| PS1 | 6 | PS1-DR1 |
| DECaLS | 7 | DECaLS-DR4 |
| GALEX | 8 | GALEX |
| FIRST | 9 | FIRST |
| NVSS | 10 | NVSS |
| VLASSep1 | 11 | VLASS epoch 1 (Lacy et al. 2020) |
| LAMOST_DR4 | 12 | LAMOST-DR4 |
| NEDz | 13 | NED |
| SpecSDSSDR17 | 14 | SDSS spectroscopy DR14 |
| ROSATfsc | 15 | ROSAT faint source catalog |
| XMM | 16 | XMM |
| ztfDR1var | 17 | Variable sources ZTF-DR1 |
| WDEDR3 | 18 | WD |
| QSO1M | 19 | QSO |
| GAIADR3extraGal | 20 | GAIA-DR3 extragalactic (GAIA collaboration et al. 2022) |