
# Lab 6: Using the Distance Sensor in MicroPython

## Objective
The objective of this lab is to use the distance sensor on the Cute Bot with MicroPython. You will learn how to measure distance and use it to control the robot's behavior.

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
import utime
import time

# Define the pins for the trigger and echo of the ultrasonic sensor
trigger_pin = pin8
echo_pin = pin12
echo_timeout_us = 5
distance_cm = 100

def get_distance():
    pulse_time = 0
    trigger_pin.write_digital(1)
    utime.sleep_us(10)
    trigger_pin.write_digital(0)

    # Wait until the echo pin is high
    while echo_pin.read_digital() == 0:
        pass

    if echo_pin.read_digital() == 1:
        start = utime.ticks_us()
        while echo_pin.read_digital() == 1:
            pass
        finish = utime.ticks_us()
        pulse_time = finish - start

    # To calculate the distance we get the pulse_time and divide it by 2
    # the sound speed on air (343.2 m/s), that It's equivalent to
    # 0.034320 cm/us
    distance = pulse_time * 0.034 / 2
    return round(distance)

while True:
    distance_cm = get_distance()
    sleep(100)
    print(distance_cm)
```

### Code Explanation
- **Imports**: The code starts by importing the necessary modules (`microbit`, `utime`, `time`).
- **Pin Definitions**: Defines the pins used for the trigger (`trigger_pin`) and echo (`echo_pin`) of the ultrasonic sensor.
- **get_distance Function**: This function sends an ultrasonic pulse and measures the time it takes for the echo to return.
  - **Trigger Pulse**: Sets the trigger pin high for 10 microseconds to send the pulse.
  - **Echo Measurement**: Waits for the echo pin to go high, then measures the duration it stays high (pulse time).
  - **Distance Calculation**: Calculates the distance based on the pulse time. The speed of sound in air is 343.2 m/s, which is approximately 0.034320 cm/us. The pulse time is divided by 2 because the sound wave travels to the obstacle and back.
- **Main Loop**: Continuously calls the `get_distance` function to measure the distance and prints it.

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, it will measure the distance using the ultrasonic sensor and print the distance in centimeters.

### How the Ultrasonic Sensor Measures Distance
The ultrasonic sensor works by sending a high-frequency sound pulse through the trigger pin. This pulse travels through the air and reflects off an obstacle. The echo pin detects the reflected pulse. The time taken for the pulse to travel to the obstacle and back is measured. This time is then used to calculate the distance, considering the speed of sound in air (approximately 343.2 meters per second or 0.034320 cm per microsecond). The time is divided by 2 because the pulse travels to the obstacle and back.

## Conclusion
This lab introduces you to using the distance sensor in MicroPython and how it can be used to measure distances with the Cute Bot's micro:bit. You learned how to calculate distance based on the pulse time of an ultrasonic signal.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython/tree/master).
