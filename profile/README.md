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

**Skyborn** is a modular atmospheric and climate science ecosystem combining clean, pure-Python NumPy and `xarray` interfaces with **Pure-Rust** native extension kernels (`PyO3` + `Rayon` + `faer` SIMD). All core packages distribute self-contained prebuilt wheels for **Linux, macOS, and Windows** across **Python 3.9+** with zero `gfortran`, C, or Cython build dependencies.

## Pure-Rust Ecosystem Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/skyborn-org/.github/main/assets/skyborn_ecosystem_architecture.svg" alt="Skyborn Pure-Rust Ecosystem Architecture" width="880"/>
</p>

Install the unified suite (`pip install skyborn`), add optional CDO support (`pip install "skyborn[cdo]"`), or adopt standalone Pure-Rust packages directly:

| Repository | Latest | Install | Core Scope |
| :--- | :---: | :--- | :--- |
| [**`Skyborn`**](https://github.com/skyborn-org/Skyborn) | [![PyPI](https://img.shields.io/pypi/v/skyborn)](https://pypi.org/project/skyborn/) | `pip install skyborn` | Unified pure-Python frontend (`calc`, `windspharm`, `ROF`, `interp`, `gridfill`, `plot`, `spharm`, `emergent_constraints`) |
| [**`skyborn-backend`**](https://github.com/skyborn-org/skyborn-backend) | [![PyPI](https://img.shields.io/pypi/v/skyborn-backend)](https://pypi.org/project/skyborn-backend/) | `pip install skyborn-backend` | Pure-Rust PyO3 + Rayon workspace: Mann–Kendall &amp; Theil–Sen, GPI, CAPE/DCAPE/SRH, Lanczos, Liang causality, `gridfill`, `interp` |
| [**`skyborn-spharm`**](https://github.com/skyborn-org/skyborn-spharm) | [![PyPI](https://img.shields.io/pypi/v/skyborn-spharm)](https://pypi.org/project/skyborn-spharm/) | `pip install skyborn-spharm` | Pure-Rust (`faer` + `realfft` + Rayon) spherical harmonics &amp; ECMWF reduced Gaussian grids, native `f32`/`f64`, zero-copy `S2N` |
| [**`skyborn-plot`**](https://github.com/skyborn-org/skyborn-plot) | [![PyPI](https://img.shields.io/pypi/v/skyborn-plot)](https://pypi.org/project/skyborn-plot/) | `pip install skyborn-plot` | Pure-Rust Matplotlib/Cartopy geometry engine: NCL-style `curly_vector` (`ref_length_px`), `arrow_contour`, `shadow_contourf`, `scatter` |
| [**`Skyborn-cdo`**](https://github.com/skyborn-org/Skyborn-cdo) *(optional)* | [![PyPI](https://img.shields.io/pypi/v/skyborn-cdo)](https://pypi.org/project/skyborn-cdo/) | `pip install "skyborn[cdo]"` | Optional precompiled Climate Data Operators (CDO) CLI wrapper |
| [**`skyborn-tutorials`**](https://github.com/skyborn-org/skyborn-tutorials) | — | *Notebooks* | End-to-end Jupyter notebooks and scripts for climate diagnostics and publication figures |

---

## Performance Highlights

<p align="center">
  <img src="https://raw.githubusercontent.com/skyborn-org/.github/main/assets/skyborn_ecosystem_benchmarks.svg" alt="Skyborn Pure-Rust Cross-Package Performance Highlights" width="880"/>
</p>

*Measured on Apple M5 (`arm64`, 10 CPU, 32 GB RAM) comparing Pure-Rust cores against legacy Fortran/C/Cython and external Python libraries (`pymannkendall`, `tcpyPI`).*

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
