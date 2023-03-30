# Background

Photometry deals with measuring the flux of sources (objects) in astronomical images. The measurments is done usually by subtracting the background and summing all the pixels that belongs to the source. The output typically has units of counts or electrons, and this can be converted to some magnitude using a zero point - e.g.,

<math>Mag = ZP - 2.5 \log_{10}(Counts)</math>

The zero point can be arbitrary, in this case we usually referes to the magnitide as instrumental magnitude, or it can be related to some magnitiude system (e.g., Vega, AB), which is called calibrated magnitudes. Magnitude calibration is discussed in a different document.
In this ducument we discuss how to measure a flux in a 2D astronomical images, and we provide some examples in MATLAB.