
# Lab 4: Functions in MicroPython

## Objective
The objective of this lab is to introduce functions in MicroPython and apply them to control the Cute Bot. You will learn how to define and call functions to organize and reuse code.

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

### Step 1: Define a Function
Functions allow you to group code into reusable blocks. Let's define a simple function.

```python
from microbit import *

# Define a function to display an image
def display_image(image):
    display.show(image)
    sleep(1000)

# Call the function with different images
display_image(Image.HEART)
display_image(Image.HAPPY)
display_image(Image.SAD)
```

### Step 2: Use Functions to Simplify Code
Functions can help you avoid repeating code. Let's use a function to handle button presses.

```python
# Define a function to check button presses and display an image
def check_buttons():
    if button_a.is_pressed():
        display.show(Image.HAPPY)
    elif button_b.is_pressed():
        display.show(Image.SAD)
    else:
        display.show(Image.ASLEEP)

# Continuously check button presses
while True:
    check_buttons()
    sleep(100)
```

### Complete Code
Combine the steps above into a single script:

```python
from microbit import *

# Define a function to display an image
def display_image(image):
    display.show(image)
    sleep(1000)

# Call the function with different images
display_image(Image.HEART)
display_image(Image.HAPPY)
display_image(Image.SAD)

# Define a function to check button presses and display an image
def check_buttons():
    if button_a.is_pressed():
        display.show(Image.HAPPY)
    elif button_b.is_pressed():
        display.show(Image.SAD)
    else:
        display.show(Image.ASLEEP)

# Continuously check button presses
while True:
    check_buttons()
    sleep(100)
```

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, the micro:bit will display different images based on function calls and check button presses using a function.

## Conclusion
This lab introduces you to functions in MicroPython and how they can be used to control the Cute Bot's micro:bit. You have learned to define and call functions to organize and reuse code.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
