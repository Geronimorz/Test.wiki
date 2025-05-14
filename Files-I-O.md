# Input Files
## TongaLau_Spherical.yml

The inversion is controlled by a single YAML configuration file, typically named ```TongaLau_Spherical.yml```. This file defines all key parameters related to the **model setup**, **data paths**, **inversion priors**, and **MCMC sampling strategy** in a human-readable format.

When the inversion begins, QtomoMCMC will automatically create a directory named after the YAML file (e.g., ```TongaLau_Spherical/```) to store output models and figures.

You can run multiple experiments simply by providing different YAML files with custom settings (e.g., test1.yml, etc.).


> ⚠️ **coordinates** must match the raypath file format. `1 = spherical`, `2 = Cartesian`.
>  
> 📌 **litho_thickness** controls whether a low-Q lithosphere is imposed. Set `add_litho: true` to enable it.
