<p align="center">
  <a href="https://github.com/skyborn-org/Skyborn" target="_blank">
    <img src="https://raw.githubusercontent.com/skyborn-org/Skyborn/main/docs/source/_static/SkyBornLogo.svg" alt="Skyborn Logo" width="420"/>
  </a>
</p>

<h3 align="center">Pure-Python &amp; Pure-Rust Ecosystem for Atmospheric &amp; Climate Science</h3>

<p align="center">
  <a href="https://pypi.org/project/skyborn/"><img src="https://badge.fury.io/py/skyborn.svg" alt="PyPI version"/></a>
  <a href="https://pypi.org/project/skyborn/"><img src="https://img.shields.io/pypi/pyversions/skyborn" alt="Python versions"/></a>
  <a href="https://pypi.org/project/skyborn/"><img src="https://img.shields.io/pypi/dm/skyborn" alt="PyPI downloads"/></a>
  <a href="https://skyborn.readthedocs.io/en/latest/"><img src="https://img.shields.io/badge/docs-ReadTheDocs-brightgreen" alt="Documentation"/></a>
  <a href="https://doi.org/10.5281/zenodo.18075252"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.18075252.svg" alt="DOI"/></a>
  <a href="https://github.com/skyborn-org/Skyborn/blob/main/LICENSE"><img src="https://img.shields.io/github/license/skyborn-org/Skyborn" alt="License"/></a>
</p>

---

**Skyborn** is a modular atmospheric and climate science ecosystem combining clean, pure-Python NumPy and `xarray` interfaces with **Pure-Rust** native extension kernels (`PyO3` + `Rayon` + `faer` SIMD). All core packages distribute self-contained prebuilt wheels for **Linux, macOS, and Windows** across **Python 3.9–3.15** with zero `gfortran`, C, or Cython build dependencies.

## Pure-Rust Ecosystem Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/skyborn-org/.github/main/assets/skyborn_ecosystem_architecture.svg" alt="Skyborn Pure-Rust Ecosystem Architecture" width="880"/>
</p>

Install the unified suite (`pip install skyborn`), add optional CDO support (`pip install "skyborn[cdo]"`), or adopt standalone Pure-Rust packages directly:

| Repository | PyPI Package | Import Namespace | Core Scope |
| :--- | :--- | :--- | :--- |
| [**`Skyborn`**](https://github.com/skyborn-org/Skyborn) | `pip install skyborn` | `import skyborn` | Unified pure-Python frontend (`calc`, `windspharm`, `ROF`, `interp`, `gridfill`, `plot`, `spharm`, `emergent_constraints`) |
| [**`skyborn-backend`**](https://github.com/skyborn-org/skyborn-backend) | `pip install skyborn-backend` | `import skybornbackend` | Pure-Rust PyO3 + Rayon workspace (7 crates): multidimensional Mann–Kendall &amp; Theil–Sen, GPI, CAPE/DCAPE/SRH, Lanczos, Liang–Kleeman causality, `gridfill`, and `interp` |
| [**`skyborn-spharm`**](https://github.com/skyborn-org/skyborn-spharm) | `pip install skyborn-spharm` | `import skybornspharm` | Pure-Rust (`faer` + `realfft` + Rayon) spherical harmonics &amp; ECMWF reduced Gaussian grids (`O80`–`O1280`), native `f32`/`f64`, zero-copy C-order &amp; `S2N` |
| [**`skyborn-plot`**](https://github.com/skyborn-org/skyborn-plot) | `pip install skyborn-plot` | `import skybornplot` | Pure-Rust Matplotlib/Cartopy geometry acceleration: NCL-style `curly_vector` (`ref_length_px` cross-panel scaling), `arrow_contour`, `shadow_contourf`, `scatter` |
| [**`Skyborn-cdo`**](https://github.com/skyborn-org/Skyborn-cdo) *(optional)* | `pip install "skyborn[cdo]"` | `import skyborn_cdo` | Optional precompiled Climate Data Operators (CDO) Python wrapper for Linux, macOS, and Windows |
| [**`skyborn-tutorials`**](https://github.com/skyborn-org/skyborn-tutorials) | *Tutorials &amp; Gallery* | *Notebooks* | End-to-end Jupyter notebooks and scripts for climate diagnostics and publication figures |

---

## Cross-Package Performance Highlights

Measured on **Apple M5** (`arm64`, 10 CPU, 32 GB RAM) using live PyPI releases: **`skyborn-backend 0.2.1`**, **`skyborn-plot 0.2.0`**, and **`skyborn-spharm 0.2.0`** on Python `3.13.18` (`numpy 2.5.5`) compared against **`v0.1.0`** wheels on Python `3.12.16` and external Python libraries (`pymannkendall 1.4.3`, `tcpyPI 1.5.0`).

<p align="center">
  <img src="https://raw.githubusercontent.com/skyborn-org/.github/main/assets/skyborn_ecosystem_benchmarks.svg" alt="Skyborn Pure-Rust Cross-Package Performance Highlights" width="880"/>
</p>

| Package &amp; Benchmark | Input Shape | Pure-Rust v0.2.x (median) | Baseline (median) | Speedup / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`skyborn-backend` (`0.2.1`)**: Mann–Kendall Hamed–Rao | `(60, 500)` | `0.63 ms` | `400.96 ms` (`pymannkendall 1.4.3`) | **`633.3x`** (`tau` diff `0.0`) |
| **`skyborn-backend` (`0.2.1`)**: Mann–Kendall Original | `(60, 2000)` | `2.59 ms` | `1465.47 ms` (`pymannkendall 1.4.3`) | **`566.9x`** (`z/tau` diff `0.0`) |
| **`skyborn-backend` (`0.2.1`)**: MK Score/Var/Sen Batch | `(60, 2000)` | `1.91 ms` | `37.69 ms` (`v0.1.0`) | **`19.73x`** (diff `0.0`) |
| **`skyborn-backend` (`0.2.1`)**: GPI Gridded | `(8, 32, 64)` | `3.18 ms` | `37.45 ms` (`tcpyPI 1.5.0`) / `12.39 ms` (`v0.1.0`) | **`11.76x`** vs `tcpyPI` / **`3.89x`** vs `v0.1.0` |
| **`skyborn-backend` (`0.2.1`)**: Bilinear Regrid ND | `(12, 360, 181)` | `0.17 ms` | `1.74 ms` (`v0.1.0`) | **`10.38x`** (`8.88e-16` diff) |
| **`skyborn-backend` (`0.2.1`)**: Poisson Gridfill | `(73, 144, 12)` | `8.47 ms` | `82.74 ms` (`v0.1.0`) | **`9.77x`** (diff `0.0`) |
| **`skyborn-plot` (`0.2.0`)**: `contour_build_arrow_segments` | `200` contours | `0.0105 ms` | `0.2594 ms` (`v0.1.0`) | **`24.80x`** (diff `0.0`) |
| **`skyborn-plot` (`0.2.0`)**: `trace_ncl_glyphs` (400 batch) | `400` glyphs | `0.43 ms` | `2.57 ms` (`v0.1.0` loop) | **`5.92x`** |
| **`skyborn-plot` (`0.2.0`)**: `curly_vector` Agg E2E | `(73, 144)` | `39.02 ms` | `56.99 ms` (`v0.1.0`) | **`1.46x`** (2-panel `ref_length_px`: `66.84 ms`) |
| **`skyborn-spharm` (`0.2.0`)**: `grdtospec` / `spectogrd` | `F160 (160x320, nt=96)` | `10.52 ms` / `8.35 ms` | *S2N C-order float32* | Round-trip err `9.42e-09` (`f64` `73x144`: `4.03e-16`) |
| **`skyborn-spharm` (`0.2.0`)**: `F480` &amp; `O80` Reduced | `960x1920 (nt=8)` / `27,840 pts` | `70.47 ms` / `3.86 ms` | *Rust-only capability* | Eliminates `SPHEREPACK` `int32` `ierror=4` overflow |

---

## Visual Highlights

<table>
  <tr>
    <td width="33%" align="center">
      <a href="https://github.com/skyborn-org/skyborn-plot">
        <img src="https://raw.githubusercontent.com/skyborn-org/Skyborn/main/docs/source/images/hadley_msf_v_omega_ncl_curly.png" alt="Meridional Overturning Curly Vectors"/>
      </a>
      <br/><sub><b>Curly Vector Cross-Sections</b> (<code>skyborn-plot</code>)</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://github.com/skyborn-org/skyborn-spharm">
        <img src="https://raw.githubusercontent.com/skyborn-org/Skyborn/main/docs/source/images/windspharm_sfvp_analysis.png" alt="Helmholtz Streamfunction and Velocity Potential"/>
      </a>
      <br/><sub><b>Helmholtz Wind Decomposition</b> (<code>skyborn-spharm</code>)</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://github.com/skyborn-org/Skyborn">
        <img src="https://raw.githubusercontent.com/skyborn-org/Skyborn/main/docs/source/images/precipitation_trends_comparison_1979_2014.png" alt="Spatial Trend and Mann-Kendall Analysis"/>
      </a>
      <br/><sub><b>Spatial Trend &amp; Mann–Kendall Tests</b> (<code>skyborn.calc</code>)</sub>
    </td>
  </tr>
</table>

---

## Quick Start

Install the full Pure-Rust backed ecosystem in one command:

```bash
pip install skyborn
```

Include optional precompiled CDO binaries (`Skyborn-cdo`):

```bash
pip install "skyborn[cdo]"
```

Use unified `skyborn` APIs or standalone Pure-Rust packages directly:

```python
# Unified Skyborn workflow
import skyborn as skb
from skyborn.windspharm.xarray import VectorWind
from skyborn.plot import curly_vector

# Standalone NCL-style plotting (Pure-Rust geometry engine)
import skybornplot as splt

# Standalone spherical harmonic transforms (Pure-Rust drop-in pyspharm replacement)
from skybornspharm import SpharmTransform, ReducedGaussianSpharmt
```

---

## Citation

If **Skyborn** contributes to your research, please cite:

```bibtex
@software{su2025skyborn,
  author = {Su, Qianye},
  title  = {Skyborn: Climate Data Analysis Toolkit},
  year   = {2025},
  doi    = {10.5281/zenodo.18075252},
  url    = {https://doi.org/10.5281/zenodo.18075252}
}
```
