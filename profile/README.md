<p align="center">
  <a href="https://github.com/skyborn-org/Skyborn" target="_blank">
    <img src="https://raw.githubusercontent.com/skyborn-org/Skyborn/main/docs/source/_static/SkyBornLogo.svg" alt="Skyborn Logo" width="420"/>
  </a>
</p>

<h3 align="center">High-Performance Python, C, and Fortran Ecosystem for Atmospheric &amp; Climate Science</h3>

<p align="center">
  <a href="https://pypi.org/project/skyborn/"><img src="https://badge.fury.io/py/skyborn.svg" alt="PyPI version"/></a>
  <a href="https://pypi.org/project/skyborn/"><img src="https://img.shields.io/pypi/pyversions/skyborn" alt="Python versions"/></a>
  <a href="https://pypi.org/project/skyborn/"><img src="https://img.shields.io/pypi/dm/skyborn" alt="PyPI downloads"/></a>
  <a href="https://skyborn.readthedocs.io/en/latest/"><img src="https://img.shields.io/badge/docs-ReadTheDocs-brightgreen" alt="Documentation"/></a>
  <a href="https://doi.org/10.5281/zenodo.18075252"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.18075252.svg" alt="DOI"/></a>
  <a href="https://github.com/skyborn-org/Skyborn/blob/main/LICENSE"><img src="https://img.shields.io/github/license/skyborn-org/Skyborn" alt="License"/></a>
</p>

---

**Skyborn** provides compiled Fortran, C, and Cython numerical kernels wrapped in clean NumPy and `xarray` interfaces for atmospheric dynamics, climate attribution, causal inference, spherical harmonic analysis, and publication-grade meteorological visualization.

## Modular Ecosystem Architecture

Starting with **`skyborn 0.5.0`**, the compiled backends are decoupled into dedicated repositories so users can either install the unified suite (`pip install skyborn`) or adopt standalone components independently:

| Repository | PyPI Package | Import Namespace | Core Scope |
| :--- | :--- | :--- | :--- |
| [**`Skyborn`**](https://github.com/skyborn-org/Skyborn) | `pip install skyborn` | `import skyborn` | Unified pure-Python umbrella (`calc`, `windspharm`, `ROF`, `interp`, `gridfill`, `plot`, `spharm`, `emergent_constraints`) |
| [**`skyborn-plot`**](https://github.com/skyborn-org/skyborn-plot) | `pip install skyborn-plot` | `import skybornplot` | Pure-C Matplotlib/Cartopy engines: NCL-style `curly_vector`, `arrow_contour`, `shadow_contourf`, `scatter` |
| [**`skyborn-spharm`**](https://github.com/skyborn-org/skyborn-spharm) | `pip install skyborn-spharm` | `import skybornspharm` | Modern Fortran/OpenMP SPHEREPACK &amp; reduced Gaussian grid spherical harmonic transforms |
| [**`skyborn-backend`**](https://github.com/skyborn-org/skyborn-backend) | `pip install skyborn-backend` | `import skybornbackend` | Compiled kernels for multidimensional Mann–Kendall trends, GPI, CAPE/SRH, Lanczos filtering, Liang–Kleeman causality, `gridfill`, and `interp` |
| [**`Skyborn-cdo`**](https://github.com/skyborn-org/Skyborn-cdo) | `pip install skyborn-cdo` | `import skyborn_cdo` | Precompiled Climate Data Operators (CDO) Python wrapper for Linux, macOS, and Windows |
| [**`skyborn-tutorials`**](https://github.com/skyborn-org/skyborn-tutorials) | *Tutorials &amp; Gallery* | *Notebooks* | End-to-end Jupyter notebooks and scripts for climate diagnostics and publication figures |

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

Install the full ecosystem in one command:

```bash
pip install skyborn
```

Or install standalone packages directly:

```python
# Unified Skyborn workflow
import skyborn as skb
from skyborn.windspharm.xarray import VectorWind
from skyborn.plot import curly_vector

# Standalone NCL-style plotting (no Fortran dependency)
import skybornplot as splt

# Standalone spherical harmonic transforms (drop-in modern pyspharm replacement)
from skybornspharm import Spharmt, ReducedGaussianSpharmt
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
