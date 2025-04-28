Welcome to the `derpy` wiki!

Contributors: Jaren N. Ashcraft, Courtney Duong, William Melby, Rebecca Zhang, Andy Zhou


`derpy` is the control and data reduction software written for the "Derp" polarimeter at UC Santa Barbara's MAPL lab. This name comes from the phoneticization of the acronym for "Dual Rotating Retarder Polarimeter" or (DRRP). Rebecca Zhang is credited with first giving the polarimeter the name, and Jaren Ashcraft committed to the bit.


# Requirements + Dependencies
`derpy` requires several non-standard libraries to communicate with the hardware that we use that aren't available to install via `pip`, and are absent from the `pyproject.toml`'s requirements. This includes:
- FirstLight SDK to take images with the CRED2 [Installation Instructions here](https://andor.oxinst.com/downloads/uploads/first-light-sdk-user-manual.pdf)
- `NKT_laser_control`, written by William Melby (former UCSB undergrad now UA Ph.D. student) to control the SuperK laser

`derpy`'s data reduction routines are also dependent on `katsu`, which is included in the requirements and installed with `derpy`.

# Installation
`derpy` can be built from source using the following

```bash
# optional, created new conda environment
# where the name is your_env_name, and 3.X is your python version
conda create -n your_env_name python==3.X
conda activate your_env_name

git clone https://github.com/UCSB-Exoplanet-Polarimetry-Lab/derp_control
cd derp_control
pip install -e .
```

This installs `derpy` in edit mode, so any changes made to the files after installation are seen by your python path.