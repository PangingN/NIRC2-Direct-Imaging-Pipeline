# NIRC2-Direct-Imaging-Pipeline

A Google Colab pipeline for **astrometry, photometry and contrast curves** from Keck/NIRC2 adaptive optics images. Given a folder of calibrated, distortion-corrected FITS frames, it does the following:

1. Measures the host star (and any companions) in every frame
2. Calculates each companion's separation, position angle and contrast, with uncertainties
3. Aligns each frame on the host star, rotates it north-up, and stacks the frames
4. Computes a 5σ contrast curve (detection limit vs. separation) from the stacked image
5. Plots diagnostics to check that the measurements are stable from frame to frame

It works on both direct (non-coronagraphic) and coronagraphic data.

## Requirements

Run in Google Colab with your data in Google Drive.

```
numpy
pandas
matplotlib
scipy
astropy
photutils>=2.0     # for photutils.psf.fit_fwhm
ccdproc
```

```
!pip install photutils ccdproc
```

## Input data

- Calibrated NIRC2 frames (dark-subtracted, flat-fielded, **dewarped**) in a single folder.
- File names must match the pattern `n*.fits` (standard NIRC2 naming). Change the glob in Section 4 if yours are different.
- Headers must include `DATE-OBS`, `PARANG` (or `ROTPOSN` as a fallback), and `FWINAME` (the filter).

## How to use

Run the notebook sections in order.

| Section | What it does |
|---|---|
| **0 Mount Drive** | Mounts Google Drive and installs dependencies |
| **1 Configuration** | Set the paths, host star position, companion guesses, coronagraph flag and number of workers |
| **2 Quick-look** | Shows one frame with your host and companion guesses overlaid, so you can check them before the full run |
| **3 Pipeline core** | Loads the calibration constants and measurement functions |
| **4 Measure** | Measures every frame and saves per-frame results and the combined companion astrometry |
| **5 Register & stack** | Aligns frames on the host, rotates them north-up, and combines them with a sigma-clipped average |
| **6 Contrast curve** | Calculates 5σ contrast vs. separation from the stacked image |
| **7 Diagnostics** | Plots host and companion positions, counts and separation for each frame |

### Configuration (Section 1)

| Variable | Description |
|---|---|
| `CAL_DIR` | Folder containing the calibrated FITS frames |
| `OUTPUT_DIR` | Where all outputs are written (created if missing) |
| `HOST_POS` | Approximate `(x, y)` pixel position of the host star in the **first** frame, as read off DS9 |
| `COMPANION_GUESSES` | List of approximate `(x, y)` companion positions in the first frame. Use `[]` to skip astrometry and only make a contrast curve |
| `CORONAGRAPH` | `True` applies the coronagraph throughput and error corrections |
| `N_WORKERS` | Number of parallel threads for Section 4 (2 is safe on the free Colab tier) |

## Methods

### Source measurement
- **Background:** sigma-clipped median in an annulus from 10 to 15 px around each source.
- **Centroid:** 2D Gaussian centroid (`photutils.centroids.centroid_2dg`) in a 7×7 px box, repeated twice.
- **FWHM:** PSF fit with `photutils.psf.fit_fwhm`.
- **Photometry:** aperture sum with a radius of 5 px.
- **Close companions** (< 20 px from the host): the host and companion are fit together as a sum of 2D Gaussians plus a constant background, so their PSFs don't contaminate each other's measurements.

### Following companions across frames
NIRC2 observations usually track the pupil, so the field rotates from frame to frame. Each companion guess is rotated around the host by the change in parallactic angle relative to the first frame. This gives a starting position for every frame.

### Astrometry
- Separation = pixel separation × plate scale.
- Position angle is measured east of north, corrected with the frame's parallactic angle.
- The plate scale and north offset depend on the observation date. The pipeline uses the post-2015 values (the NIRC2 recalibration after realignment, valid from 2015.28 onward) or the pre-2015 values automatically:

| Epoch | Plate scale (mas/px) | North offset (°) |
|---|---|---|
| ≥ 2015.2793 | 9.971 ± 0.004 | 0.262 ± 0.020 |
| < 2015.2793 | 9.952 ± 0.002 | 0.252 ± 0.009 |

- **Uncertainties** add the following in quadrature: the frame-to-frame scatter, the residual distortion (1 mas), the plate scale error, and the north offset error.

### Contrast
- Raw contrast = companion counts / host counts, converted to Δmag. The final value is the mean across frames, and its error is the scatter between frames.
- In coronagraph mode, a throughput correction for the 600 mas mask is added (H: 7.51 ± 0.14 mag, Ks: 6.65 ± 0.10 mag).

### Registration & stacking
Each frame is rotated by its parallactic angle so north is up, shifted so the host star lands on a whole pixel, and trimmed to a common odd-sized box centered on the host. The frames are combined with `ccdproc.combine` (average, 5σ clipping with median and MAD std).

### Contrast curve
- The stacked image is normalized by the host's peak, found with a 2D Gaussian fit. In coronagraph mode the peak is first corrected for mask throughput.
- Concentric annuli 50 mas wide run from the inner working angle (50 mas direct, 400 mas coronagraph) out to the edge of the image.
- In each annulus, the 5σ limit is 5 × the standard deviation of the pixels after 5σ clipping. Known companions are masked out (30 px radius).
- Detected companions are plotted on top of the curve.

## Outputs

```
OUTPUT_DIR/
├── measurement/
│   ├── indiv_measurements.csv    # per-frame host & companion positions, counts, FWHM, sep, PA, contrast
│   └── binary_astrometry.csv     # final sep, PA, Δmag (± errors) per companion
├── north_aligned/
│   ├── n*.fits                   # registered, north-up frames
│   └── combined.fits             # final stacked image
├── contrast_curves/
│   ├── contrast_curve.csv        # sep_mas, contrast_5sigma
│   └── contrast_curve.png
└── diagnostics.png               # per-frame stability plots
```

## Limitations

- The contrast curve is **raw**: there is no PSF subtraction (ADI/RDI/KLIP) and no correction for small-sample statistics at small separations (Mawet et al. 2014).
- Close companions are fit with Gaussians rather than a real PSF model.
- Measurements assume the host star stays near `HOST_POS` in every frame. Large drifts between frames need a better starting position.
- Section 4 uses threads instead of processes, because multiprocessing has pickling problems in Colab notebooks.
