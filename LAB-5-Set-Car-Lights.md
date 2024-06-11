
# Lab 5: Setting Car Lights in MicroPython

## Objective
The objective of this lab is to control the lights of the Cute Bot using MicroPython. You will learn how to set the LED lights on the micro:bit and the Cute Bot.

## Components Needed
- Cute Bot
- micro:bit
- MicroUSB cable

## Setup
1. Connect your micro:bit to your computer using the MicroUSB cable.
2. Open PyCharm.
3. Install the MicroPython plugin in PyCharm if not already installed.
   - Go to `File` > `Settings` > `Plugins`.
   - Search for "MicroPython" and install the plugin.
4. Configure PyCharm to use the micro:bit:
   - Go to `File` > `Settings` > `Languages & Frameworks` > `MicroPython`.
   - Set the path to the MicroPython interpreter.
   - Select `BBC micro:bit` as the device.

## Code Explanation

### Complete Code
Here is the complete code with comments:

```python
from microbit import *

car_address = 0x010  # I2C address for the car
left_light = 0x04  # Constant for the left light
right_light = 0x08  # Constant for the right light

def set_car_lights(light, R, G, B):
    """
    Set the color of the car lights.

    :param light: left_light=0x04, right_light=0x08
    :param R: Red intensity (0-255)
    :param G: Green intensity (0-255)
    :param B: Blue intensity (0-255)
    """
    if R > 255 or G > 255 or B > 255:  # Ensure RGB values are within valid range
        raise ValueError  # Raise a ValueError if any value is out of range

    # Write the light and RGB values to the car via I2C
    i2c.write(car_address, bytearray([light, R, G, B]))

try:
    # Attempt to set the left light color with an invalid value to trigger an error
    set_car_lights(left_light, 300, 3, 3)
    # Attempt to set the right light color with valid values
    set_car_lights(right_light, 0, 255, 0)
except ValueError:
    print("There was an error")  # Print an error message if a ValueError is raised
```

### Code Explanation
- **Imports**: The code starts by importing the necessary `microbit` module.
- **Address and Light Definitions**: It defines the I2C address for the car (`car_address`) and constants for the left (`left_light`) and right (`right_light`) lights.
- **set_car_lights Function**: This function sets the color of the specified car light. It takes parameters for the light (left or right) and the RGB color values. The function raises a `ValueError` if any color value exceeds 255.
- **try-except Block**: In the `try` block, the function attempts to set the left light with an invalid value (`300` for red), which will trigger the `ValueError`. It then attempts to set the right light with valid values. The `except` block catches the `ValueError` and prints an error message.

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, it will attempt to set the colors of the car lights, and handle any errors that occur due to invalid values.

## Conclusion
This lab introduces you to controlling LEDs in MicroPython and how they can be used to control the Cute Bot's micro:bit LEDs. You learned how to set the color of the car lights and handle potential errors.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython/tree/master).
