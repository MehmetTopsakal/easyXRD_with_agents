# Nickel powder diffraction walkthrough

The [executed notebook](Ni_Rietveld.ipynb) converts [Ni.tiff](Ni.tiff) into a [1D profile](Ni_profile.xye) and refines a face-centred cubic Ni model in GSAS-II. All 11 detected peak groups match the supplied Ni structure. The main fit uses 10 groups and gives **a = 3.52265 Å** on the supplied calibration.

![Observed and calculated nickel diffraction profiles with the difference curve and three peak details](Ni_Rietveld.png)

## Reproduce the analysis

Start JupyterLab in the analysis directory with the same Pixi environment.

```bash
cd /home/mt/repos/easyXRD_with_agents/00-Ni/GPT-6.3-Astra-High
/home/mt/mpixi/.pixi/envs/default/bin/python -m jupyterlab Ni_Rietveld.ipynb
```

Choose the kernel backed by `/home/mt/mpixi/.pixi/envs/default/bin/python`, then select **Restart Kernel and Run All Cells**. A rerun replaces the generated outputs in this directory. Save a copy of any edited results first. The notebook checks all five input files against their initial SHA-256 hashes.

The original run used easyXRD 2026.11.13, pyFAI 2026.9.0, FabIO 2026.6.0 and GSAS-II v5.10.1. The workflow follows the [image integration](https://github.com/MehmetTopsakal/easyXRD_examples/blob/7472114424242023778b4681f9a8ca986fd06a1f/05_instrument_parameters_optimization.ipynb) and [GPX import](https://github.com/MehmetTopsakal/easyXRD_examples/blob/7472114424242023778b4681f9a8ca986fd06a1f/02_intermediate.ipynb) examples.

## 1. Integrate the detector image

1. Read the 3,888 × 3,072 floating-point frame in its native orientation. Exclude the 54,514 nonzero pixels in [the EDF mask](_mask.edf), or 0.456% of the detector.
2. Load [the PONI geometry](_calibration.poni) for the Dexela 2923 detector. The sample-to-detector distance is 599.4972 mm. Both the PONI and [reference GPX](_instrument_parameters.gpx) give a wavelength of 0.1799 Å.
3. Use easyXRD to call pyFAI’s direct 1D integration with solid-angle correction and bounding-box pixel splitting. Integrate 0.40–10.40 Å⁻¹ at Δq = 0.002 Å⁻¹. No extra dark, flat-field, polarization or smoothing correction was applied.
4. Convert q to degrees using 2θ = 2 arcsin(qλ / 4π). Save all 5,000 bins in [Ni_profile.xye](Ni_profile.xye). Its three columns are 2θ in degrees, intensity in arbitrary units and nominal standard error.
5. Inspect the separate 180-sector azimuthal map in the notebook. The fraction of sectors with data estimates how much of each ring the detector captured.

## 2. Match the peaks and select the fit range

[Ni.cif](Ni.cif) supplies the starting cell, **Fm-3m, No. 225**, with a = 3.52557618 Å. For fcc Ni, the allowed indices are all odd or all even. The notebook groups reflections with identical spacings, including 511 and 333, then compares each predicted position with the nearest detected maximum within 0.025 Å⁻¹.

The main fit spans **2.30–9.55 Å⁻¹** (3.7755–15.7143° 2θ). This excludes diffuse low-angle scattering and the 440 ring, where only 7.8% of azimuthal sectors contain data. The full profile retains that ring for a separate sensitivity check. The peak matches support the Ni assignment but cannot rule out trace phases.

## 3. Refine the structure

Create a new project using the current instrument values from the first powder histogram in the reference GPX. The reference phase is LaB₆. Only Ni enters the new refinement. The notebook disables the automatic Le Bail pass so the structure determines reflection intensities throughout. It fixes Ni at the origin with full occupancy, fixes the phase scale and refines the histogram scale.

**Peak-width check.** The imported Lorentzian width becomes negative above about 12.252° 2θ. In the new project, start X at 0.15 and refine it along with Gaussian coefficients U, V and W. Keep Y, Z, asymmetry, wavelength, zero, polarization and azimuth fixed. Both final width components stay positive across the fitted interval. Separate size and microstrain broadening were held negligible, so the fitted profile combines instrument and sample effects.

Each stage keeps the previously released parameters active.

| Stage | Rwp (%) |
|---|---:|
| Histogram scale and 10 Chebyshev background coefficients | 27.0086 |
| Add the cubic cell parameter | 22.8258 |
| Add W and X | 14.4628 |
| Add U and V | 14.3398 |
| Add powder extinction | 3.3907 |
| Add Ni isotropic displacement | 3.2612 |
| Joint refinement with tighter convergence tolerance | **3.2604** |

## 4. Evaluate the fit

The fit converged with 3,625 observations and 18 variables. The maximum shift divided by its standard uncertainty was 0.025.

| Quantity | Result |
|---|---:|
| Cubic cell parameter | 3.5226453 ± 0.0000109 Å |
| Unit-cell volume | 43.71261 ± 0.00040 Å³ |
| Rp | 2.4440% |
| Rwp | 3.2604% |
| Goodness of fit | 14.868 |

**Precision and accuracy.** The uncertainties are formal GSAS-II estimates. The PONI identifies Ni as the calibrant, so this measurement depends on the supplied geometry. Reducing the upper limit to 8.20 Å⁻¹ shifted a by −0.00002797 Å, more than its formal uncertainty. Extending the limit to 10.25 Å⁻¹ to include 440 shifted a by only +0.00000075 Å.

**Residuals and weighting.** The fit uses inverse variances from pyFAI’s nominal Poisson model. Detector gain and measured pixel variances were unavailable. Pixel splitting also correlates adjacent bins. The high goodness of fit and structured residuals near strong peaks show that these uncertainties and the model do not fully describe the data. Scale and extinction have a correlation of +0.9975. Treat extinction and the Ni displacement parameter as model-dependent.

## 5. Inspect the saved results

| File | Contents |
|---|---|
| [Ni_Rietveld.ipynb](Ni_Rietveld.ipynb) | Executed workflow, detector and azimuthal maps, peak assignments and range tests |
| [Ni_profile.xye](Ni_profile.xye) | Full integrated profile, including bins outside the fit |
| [Ni_fit.dat](Ni_fit.dat) | 2θ, q, observed intensity, total calculated intensity, background, observed minus calculated and nominal standard error |
| [Ni_Rietveld.gpx](Ni_Rietveld.gpx) | Editable GSAS-II project with the final refinement flags |
| [Ni_refined.cif](Ni_refined.cif) | Refined Ni structure and isotropic displacement parameter |
| [Ni_Rietveld.nc](Ni_Rietveld.nc) | Full profile, fit, covariance, refinement history, range tests and input hashes |
| [Ni_Rietveld.png](Ni_Rietveld.png) | Refinement plot with residuals and peak details |

The notebook reopens the exported project, CIF, profile and NetCDF dataset. A separate refinement of a copy of the saved GPX reproduced the cell parameter to seven decimal places.
