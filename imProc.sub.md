# imProc.sub - Image subtraction tools

Typically transient detection is done using image subtraction (or image differencing).
Since typical astronomical images does not have the same PSF, direct subtraction is not effective.

imProc.sub contains high-level functions (that works on <a href="https://github.com/EranOfek/AstroPack/wiki/MaskImage">AstroImage</a> objects) related to image subtraction and transient detection. The core functionality that is being used by this package is implemented in the <a href="https://github.com/EranOfek/AstroPack/wiki/imUtil.properSub">imUtil.properSub</a> package.
