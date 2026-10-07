### The colour–spectral slope relation  α(BP−RP)

The absolute calibration converts flux to magnitude through a single reference
spectrum, a power law in frequency flux density

    F_ν(λ) = F_ν,AB · (λ / λ_p)^α ,   λ_p = 5500 Å

whose slope α is the header keyword `PT_REFSL`. A real star is not a power law, so
the conversion is exact only for stars whose spectral slope happens to equal
`PT_REFSL`; away from that colour the flux→magnitude conversion carries an error,
and because atmospheric extinction enters as T(λ)^X, that error grows with airmass.

The colour term removes this by giving each star its own reference slope, taken
from a fixed global relation between α and Gaia BP−RP.

### The relation

Measured once, globally, from **57 971 Gaia DR3 XP spectra** (`GAIADR3spec`,
all-sky, G in [6, 17], BP−RP excess factor < 2). For each spectrum, F_ν is formed
from the tabulated F_λ, and α is the **throughput-weighted least-squares slope of
ln F_ν against ln λ over the LAST bandpass** — throughput-weighted because the zero
point responds to the band integral ∫ T(λ) F_ν(λ) dλ/λ, not to the slope at any one
wavelength. The per-colour medians are then fitted with a quadratic over
BP−RP ∈ [0.3, 3.5]:

    α(BP−RP) = c₂·(BP−RP)² + c₁·(BP−RP) + c₀

| coefficient | value |
|---|---|
| c₂ | −0.0410 |
| c₁ |  2.4150 |
| c₀ | −0.7320 |

Maximum deviation of the fit from the binned medians over [0.3, 3.5] is 0.020 in α.
The intrinsic scatter of α at fixed colour is **0.087** (the `SigmaAlpha` argument,
used to propagate a correction error). The relation is close to linear, slope
≈ +2.4 per magnitude of BP−RP.

Reddening is sub-dominant: |b| ≥ 25° and |b| < 10° subsamples agree to 0.01–0.05 in
α up to BP−RP ≈ 2.

These coefficients are **the same for every image**, which is why they are not
written to the FITS header. They live as the `AlphaPoly` default in
`imProc.calib.applyColorTerm` and `PhotCalibTrans.evaluateColorTerm`.

### Representative values

| BP−RP | α | roughly |
|---|---|---|
| 0.4 | 0.227 | F2 |
| 0.8 | 1.176 | G2 (solar) |
| **1.0** | **1.642** | **K1 — the anchor** |
| 1.5 | 2.813 | K5 |
| 2.0 | 3.934 | M0 |
| 3.0 | 6.144 | M4 |

α is large for ordinary stars because of the F_ν convention: flat F_ν (α = 0) is an
A0 star, and at 5500 Å every cooler star is still on the blue side of its F_ν peak,
where F_ν climbs steeply toward the red. For a blackbody,
α = −3 + x/(1 − e^−x) with x = hc/(λ k T) = 26160 K / T at 5500 Å, which gives
α = 1.50 at 5880 K and α = 1.93 at 5350 K.

### The anchor, and why it is consistent

The correction applied to a star is a *difference*,

    ΔMag = PT_CTA·(α − α₀) + PT_CTA2·(α − α₀)² + …   evaluated at α(BP−RP)
           minus the same expression at α(C₀)

so it vanishes at the anchor colour **C₀ = `PT_REFC`**. The anchor is a convention —
the constant of integration of a differential correction — and any choice is
admissible provided it is recorded, which `PT_REFC` does.

The defaults are chosen so that the anchor and the reference spectrum describe the
**same star**:

| keyword | default | meaning |
|---|---|---|
| `PT_REFC` | 1.0 | anchor colour; the colour left uncorrected |
| `PT_REFSL` | 1.642 | reference-spectrum slope = α(1.0) from the relation above |
| `APCC_REF` | 1.0 | anchor of the aperture colour terms, pinned to the same value |

so `polyval(AlphaPoly, PT_REFC) = PT_REFSL` exactly. BP−RP = 1.0 is also the median
colour of a typical LAST field, which matters: an anchor far from the field median
makes the correction large and epoch-varying for the bulk of the stars, injecting an
airmass-correlated drift common to all of them.

### Colour terms

Three distinct quantities are called "colour term":

- **Transmission colour term** (`PT_CTA`…`PT_CTA4`, mag per unit $\alpha$) — from evaluating the
  magnitude by integrating an assumed spectrum through the throughput.
- **Image colour term** (`APCC_%s`, mag per mag) — from the aperture correction.
- **Airmass colour term** (mag per mag per airmass) — the change with airmass of the magnitude
  of a star offset in colour from a fiducial. Not written to the header; derivable from the data.

Neither the transmission nor the image colour term is applied to the catalog magnitudes: both are
measured per image and recorded so that a user can apply them on demand
(`imProc.calib.applyColorTerm`). The transmission term is a polynomial in the offset from the
reference slope,

    d = alpha(BP_RP) - PT_REFSL
    DeltaMag(d) = PT_CTA*d + PT_CTA2*d^2 + PT_CTA3*d^3 + PT_CTA4*d^4

applied as `DeltaMag(d_star) - DeltaMag(d_anchor)`, so it vanishes at BP−RP = `PT_REFC`. The
relation $\alpha$(BP−RP) is the same for every image and is given on
[LAST_DP_PhotometricCalibration](LAST_DP_PhotometricCalibration).

> **Note.** Because the calibration integrates a reference spectrum of slope `PT_REFSL` = 1.642
> rather than a flat $F_\nu$ one, the catalog magnitudes are **not on the AB scale**. The offset is
> `PT_DZPAB`.