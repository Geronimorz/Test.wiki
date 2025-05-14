## TongaLau_Spherical.yml

The inversion is controlled by a single YAML configuration file, typically named ```TongaLau_Spherical.yml```. This file defines all key parameters related to the **model setup**, **data paths**, **inversion priors**, and **MCMC sampling strategy** in a human-readable format.

When the inversion begins, QtomoMCMC will automatically create a directory named after the YAML file (e.g., ```TongaLau_Spherical/```) to store output models and figures.

**Note**: You can run multiple experiments simply by providing different YAML files with custom settings (e.g., test1.yml, etc.).

The file is organized into six main blocks:
> ```
> TongaLau_Spherical.yml
> ├── Inversion Settings
> ├── File Paths
> ├── Voronoi Parameters
> ├── Monte Carlo Parameters
> ├── Map Parameters
> └── Plotting Parameters
Each block is described below.

## 1. Inversion Settings

