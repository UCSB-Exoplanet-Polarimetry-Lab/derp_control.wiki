Derpy supports the following cameras:
- CRED2
- ZWO-ASI585MC/MM Pro

cameras are added as needed for investigations. Our work thus far has only necessitated the CRED2.


# Connecting to a camera
To connect to the camera, begin by connecting the CRED2 to the power supply. Next, we initialize the camera object by running the following block of code:

```python
import derpy

TARGET_TEMPERATURE = -40 # celsius
FPS                = 10 # frames per second
INTEGRATION_TIME   = 10 # miliseconds
TEMP_TOLERANCE     = 0.5 # celsius, drives camera to be within TARGET_TEMPERATURE +/- TEMP_TOLERANCE
CONVERSION_GAIN    = "low"

cam = derpy.CRED2(set_temperature=TARGET_TEMPERATURE,
                  fps=FPS,
                  tint=INTEGRATION_TIME,
                  temp_tolerance=TEMP_TOLERANCE,
                  conversion_gain=CONVERSION_GAIN)
```

This will initialize the camera's cooling loop, for which it will print the temperature status to the standard output

```bash
Updating...
Sensor Temperature: -39.99C
Motherboard Temperature: 38.0C
Frontend Temperature: 42.0C
Powerboard Temperature: 44.75C
Peltier Temperature: 14.11C
Heatsink Temperature: 40.16C
```

If you desire to observe the temperature change as a function of iterations, run the following:

```python
plt.figure()
plt.plot(cam.temperature_change, marker='o')
plt.ylabel('Temperature, Celsius')
plt.xlabel('Iteration')
plt.show()

```

For the ZWO, we connect and initialize the camera similarly, except that we specify the `camera_index`, `conversion_gain`, and `bit_depth` parameters.

```python
import derpy

TARGET_TEMPERATURE = -40     # celcius
FPS                = 10     # frames per second
INTEGRATION_TIME   = 10       # milliseconds
TEMP_TOLERANCE     = 0.5     # celius
CONVERSION_GAIN    = 0     
BIT_DEPTH          = 16      # 8 or 16 bit

cam = derpy.ZWOASI(
    camera_index=0,
    fps=FPS,
    tint=INTEGRATION_TIME,
    conversion_gain=CONVERSION_GAIN,
    set_temperature=TARGET_TEMPERATURE,
    temp_tolerance=TEMP_TOLERANCE,
    bit_depth=BIT_DEPTH
)
```

# Taking images
To take images, we have a variety of methods accessible through the `CRED2` and `ZWOASI` objects. The primary interface is through `take_many_images()`, as shown in the example below

```python
image_cube = cam.take_many_images(num_images=10,
                                  save_path=None,
                                  verbose=False)
```

This example returns a cube of images of shape [`num_images`, `single_image.shape[0]`, `single_image.shape[1]`]. We also support the following methods that call `take_many_images` and perform an operation on them. These accept the same arguments as `take_many_images`.
- `take_median_image` : Take a cube of data and compute the median across the `num_images` axis
- `take_mean_image` : Take a cube of data and compute the meanacross the `num_images` axis
- `take_std_image` : Take a cube of data and compute the standard deviation across the `num_images` axis
- `take_image` : Take a single image

# Integration time and Frame rate
The First Light SDK resets the integration time whenever the frame rate is adjusted, such that the integration time is maximized given the desired frame rate. In other words, when the following is run

```python
cam.fps = 10
```

This sets the `cam.tint` to `1 / cam.fps`. If you wish to maintain your integration time, but change your frame rate, consider using the following:

```python
integration_time = cam.tint
cam.fps = 10
cam.tint = integration_time
```

# Closing the Camera Connection

An important step in using the camera is closing the connection (so that it doesn't get in a stuck state), so at the conclusion of every experiment, please run

```python
cam.close()
```

This will also stop the cooling - causing the sensor to warm up again. 

# Troubleshooting
If you see an error - it is possible that the camera is in a stuck state. First - re-start your python kernel (if running in an IPython notebook) and try re-connecting. If this does not work, ensure that no other software is connected to the camera. If this does not work, power cycle the camera.
