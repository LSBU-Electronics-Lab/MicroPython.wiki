
# Control Flow in MicroPython

## Objective
The objective of this lab is to introduce control flow structures in MicroPython and apply them to control the Cute Bot. You will learn how to use loops and conditional statements to create interactive behaviors.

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

### Step 1: Using Conditional Statements
Conditional statements allow you to execute code based on certain conditions. Let's use an if-else statement.

### Button A and Button B

![microbit-button-a-b-labelspng](https://github.com/LSBU-Electronics-Lab/MicroPython/assets/126675512/36fa331c-c52a-4854-a870-5c19f6137eb6)

```python
from microbit import *

# Display a happy face if button A is pressed
if button_a.is_pressed():
    display.show(Image.HAPPY)
else:
    display.show(Image.SAD)
```

### Step 2: Using Loops
Loops allow you to execute a block of code multiple times. Let's use a while loop and a for loop.

```python
# Use a while loop to continuously check the state of button A
while not button_a.is_pressed():
    display.show(Image.SAD)

# Use a for loop to display an animation
for i in range(5):
    display.show(Image.HEART)
    sleep(500)
    display.show(Image.HEART_SMALL)
    sleep(500)
```

### Complete Code
Combine the steps above into a single script:

```python
from microbit import *

# Display a happy face if button A is pressed
if button_a.is_pressed():
    display.show(Image.HAPPY)
else:
    display.show(Image.SAD)

# Use a while loop to continuously check the state of button A
while not button_a.is_pressed():
    display.show(Image.SAD)

# Use a for loop to display an animation
for i in range(5):
    display.show(Image.HEART)
    sleep(500)
    display.show(Image.HEART_SMALL)
    sleep(500)
```

### Running the Code
1. Copy the complete code into your PyCharm editor.
2. Save the file with a `.py` extension.
3. Flash the code onto your micro:bit.
   - Use the PyCharm MicroPython plugin to upload the code to the micro:bit.

When the code runs, the micro:bit will display a happy or sad face based on the state of button A, continuously check the state of button A using a while loop, and display an animation using a for loop.

## Conclusion
This lab introduces you to control flow structures in MicroPython and how they can be used to control the Cute Bot's micro:bit. You have learned to use conditional statements and loops to create interactive behaviors.

For more detailed tutorials and further labs, you can refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
