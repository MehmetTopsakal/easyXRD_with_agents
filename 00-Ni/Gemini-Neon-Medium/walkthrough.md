# Walkthrough: 2D-to-1D Integration and Rietveld Refinement of FCC Ni

This walkthrough documents the processing of `Ni.tiff` into a 1D diffraction profile, phase matching against `Ni.cif`, and Rietveld refinement with GSAS-II via `easyXRD`.

## 1. Input Files

| File | Purpose | Key Details |
|---|---|---|
| `Ni.tiff` | 2D synchrotron XRD image | `3888 × 3072` `float32`, Dexela 2923 detector |
| `_calibration.poni` | pyFAI geometry calibration | $\lambda = 0.1799\text{ Å}$, sample-to-detector distance `599.497 mm` |
| `_mask.edf` | Bad-pixel / detector mask | `3888 × 3072` `uint8`, `0.456%` masked pixels |
| `Ni.cif` | Reference crystal structure | FCC Ni ($Fm\bar{3}m$, space group 225, initial $a = 3.52558\text{ Å}$) |
| `_instrument_parameters.gpx` | Calibrated GSAS-II instrument profile | Calibrated on $\text{LaB}_6$ at $\lambda = 0.1799\text{ Å}$ over $q = 1.0\text{–}10.0\text{ Å}^{-1}$ |

## 2. 2D-to-1D Integration & Phase Matching

- **Integration**: `Ni.tiff` was azimuthally integrated using `easyxrd.core.exrd.load_xrd_data()` with `_calibration.poni` and `_mask.edf` over `radial_range=(1.8, 10.3)` $\text{Å}^{-1}$ (`8,500` points, $\Delta q = 0.001\text{ Å}^{-1}$).
  - The lower bound ($1.8\text{ Å}^{-1}$) excludes the beamstop edge and low-$q$ amorphous scattering hump around $1.5\text{ Å}^{-1}$.
  - The upper bound ($10.3\text{ Å}^{-1}$) excludes the noisy detector-corner cutoff while retaining all 11 observed FCC Ni reflections from `(1,1,1)` ($q \approx 3.08\text{ Å}^{-1}$) through `(4,4,0)` ($q \approx 10.08\text{ Å}^{-1}$).
- **Phase Matching**: Loading `Ni.cif` via `load_phases()` indexed all 11 reflections with no unindexed impurity peaks.
- **Exported 1D Profile**: `Ni_1d_profile.dat`.

## 3. Instrument Parameters Check

Inspecting `_instrument_parameters.gpx` showed:

```text
Polariz. =  0.0       Azimuth = 0.0        Zero = 0.0
U        = -29.4296   V       = 13.7913    W    = 0.8709
X        =  0.0752    Y       = -1.0844    Z    = 0.0408
SH/L     =  0.00554
```

With `Y = -1.0844`, the GSAS-II instrumental Lorentzian width $\gamma(2\theta) = X/\cos\theta + Y\tan\theta + Z$ becomes negative above $q = 7.46\text{ Å}^{-1}$ ($2\theta = 12.26^\circ$), which `easyxrd` rightly rejects as unphysical. Clamping `instprm_Y = 0.0` while keeping all remaining parameters (`Polariz`, `Azimuth`, `Zero`, `U`, `V`, `W`, `X`, `Z`, `SH/L`) directly from `_instrument_parameters.gpx` keeps both Gaussian and Lorentzian instrumental widths strictly positive across the full $q = 1.8\text{–}10.3\text{ Å}^{-1}$ range.

## 4. Rietveld Refinement Strategy & Progression

1. **Le Bail Initialization** (`setup_gsas2_refiner`, `normalize=True`):
   - Initial Le Bail fit: `Rwp = 26.500%`, `GoF = 109.095`
   - 10-coefficient Chebyshev background: `Rwp = 22.413%`, `GoF = 92.326`
   - Unit cell parameter $a$: `Rwp = 12.632%`, `GoF = 52.008`
   - Isotropic crystallite size broadening: `Rwp = 8.398%`, `GoF = 34.574`
2. **Transition to Rietveld** (`set_LeBail(to=False)`):
   - Initial Rietveld fit (default $U_{\text{iso}} = 0.01\text{ Å}^2$): `Rwp = 16.722%`, `GoF = 68.841`
3. **Thermal Displacement ($U_{\text{iso}}$)**:
   - Unconstrained refinement of $U_{\text{iso}}$ via `refine_site_property()` drifted negative (`-0.0019 Å²`) due to slight low-$q$ attenuation/extinction on `(1,1,1)` and was automatically discarded by `easyxrd`.
   - Setting $U_{\text{iso}} = 0.0044\text{ Å}^2$ ($B_{\text{iso}} \approx 0.35\text{ Å}^2$, literature room-temperature value for FCC Ni) reduced `Rwp` from `16.722%` to `12.595%`.
4. **Sequential & Joint Rietveld Refinement**:
   - Refined isotropic crystallite size, isotropic microstrain, spherical harmonics preferred orientation (order 4), 12-coefficient Chebyshev background, and lattice parameter $a$ sequentially, followed by a joint refinement of all active physical parameters simultaneously.

## 5. Final Refined Parameters

| Parameter | Value |
|---|---|
| Convergence | `True` |
| $R_{wp}$ | `10.163%` |
| GoF | `41.880` |
| Space group | $Fm\bar{3}m$ (No. 225) |
| Lattice parameter $a$ | `3.52250(2) Å` |
| Unit cell volume $V$ | `43.7071 Å³` |
| Ni $U_{\text{iso}}$ (fixed RT) | `0.0044 Å²` |
| Crystallite size (isotropic) | `0.0994 µm` |
| Microstrain (isotropic) | `169.20 × 10⁻⁶` |
| Preferred orientation (SH order 4) | `C(4,1) = 0.0999` |

## 6. Deliverables & Verification

All outputs were generated and verified in `/home/mt/repos/easyXRD_with_agents/00-Ni/Gemini-Neon-Medium`:

- `Ni_Rietveld_Refinement.ipynb` — Executed end-to-end with `nbclient` using the `/home/mt/mpixi` Pixi environment (`20` cells, `5` embedded plots, `0` errors)
- `Ni_1d_profile.dat` — Integrated 1D XRD profile
- `Ni_rietveld_refined.gpx` — Final refined GSAS-II project
- `Ni_rietveld_refined.cif` — Final refined FCC Ni CIF
- `walkthrough.md` — This summary document
