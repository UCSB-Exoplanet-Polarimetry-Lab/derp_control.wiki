By adding a photodiode and optical power meter to the DRRP, we can control for random fluctuations in laser power by having a separate method for measuring the power output. This page will walk through the configuration, on-bench setup, coding implementation, and data reduction for the photodiode and power meter. 

# Configuring the Power Meter

In this system, the photodiode collects information about laser power output, while the power meter is responsible for communicating with the computer. This section will walk through getting the power meter to communicate with python (so that power measurements are easy to integrate into derpy data reduction). 

1. **Download the [Thorlabs Power Meter Control](https://www.thorlabs.com/thorproduct.cfm?partnumber=PM100D) software**: Once the software and drivers are installed, connect the power meter to your computer via usb port. The device should now be discoverable in the Thorlabs software. You can verify that the power meter screen displays the same number as the software. The software is capable of recording and exporting readouts if you would like to use it for calibrations. 

2. **Install Pylablib & Download NI-VISA Drivers**: To enable pythonic control, we will use the [PyLabLib](https://pylablib.readthedocs.io/en/stable/install.html) package which connects to the power meter via Visa. Download the [National Instruments VISA](https://www.ni.com/en/support/downloads/drivers/download.ni-visa.html#570633) software/drivers. Your power meter has a single VISA string intrinsic to the device; this string will not change if you connect the power meter to a different computer. 

3. **Switch your Power Meter's Drivers to NI-VISA**: This will be done in the Thorlabs software. First, connect your device to the Thorlabs software. On the top of the page, find the **Help** tab. Next, select **Tools** with the gear icon on the left side of the screen. Under **External**, open the **Driver Switcher**. You will need to **Restart as Admin**. 

4. **Find your Device's VISA String**: This can be done using the pyvisa package. A simple script like the one below can return the VISA string. I recommend connecting your power meter to a laptop or some other device not already connected to devices with their own VISA strings. This way, the script will only return the power meter VISA string.
<img width="411" height="164" alt="image" src="https://github.com/user-attachments/assets/5e000243-f9c4-48af-bc64-7efc8f5d9ccb" />

5. **Check for Python Control via 'photodiode_class.py'**: 