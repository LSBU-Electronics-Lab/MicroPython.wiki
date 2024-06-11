
# Lab 1: Introduction to Variables in MicroPython

## Objective
The objective of this lab is to introduce basic variable usage in MicroPython and apply it to control the Cute Bot. You will learn how to define variables, use them in operations, and display their values on the micro:bit's LED matrix.

## Components Needed
- Cute Bot
- micro:bit
- MicroUSB cable

## Setup
1. Connect your micro:bit to your computer using the MicroUSB cable.
2. Open PyCharm.
3. Install the MicroPython plugin in PyCharm.
   - Go to `File` > `Settings` > `Plugins`.
   - Search for "MicroPython" and install the plugin.
4. Configure PyCharm to use the micro:bit:
   - Go to `File` > `Settings` > `Languages & Frameworks` > `MicroPython`.
   - Set the path to the MicroPython interpreter.
   - Select `BBC micro:bit` as the device.

## Code Explanation

### Step 1: Define Variables
In MicroPython, variables are used to store data that can be used later in the program. Let's start by defining a few basic variables.

```python
from microbit import *

# Define a float variable
fl = 1.8

# Convert float to string
strfl = str(fl)

# Define a string variable for LED display
ledson = '00300:'\
         '03630:'\
         '36963:'\
         '03630:'\
         '00300'
```

### Step 2: Display Variable Values
Use the defined variables to control the LED matrix on the micro:bit.

```python
# Display the custom LED pattern
display.show(Image(ledson))

# Pause for 2 seconds
sleep(2000)

# Display a happy face
display.show(Image.HAPPY)

# Scroll the float value
display.scroll(strfl)
```

### Step 3: Print to Serial Monitor
Print a message to the serial monitor, which can be useful for debugging.

```python
print("Hello world")
```

### Complete Code
Combine the steps above into a single script:

```python
from microbit import *

# Define a float variable
fl = 1.8

# Convert float to string
strfl = str(fl)

# Define a string variable for LED display
ledson = '00300:'\
         '03630:'\
         '36963:'\
         '03630:'\
         '00300'

# Display the custom LED pattern
display.show(Image(ledson))

# Pause for 2 seconds
sleep(2000)

# Display a happy face
display.show(Image.HAPPY)

# Scroll the float value
display.scroll(strfl)

# Print to serial monitor
print("Hello world")
```

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, you will see the custom LED pattern followed by a happy face, and the float value scrolling across the LED matrix. The message "Hello world" will be printed to the serial monitor.

## Conclusion
This lab introduces you to the basics of variables in MicroPython and how they can be used to control the Cute Bot's micro:bit. You have learned to define variables, convert data types, and display variable values using the micro:bit's LED matrix and serial monitor.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
