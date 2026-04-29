# LAST Data Products/pipeline I / Catalogs

The image catalog content and column descriptions.

## Catalogs
Each LAST image is associated with a source catalog. There are several types of image catalogs:
1. Individual / Epoch image catalogs
2. Visit image catalogs
3. Reference image catalogs
4. Subtraction image catalog

This page is relevant to (1), (2), and (3). For the subtraction image catalog see: 

## File names

This content is available either as a FITS tables asscociated with the image (including headers: see ),
or in the LAST products database.

## Column names:

In each catalog the following column names are available.

| Parameter | Type | Default | Description |
|:----------|:----:|--------:|-------------|
| `ExpTime` | double | 30 | Exposure time in seconds |
| `Filter`  | string | `"r"` | Observing filter |
| `Verbose` | logical | false | Print progress messages |

SN_1 - is the S/N for a delta function
SN_2 - is the S/N using the image PSF.
SN_3 - is the S/N using the image PSF convolved with the extended function.
SN - is the S/N of the PSF fitting.