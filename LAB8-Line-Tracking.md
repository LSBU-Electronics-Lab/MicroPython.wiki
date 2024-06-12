# Writing the content for Lab 8 to a markdown file

lab8_content = """
# Lab 8: Line Tracking in MicroPython

## Objective
The objective of this lab is to use the line tracking sensors on the Cute Bot with MicroPython. You will learn how to read sensor values and use them to control the robot's movement.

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
pinL = pin13  # Left line tracking sensor
pinR = pin14  # Right line tracking sensor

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
    i2c.write(car_address, bytearray([0x01, left_direction, left_wheel_speed, 0]))
    i2c.write(car_address, bytearray([0x02, right_direction, right_wheel_speed, 0]))

def get_tracking():
    """
    Get the status of the line tracking sensors.

    :return: A code representing the sensor status
    """
    left = pinL.read_digital()
    right = pinR.read_digital()
    if left == 1 and right == 1:
        return 0
    elif left == 0 and right == 1:
        return 10
    elif left == 1 and right == 0:
        return 1
    elif left == 0 and right == 0:
        return 11
    else:
        print("Unknown ERROR")

while True:
    i = get_tracking()
    if i == 10:
        motors_speed(10, 50)  # Turn right
    if i == 1:
        motors_speed(50, 10)  # Turn left
    if i == 11:
        motors_speed(25, 25)  # Move forward

```
### Code Explanation
- **Imports**: The code starts by importing the necessary `microbit` module.
- **I2C Address and Pin Definitions**: Defines the I2C address for the car (`car_address`) and the pins for the left (`pinL`) and right (`pinR`) line tracking sensors.
- **motors_speed Function**: This function sets the speed and direction of the car's motors.
  - **Direction Determination**: Determines the direction of each wheel based on the sign of the speed value.
  - **Speed Adjustment**: Ensures the speed value is positive.
  - **I2C Communication**: Sends the speed and direction values to the car via I2C.
- **get_tracking Function**: This function reads the values from the line tracking sensors and returns a code representing their status.
  - **Sensor Reading**: Reads the digital values from the left and right sensors.
  - **Status Codes**: Returns a code based on the sensor readings:
    - `0`: Both sensors detect the line.
    - `10`: Only the left sensor detects the line.
    - `1`: Only the right sensor detects the line.
    - `11`: Neither sensor detects the line.
- **Main Loop**: Continuously calls the `get_tracking` function and adjusts the motor speeds based on the sensor status.

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.
4. When the code runs, it will read the line tracking sensor values and control the motors to follow a line.

### Conclusion
This lab introduces you to using the line tracking sensors in MicroPython and how they can be used to control the Cute Bot's movement. You learned how to read sensor values and use them to adjust the motor speeds for line following.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython/tree/master).
