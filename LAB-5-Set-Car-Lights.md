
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

### Step 1: Control Micro:bit LEDs
Let's start by controlling the LEDs on the micro:bit.

```python
from microbit import *

# Turn on an LED at position (0, 0)
display.set_pixel(0, 0, 9)
sleep(1000)

# Turn off the LED
display.set_pixel(0, 0, 0)
sleep(1000)

# Display a pattern
pattern = Image("90009:"
                "09090:"
                "00900:"
                "09090:"
                "90009")
display.show(pattern)
sleep(2000)
```

### Step 2: Control Cute Bot LEDs
Next, let's control the LEDs on the Cute Bot.

```python
from microbit import *

# Define a function to set the headlights
def set_headlights(left, right):
    pin0.write_analog(left)
    pin1.write_analog(right)

# Turn on both headlights
set_headlights(1023, 1023)
sleep(2000)

# Turn off both headlights
set_headlights(0, 0)
sleep(2000)

# Blink headlights
for _ in range(5):
    set_headlights(1023, 1023)
    sleep(500)
    set_headlights(0, 0)
    sleep(500)
```

### Complete Code
Combine the steps above into a single script:

```python
from microbit import *

# Turn on an LED at position (0, 0)
display.set_pixel(0, 0, 9)
sleep(1000)

# Turn off the LED
display.set_pixel(0, 0, 0)
sleep(1000)

# Display a pattern
pattern = Image("90009:"
                "09090:"
                "00900:"
                "09090:"
                "90009")
display.show(pattern)
sleep(2000)

# Define a function to set the headlights
def set_headlights(left, right):
    pin0.write_analog(left)
    pin1.write_analog(right)

# Turn on both headlights
set_headlights(1023, 1023)
sleep(2000)

# Turn off both headlights
set_headlights(0, 0)
sleep(2000)

# Blink headlights
for _ in range(5):
    set_headlights(1023, 1023)
    sleep(500)
    set_headlights(0, 0)
    sleep(500)
```

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, the micro:bit will control the LEDs on the micro:bit itself and the Cute Bot's headlights.

## Conclusion
This lab introduces you to controlling LEDs in MicroPython and how they can be used to control the Cute Bot's micro:bit and headlights.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
