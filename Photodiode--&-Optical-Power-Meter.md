By adding a photodiode and optical power meter to the DRRP, we can control for random fluctuations in laser power by having a separate method for measuring the power output. This page will walk through the configuration, on-bench setup, coding implementation, and data reduction for the photodiode and power meter. 

# Configuring the Power Meter

In this system, the photodiode collects information about laser power output, while the power meter is responsible for communicating with the computer. This section will walk through getting the power meter to communicate with python (so that power measurements are easy to integrate into derpy data reduction). 

1. **Download the [Thorlabs Power Meter Control](https://www.thorlabs.com/thorproduct.cfm?partnumber=PM100D) software**: Once the software and drivers are installed, connect the power meter to your computer via usb port. The device should now be discoverable in the Thorlabs software. You can verify that the power meter screen displays the same number as the software. The software is capable of recording and exporting readouts if you would like to use it for calibrations. 

2. **Install Pylablib & Download NI-VISA Drivers**: To enable pythonic control, we will use the [PyLabLib](https://pylablib.readthedocs.io/en/stable/install.html) package which connects to the power meter via Visa. Download the [National Instruments VISA](https://www.ni.com/en/support/downloads/drivers/download.ni-visa.html#570633) software/drivers. Your power meter has a single VISA string intrinsic to the device; this string will not change if you connect the power meter to a different computer. 

3. **Switch your Power Meter's Drivers to NI-VISA**: This will be done in the Thorlabs software. First, connect your device to the Thorlabs software. On the top of the page, find the **Help** tab. Next, select **Tools** with the gear icon on the left side of the screen. Under **External**, open the **Driver Switcher**. You will need to **Restart as Admin**. Finally, use the **Switch all to PM100D** button to begin using the VISA drivers. These are the drivers we will use to communicate with python. You can check if you are using the VISA or Thorlabs drivers by attempting to connect to the power meter in the Thorlabs software. As long as your device is plugged in, it will be discovered by the software. If you are currently using the Thorlabs drivers, you will be able to connect to and communicate with your device with the Thorlabs software. If you are using the NI-VISA drivers, the Thorlabs software will recognize the device, but will not be able to connect to it. You can switch the drivers back at any time using the **Driver Switcher** so long as your power meter is connected to your computer.  

4. **Find your Device's VISA String**: This can be done using the pyvisa package. A simple script like the one below can return the VISA string. I recommend connecting your power meter to a laptop or some other device not already connected to devices with their own VISA strings. This way, the script will only return the power meter VISA string.
<img width="411" height="164" alt="image" src="https://github.com/user-attachments/assets/5e000243-f9c4-48af-bc64-7efc8f5d9ccb" />

5. **Check for Python Control via 'photodiode_class.py'**: Open the 'photodiode_class.py' file and change the VISA string; the one currently there is for our power meter (recall these VISAs are device specific). This file contains a class called OPM (Optical Power Monitor). With the correct VISA pasted, you should be able to initiate an instance of this class. Most of the methods for OPM are currently under construction; derpy currently only uses the _get_reading()_ function.

Your Photodiode and Optical Power Meter are now ready for use on bench!

The derpy package takes power measurements as images are taken. Functions in _camera.py_ take the OPM as an optional argument. If an OPM is provided, the 'take_images' style functions in _camera.py_ will return the list of power measurements (currently there is only support for one measurement taken during each exposure) and also add it as a header to the saved .fits file if the user defines a save path. 

# On-Bench Setup

Our DRRP feeds light to the photodiode via a 70/30 beam splitter. We place the beam splitter directly after the collimator, making the path from laser source to photodiode as short as possible. Our data reduction pipeline is agnostic to the percentage of light handed to the photodiode, so any non-polarizing beam splitter will work. Before building your DRRP, consider that the photodiode and power meter need to be able to connect to your computer via usb. Otherwise, there are no restrictions on where you house the power meter. 


