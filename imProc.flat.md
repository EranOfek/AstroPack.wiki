# Description

The imProc.flat package contains basic functions to identify flat images, generate master flat images, and divide science images by the master flat. All operations including the generation and propagation of <a href="https://github.com/EranOfek/AstroPack/wiki/MaskImage">bit mask images</a> associated with the flat images.

An introduction to bias and flat calibration is available <a href="https://github.com/EranOfek/AstroPack/wiki/Dark-and-Flat-calibration">here</a>.
Additional related packages and classes are: <a href="https://github.com/EranOfek/AstroPack/wiki/imProc.dark">imProc.dark</a>, <a href="https://github.com/EranOfek/AstroPack/wiki/CalibImages">CalibImages</a>, and tools in the pipeline package.

# Functions
* isFlat - Function for identifying flat images based on the header information, and similarity to some flat template image.
* flat - Create a master flat image. If necessary this function will identify the flat images.
* deflat - Divide science images by the master flat image. If neccesery this function will create the master flat image.

# Examples:
