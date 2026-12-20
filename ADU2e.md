# Description

The function **ultrasat.ADU2e** converts an ULTRASAT ADU image into an image in counts (electrons).
The outputs are the ADU values (the bias not subtracted) and the counts, (ADU - bias) / gain.

The format of the ADU image must be given, since it cannot be recognized from the numbers:

* `'camera'` - the images made by [ultrasat.usim](https://github.com/EranOfek/AstroPack/wiki/usim) since 20 Dec 2026 
  (header keyword `ADUFMT`) and the files of the real camera: values in steps of 2 ADU; the gain of each pixel 
  is in the lowest bit or in a separate gain map
* `'decimal'` - the older simulated images, without the keyword `ADUFMT`, and the default output of **ultrasat.ELOPsim**

## Example

```matlab
% An image with a separate gain map (the default output of usim):
ADU     = FITS.read1('SimImage_tileB_ADU.fits');
GainMap = FITS.read1('SimImage_tileB_ADU.fits', 2);
[Value, Counts] = ultrasat.ADU2e(ADU, 'Format', 'camera', 'GainMask', GainMap, 'Bias', [398.75 412.80]);
% An image of 14-bit words with the gain bit (the output of usim with 'ADUOutput', 'threshold'):
[Value, Counts] = ultrasat.ADU2e(ADU, 'Format', 'camera', 'Bias', [398.75 412.80]);
```

The bias levels, [high low] in ADU, are the defaults of the simulator; the default of **ultrasat.ADU2e** is no bias, [0 0].
