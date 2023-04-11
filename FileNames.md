# Description

FileNames is a container class for image and astronomical data products file names.
This class supports the LAST/ULTRASAT file name convention described in <a href="">Ofek et al. (2023)</a>.
The idea is to use the same file name convention for all file types.

## File names

The file names are unique and they are concatenated from several strings separated by underline "_".
The rationale for this convention is that all file names have the same structure and could be analyzed 
using a single routine that uses simple regular expression commands.
If some sub-string is not relevant to the file, then it appears as an empty string.
In this case, two (or more) successive underlines (e.g., "__") will appear in the file name.
The strings, by their order of appearance in the file names, are:

* Project Name -  Project/telescope name. For LAST we use _LAST_.\<_Node_\>.\<_Mount_\>.\<_Camera_\>, where _Node_ is the node index (1 for the first node in Neot-Smadar, Israel). _Mount_ for the telescope-mount index (e.g., 1 to 12). _Camera_, for the camera on mount index (e.g., 1 to 4).
* Time -  UTC date and time in format _YYYYMMDD.HHMMSS.FFF_.
* Filter - Filter name (e.g., `clear').
* Field - The field ID. For LAST the field ID is a string of the format ddd+dd, indicating the RA and Dec in decimal degrees.
* Counter - Image counter. For LAST the image counter is usually 1 to 20, indicating the index of the image in the sequence of 20 exposures in a visit.
* CCDID - Detector ID. For LAST this is always 1.
* CropID - Index of the sub-image (1 to 24). 0 or an empty string is reserved for the full image.
* Type -- One of the following (self-explanatory) image types: _bias_, _dark_, _flat_, _domeflat_, _twflat_, _skyflat_, _fringe_, _focus_, _sci_, _wave_, _test_.
* Level -- One of the following strings describing the level of processing: 
   * _raw_ - A raw image.
   * _proc_ - A single processed image.
   * _caodd_ - The coadd image of the visit or any other sequence of images.
   * _ref_ - A reference image.
   * _calib_ - A calibration image.
* Product -- One of the following keywords describing the file content:
   * _Image_ - Image data.
   * _Back_ - Background image.
   * _Var_ - Variance image (typically background variance only).
   * _Mask_ - A bit mask image.
   * _PSF_ - A PSF image, or cube.
   * _Cat_ - A Catalog of sources detected in the image.
   * _MergedMat_ - A merged matrices of sources detected in multiple epochs of the same field.
   * _Asteroid_ - A file containing information on asteroids detected in the image.
   * _Evt_ - A photon event file.
   * _Spec_ - A spectrum.
* Version - Processing version.

File type extensions are typicaly, `fits', `hdf5', or `mat'.

## Path names

The FileNames class is also responsible for generating the directory names in which the files are stored.
The file path is constructed from the following sub directories, described in the following options:

\<BasePath\>/new

\<BasePath\>/calib

\<BasePath\>/failed

\<BasePath\>/\<YYYY\>/\<MM\>/\<DD\>/raw

\<BasePath\>/\<YYYY\>/\<MM\>/\<DD\>/proc/

\<BasePath\>/\<YYYY\>/\<MM\>/\<DD\>/proc/\<SubDir\>

Here <SubDir> is typically a numerical index. It is used in LAST because the number of processed files from a single visit can be larger than 1500. To reduce the number of files in a directory we store each visit data in a separate <SubDir> directory.

# Properties

# Methods
 