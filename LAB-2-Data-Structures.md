
# Lab 2: Data Structures in MicroPython

## Objective
The objective of this lab is to introduce data structures in MicroPython and apply them to control the Cute Bot. You will learn how to use lists and dictionaries to manage data and interact with the micro:bit.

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

### Step 1: Using Lists
Lists are used to store multiple items in a single variable. Let's start by creating and using a list.

```python
from microbit import *

# Define a list of LED patterns
patterns = [
    '00900:'    '09090:'    '90009:'    '09090:'    '00900',

    '90009:'    '09090:'    '00900:'    '09090:'    '90009'
]

# Display the patterns in a loop
for pattern in patterns:
    display.show(Image(pattern))
    sleep(1000)
```

### Step 2: Using Dictionaries
Dictionaries are used to store data values in key:value pairs. Let's create and use a dictionary.

```python
# Define a dictionary for LED images
images = {
    'heart': Image.HEART,
    'happy': Image.HAPPY,
    'sad': Image.SAD
}

# Display the images based on dictionary keys
for key in images:
    display.show(images[key])
    sleep(1000)
```

### Complete Code
Combine the steps above into a single script:

```python
from microbit import *

# Define a list of LED patterns
patterns = [
    '00900:'    '09090:'    '90009:'    '09090:'    '00900',

    '90009:'    '09090:'    '00900:'    '09090:'    '90009'
]

# Display the patterns in a loop
for pattern in patterns:
    display.show(Image(pattern))
    sleep(1000)

# Define a dictionary for LED images
images = {
    'heart': Image.HEART,
    'happy': Image.HAPPY,
    'sad': Image.SAD
}

# Display the images based on dictionary keys
for key in images:
    display.show(images[key])
    sleep(1000)
```

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, you will see different LED patterns and images displayed on the micro:bit's LED matrix.

## Conclusion
This lab introduces you to basic data structures in MicroPython and how they can be used to control the Cute Bot's micro:bit. You have learned to use lists and dictionaries to manage and display data using the micro:bit's LED matrix.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
