For those who wish to use `derpy` data reduction routines but opt out of using the machine control and `Experiment` class, we've added support for constructing your own dataset that can be processed using `derpy` to return a calibrated Mueller matrix measurement.

In this how-to, we show how to construct a Mueller Input Package (MIP) using `astropy.fits` files and run them through `derpy`'s calibration and data reduction routines. The MIP requires 2 `.fits` files, with the option of including a third for dark subtraction. 

# The File Structure
A single experiment file has the following structure
- `fits.PrimaryHDU`
    - `"PSA_IMAGES"`: a `fits.ImageHDU` datacube where the first axis is the number of measurements, and the final two axes are the spatial dimensions. These are the measurements of observed power.
    - `"PSG_COMMAND_ANGLES"`: a `fits.ImageHDU` numpy array of angles the PSG was told to rotate in degrees
    - `"PSA_COMMAND_ANGLES"`: a `fits.ImageHDU` numpy array of angles the PSG was told to rotate in degrees
    - `"PSG_STEP"`: The angular step of the PSG in degrees, `np.float`
    - `"PSA_STEP"`: The angular step of the PSA in degrees, `np.float`

An example of constructing the experiment file in Python is shown below
```python
from astropy.io import fits

# Primary HDU has experiment meta-data
hdu = fits.PrimaryHDU()
hdu.header["PSG_STEP"] = 3.6 # degrees
hdu.header["PSA_STEP"] = 9.0 # degrees

# The observed powers
psa_images_hdu = fits.ImageHDU(data=power_observed_datacube, name="PSA_IMAGES")

# Angles rotated
psg_angles_hdu = fits.ImageHDU(data=psg_angles, name="PSG_COMMAND_ANGLES")
psa_angles_hdu = fits.ImageHDU(data=psa_angles, name="PSA_COMMAND_ANGLES")

hdul = fits.HDUList([hdu, psa_images_hdu, psg_angles_hdu, psa_angles_hdu])
hdul.writeto("sample_experiment.fits")
```

# The Calibration File
`derpy`'s calibration step operates by fitting a Mueller matrix model to the power observed from a blank air measurement. 