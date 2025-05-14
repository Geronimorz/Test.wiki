## TongaLau_Spherical.yml

The inversion is controlled by a single YAML configuration file, typically named ```TongaLau_Spherical.yml```. This file defines all key parameters related to the **model setup**, **data paths**, **inversion priors**, and **MCMC sampling strategy** in a human-readable format.

When the inversion begins, QtomoMCMC will automatically create a directory named after the YAML file (e.g., ```TongaLau_Spherical/```) to store output models and figures.

**Note**: You can run multiple experiments simply by providing different YAML files with custom settings (e.g., test1.yml, etc.).

The file is organized into six main blocks:
> ```
> +-------------------------+
> |  TongaLau_Spherical.yml |
> +-------------------------+
> |  Inversion Settings     |
> |  File Paths             |
> |  Voronoi Parameters     |
> |  Monte Carlo Parameters |
> |  Map Parameters         |
> |  Plotting Parameters    |
> +-------------------------+

Each block is described below.

## 1. Inversion Settings
| Parameter               | Description                                                                                   |
|-------------------------|-----------------------------------------------------------------------------------------------|
| `coordinates`           | Coordinate system: `1` = spherical, `2` = Cartesian. Affects model setup, ray geometry, and interpolation. |
| `lon0`, `lat0`, `beta`  | Origin and rotation angle (in radians). ⚠️ Used **only** when `coordinates = 2` (Cartesian mode). |
| `debug_prior`           | Debug mode toggle: `0` = normal inversion, `1` = test mode. ⚠️ Use only to validate code behavior. |
| `plot_voronoi`          | If true, plots individual Voronoi cells per model. ⚠️ Enable only when computational resources permit. |
| `add_yVec`              | Enables full 3D inversion when set to `1`. ⚠️ 2D/1D options are experimental and not yet fully supported. |
| `add_systematic_tsterr` | Whether to add a constant systematic error to all t* values.                                   |
| `systematic_tsterr`     | Magnitude (in seconds) of the systematic t* error to be added.                               |
| `ray_interpolate`       | If true, interpolates ray paths to improve model resolution.                                 |
| `seg_len`               | Maximum segment length (in km) when splitting rays for interpolation.                        |
| `interp_depth`          | Maximum depth (in km) to which raypaths are interpolated.                                    |
| `add_litho`             | If true, includes a fixed lithospheric layer with low attenuation (from PREM).               |
| `litho_thickness`       | Thickness (in km) of the lithosphere layer, typically based on lithospheric age.             |

## 2. File Paths
