
# Lab 7: Controlling Motors in MicroPython

## Objective
The objective of this lab is to control the motors of the Cute Bot using MicroPython. You will learn how to set the speed and direction of the motors.

## Components Needed
- Cute Bot
- micro:bit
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

car_address = 0x010  # I2C address for the car

def motors_speed(left_wheel_speed, right_wheel_speed):
    """
    Set the speed and direction of the car's motors.

    :param left_wheel_speed: Speed for the left wheel (-100 to 100)
    :param right_wheel_speed: Speed for the right wheel (-100 to 100)
    """
    # Determine the direction for each wheel
    left_direction = 0x02 if left_wheel_speed > 0 else 0x01
    right_direction = 0x02 if right_wheel_speed > 0 else 0x01

    # Ensure the speed is positive
    left_wheel_speed = abs(left_wheel_speed)
    right_wheel_speed = abs(right_wheel_speed)

    # Send the speed and direction to the car via I2C
    i2c.write(car_address, bytearray([0x02, left_direction, left_wheel_speed, 0]))
    i2c.write(car_address, bytearray([0x01, right_direction, right_wheel_speed, 0]))

# Set the speed of both motors to 25
motors_speed(25, 25)
```

### Code Explanation
- **Imports**: The code starts by importing the necessary `microbit` module.
- **I2C Address Definition**: Defines the I2C address for the car (`car_address`).
- **motors_speed Function**: This function sets the speed and direction of the car's motors.
  - **Direction Determination**: Determines the direction of each wheel based on the sign of the speed value.
  - **Speed Adjustment**: Ensures the speed value is positive.
  - **I2C Communication**: Sends the speed and direction values to the car via I2C.
- **Main Function Call**: Sets the speed of both motors to 25.

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, it will set the speed of both motors to 25, causing the Cute Bot to move forward.

## Conclusion
This lab introduces you to controlling motors in MicroPython and how they can be used to control the Cute Bot's movement. You learned how to set the speed and direction of the motors using I2C communication.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython/tree/master).
