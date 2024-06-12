
# Controlling NeoPixel Lights in MicroPython

## Objective
The objective of this lab is to learn how to control NeoPixel lights on the Cute Bot using MicroPython. You will learn how to set different colors for the left and right NeoPixel lights.

## Components Needed
- Cute Bot
- micro:bit
- NeoPixel lights
- MicroUSB cable

## Setup
1. Connect your micro:bit to your computer using the MicroUSB cable.
2. Open PyCharm.
3. Install the MicroPython plugin in PyCharm if not already installed.
   - Go to `File` > `Settings` (or `PyCharm` > `Preferences` on macOS).
   - Search for "MicroPython" and click `Install`.
   - Restart PyCharm to activate the plugin.
4. Configure PyCharm to use the micro:bit:
   - Go to `File` > `Settings` (or `PyCharm` > `Preferences` on macOS).
   - Navigate to `Languages & Frameworks` > `MicroPython`.
   - Select `BBC micro:bit` as the device.
   - Set the path to the MicroPython interpreter. This will usually be a path to the Python executable installed on your system.

## Code Explanation

### Complete Code
Here is the complete code with comments:

```python
from microbit import *
import neopixel
import random

# Define the NeoPixel object for the bottom lights
bottomLights = neopixel.NeoPixel(pin15, 2)

# Constants for the left and right NeoPixel lights
left_Nlight = 0
right_Nlight = 1

def neo_lights(left, right, LR, LG, LB, RR, RG, RB):
    """
    Set the color of the left and right NeoPixel lights.

    :param left: Index for the left NeoPixel light
    :param right: Index for the right NeoPixel light
    :param LR: Red intensity for the left light (0-255)
    :param LG: Green intensity for the left light (0-255)
    :param LB: Blue intensity for the left light (0-255)
    :param RR: Red intensity for the right light (0-255)
    :param RG: Green intensity for the right light (0-255)
    :param RB: Blue intensity for the right light (0-255)
    """
    bottomLights[left] = (LR, LG, LB)
    bottomLights[right] = (RR, RG, RB)
    bottomLights.show()

# Set the left light to red and the right light to green
neo_lights(left_Nlight, right_Nlight, 255, 0, 0, 0, 255, 0)
```

### Code Explanation
- **Imports**: The code starts by importing the necessary modules (`microbit`, `neopixel`, `random`).
- **NeoPixel Object**: Defines the NeoPixel object for the bottom lights, specifying the pin and the number of lights.
- **Constants for Lights**: Sets constants for the left and right NeoPixel lights.
- **neo_lights Function**: This function sets the color of the left and right NeoPixel lights.
  - **Parameters**: Takes parameters for the left and right light indices and their respective RGB color values.
  - **Setting Colors**: Sets the colors of the specified lights and updates the display.
- **Main Function Call**: Sets the left light to red and the right light to green.

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, it will set the left NeoPixel light to red and the right NeoPixel light to green.

## Conclusion
This lab introduces you to controlling NeoPixel lights in MicroPython and how they can be used to enhance the Cute Bot's visual effects. You learned how to set different colors for the left and right NeoPixel lights.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython/tree/master).
