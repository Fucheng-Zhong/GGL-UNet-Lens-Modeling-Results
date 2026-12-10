# GGL-UNet Lens Modeling Results

Best-fitting parameters and image galleries for real strong-lens candidates in Euclid Q1 and KiDS DR4, modeled with non-singular isothermal ellipsoid (NIE) and elliptical power-law (EPL) mass profiles using GGL-UNet deblending and subsequent parametric fitting.

Analysis code: [GGL-UNET2](https://github.com/Fucheng-Zhong/GGL-UNET2).

## Release contents

This release contains four best-fit parameter tables and 103 PNG gallery pages. `target_index.csv` links each target to its model run and gallery directory; `manifest.csv` records file sizes and SHA-256 checksums.

| Survey | Mass model | Deblender version | Fitted systems | PNG pages |
|---|---|---|---:|---:|
| Euclid Q1 | NIE | v011 | 325 | 41 |
| Euclid Q1 | EPL | v001 | 337 | 43 |
| KiDS DR4 | NIE | v009 | 79 | 9 |
| KiDS DR4 | EPL | v001 | 88 | 10 |

There are 829 model-fit records, not 829 distinct lenses. NIE and EPL samples overlap but are not identical because selection is performed independently for each deblender. There are 283 common Euclid targets and 67 common KiDS targets.

The four parameter tables total approximately 489 KiB. The 103 PNG pages total approximately 96.90 MiB. Together they occupy approximately 97.38 MiB, excluding documentation and additional configuration files.

```text
README.md
data/
  euclid/nie_v011/best_parameters_all.fits
  euclid/epl_v001/best_parameters_all.fits
  kids/nie_v009/best_parameters_all.fits
  kids/epl_v001/best_parameters_all.fits
figures/
  euclid/nie_v011/batch_0001_page_001.png
  euclid/epl_v001/...
  kids/nie_v009/...
  kids/epl_v001/...
configs/                         # Reconstruction priors; see note below
target_index.csv
manifest.csv
```

The data release is intended to contain compact best-fit tables and rendered previews, rather than full optimization histories, raw survey images, or neural-network checkpoints.

## Sample selection

Euclid candidates are restricted to Discovery Engine A, grades A and B. KiDS uses the real-candidate input catalog supplied to the corresponding pipeline.

Each deblender is applied twice. The second input is the sum of the first-pass deflector and lensed-source predictions. Candidates are retained when all three conditions are satisfied in the reference band:

- Second-pass deflector SNR > 50.
- Second-pass lensed-source SNR > 20.
- Pixel cosine similarity between first- and second-pass lensed-source predictions > 0.95.

The reference band is VIS for Euclid and r for KiDS. The reference-band SNR uses the positive-flux quadrature definition:

```text
SNR(X) = sqrt(sum_valid(max(X, 0)**2 * inverse_variance))
```

Instrumental RMS/inverse-variance maps are used when supplied. A fallback noise estimate may be used for inputs lacking such maps; consult the run diagnostics to identify those cases. The compact parameter tables do not, by themselves, establish the noise provenance for every target.

Passing these criteria indicates deblender consistency and signal significance, not an independent confirmation of lensing or a guarantee of an accurate mass model.

## Fitting procedure

Each system has one deflector and one source. The foreground and source light are represented by Sersic profiles; the deflector mass is modeled with NIE or EPL plus external shear.

The fitting proceeds through three stages:

1. **Deflector-light prefit:** 32 starts, 128 optimization steps, learning rate 0.1. Fit the first-pass deflector prediction and use each fitted light geometry to initialize its corresponding mass model and source-center sampling.
2. **Separate-component fitting:** 32 starts, 512 steps. Fit the first-pass D and LS predictions with separate noise-weighted component objectives. The learning rate is 0.1 for the first 256 steps and 0.01 for the remaining 256.
3. **Joint-image refinement:** initialize from the eight best component-fit starts and optimize the sum D1 + LS1 for 512 steps, using the same 0.1/0.01 schedule.

The runs use float32 and AdamW with betas (0.9, 0.999) and zero weight decay. Candidate capacity is 512 for Euclid and 2048 for KiDS; this is not the number of distinct systems in a batch.

Mass parameters are shared across bands. The mass center and the other-band deflector-light centers are constrained relative to the reference-band light center, with an allowed offset of 0.2 arcsec along each axis. Mass and light axis ratios and position angles are not forced to coincide. Full bounds and parameter-sharing rules belong in the run-specific configuration files.

The separate-component objectives average over valid positive target pixels in each band. The joint objective fits D1 + LS1 and averages the inverse-variance-weighted residual over the full image, with invalid pixels assigned zero inverse variance. Loss values from different fitting stages should not be compared as if their normalizations were identical.

## Reading the best-fit parameters

Each FITS table has one row per fitted system. Match catalogs and model runs using `system_id`, not row number. Many physical columns are arrays with a band axis, commonly shaped `(N_band, 1, 1)` per row; mass parameters shared across bands can therefore appear repeatedly.

Band order:

- Euclid: VIS, Y, J, H; 128 x 128 pixels at 0.1 arcsec/pixel.
- KiDS: u, g, r, i; 64 x 64 pixels at 0.2 arcsec/pixel.

Both image grids span 12.8 x 12.8 arcsec.

Example:

```python
from astropy.table import Table
import numpy as np

table = Table.read('data/euclid/nie_v011/best_parameters_all.fits')
print(len(table), table.colnames)
print(table['system_id'][0])
q = np.asarray(table['deflector.0.mass_model.q'])
print(q.shape)
```

Key column groups:

| Column prefix or name | Meaning |
|---|---|
| `deflector.0.mass_model.*` | Mass scale, shape, center, and profile-specific parameters |
| `deflector.0.shear_model.gamma1`, `gamma2` | Dimensionless external-shear components |
| `deflector.0.lens_light_model.*` | Deflector-light Sersic parameters |
| `source.0.source_light_model.*` | Source-plane Sersic parameters |
| `*_amplitude`, `*_scale`, `*_flux` | Flux parameterization and normalization information used for reconstruction |
| `system_id` | Target identifier |
| `candidate_id`, `epoch_index`, `epoch` | Selected optimizer candidate/history location |
| `loss`, `selected_loss`, `chi2` | Stored optimization diagnostics; inspect array shapes and run conventions before aggregating |

Angular sizes and positions are in arcseconds; PA is in radians. Sersic index n, axis ratio q, shear, and EPL slope are dimensionless. Image-plane centers are relative to the cutout coordinate system, not celestial RA/Dec.

**`mass_model.theta0` is a mass-profile scale parameter, not generally the area-equivalent Einstein radius.** Area-equivalent Einstein radii require a separate critical-curve calculation. Do not relabel `theta0` as `thetaE`.

Some compact exports have limited FITS metadata. Exact reconstruction therefore also requires the matching fitting prior, survey geometry, PSF settings, and code version. The parameter table alone is not a fully self-contained reconstruction package. The original observation is additionally required to reproduce input and residual panels.

## Image galleries

Each page contains up to ten systems, with four columns:

1. Observed input.
2. Best-fitting D + LS.
3. Observed input minus fitted D + LS.
4. Unlensed source S.

Euclid previews use the VIS+J rendering; KiDS previews use gri colors (R=i, G=r, B=g). The display stretches are for visualization and should not be used for quantitative flux measurements. The final page of a fitting batch may have fewer than ten systems.

## Reproducibility and citation

The supplied `reconstruction_prior.yaml` files were prepared for reconstruction from the exported best-fit tables, with bounds expanded to contain those values. They are not guaranteed to reproduce the original optimization bounds. The original run-specific optimizer provenance and exact fitting code commit are not included in these compact exports. Add the associated paper citation and data-release DOI when available. Cite the original Euclid/KiDS data products as well as the modeling work when using these results.

## Usage terms

An explicit license for the derived tables and figures should be chosen by the authors before public release. The code repository and the original survey products may have separate licensing and attribution requirements; this README does not assign a license to either.
