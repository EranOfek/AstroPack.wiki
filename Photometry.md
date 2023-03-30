# Background

Photometry deals with measuring the flux of sources (objects) in astronomical images. The measurement is done usually by subtracting the background and summing all the pixels that belong to the source. The output typically has units of counts or electrons, and this can be converted to some magnitude using a zero point - e.g.,

$Mag = ZP - 2.5 \log_{10}(Counts)$

The zero point can be arbitrary, in this case, we usually refers to the magnitude as instrumental magnitude, or it can be related to some magnitude system (e.g., Vega, AB), which is called calibrated magnitudes. Magnitude calibration is discussed in a different document.
In this document, we discuss how to measure flux in 2D astronomical images, and we provide some examples in MATLAB.