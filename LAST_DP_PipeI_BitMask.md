# LAST bit mask description

The images are accompanied by 32-bit mask images. Each pixel contains information about possible problems.
In addition, the bitmask are propagated to the source catalogs and stored in the `FLAGS` column.
For each source, the propagation is done using the OR operator for all the pixels found within a 3 pixel radius from the source position.

## Bit mask description

| Bit name            | Bit index | Description                                                                  |
| :------------------ | :-------- | :--------------------------------------------------------------------------- |
| `Saturated`         | 0         | Pixel is saturated.                                                          |
| `LowRN`             | 1         | Pixel noise is low, `Var < median(Var) * 0.03`; probably a dead pixel.       |
| `HighRN`            | 2         | Pixel noise is high, `Var > 20 * median(Var)`; noisy pixel.                  |
| `DarkHighVal`       | 3         | Pixel bias/dark value is high, `> 2 * Mean`.                                 |
| `DarkLowVal`        | 4         | Pixel bias/dark value is low, `< 0.3 * Mean`.                                |
| `BiasFlaring`       | 5         | Pixel is possibly flaring, `> 20 sigma`.                                     |
| `NaN`               | 6         | Pixel is NaN due to illegal arithmetic operations.                           |
| `FlatHighStd`       | 7         | Flat standard error is high, `Std / sqrt(N) > 0.01`.                         |
| `FlatLowVal`        | 8         | Flat normalized value is low, `< 0.3`.                                       |
| `LowQE`             | 9         | Pixel has low quantum efficiency, `< 0.5` of the nominal value.              |
| `Negative`          | 10        | Negative pixel after processing.                                             |
| `Interpolated`      | 11        | Pixel value was interpolated.                                                |
| `Hole`              | 12        | Hole, or anti-star.                                                          |
| `Spike`             | 13        | Diffraction spike.                                                           |
| `CR_DeltaHT`        | 14        | Cosmic ray identified using the Hough transform to a delta function.         |
| `CR_Laplacian`      | 15        | Cosmic ray identified using a Laplacian filter.                              |
| `CR_Streak`         | 16        | Cosmic-ray streak.                                                           |
| `Ghost`             | 17        | Ghost.                                                                       |
| `Persistent`        | 18        | Persistent charge.                                                           |
| `Xtalk`             | 19        | Cross talk.                                                                  |
| `Streak`            | 20        | Streak.                                                                      |
| `ColumnLow`         | 21        | Bad column with low values.                                                  |
| `ColumnHigh`        | 22        | Bad column with high values.                                                 |
| `NearEdge`          | 23        | Pixel is near the image edge.                                                |
| `NonLinear`         | 24        | Non-linear pixel response.                                                   |
| `Bleeding`          | 25        | Possible bleeding/blooming.                                                  |
| `Overlap`           | 26        | Pixel is in an overlap region.                                               |
| `SrcNoiseDominated` | 27        | Source-noise-dominated pixel, `(Val - Back) > Back`.                         |
| `GainHigh`          | 28        | In dual-gain detectors: high-gain state.                                     |
| `CoaddLessImages`   | 29        | Number of images contributing to the coadd is less than X percent.           |
| `SrcDetected`       | 30        | Source detected; all pixels within a 1-FWHM radius from the detected source. |

