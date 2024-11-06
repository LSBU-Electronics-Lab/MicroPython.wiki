# Introduction to MicroPython Labs with Micro:bit

Welcome to the MicroPython labs for the micro:bit! These labs are designed to help you learn how to program the micro:bit using MicroPython. Each lab covers different aspects of programming and hardware control, such as using sensors, controlling LEDs, and more. By the end of these labs, you'll have a solid understanding of how to write and run MicroPython code on the micro:bit.

# CAUTION

Be aware of the following instructions before connecting the robot to the USB cable:

## Stand

![20240321_125413 (2)](https://github.com/LSBU-Electronics-Lab/MicroPython/assets/126675512/c96c2b47-0436-4730-9f9c-deb3e790f9ef)

First, use the stand provided to prevent the robot from running off the table. Sometimes, motor code could be uploaded, and the robot might run off the table and fall to the floor.

## Ultrasonic Sensor

![cutebot_01_02 (1)](https://github.com/LSBU-Electronics-Lab/MicroPython/assets/126675512/6a8bab9c-e5e9-4f76-af98-d831cacc56ac)


Ensure that you connect the ultrasonic sensor to the correct slot labeled `SR04` instead of the one labeled `I2C`. The ultrasonic sensor chip can overheat if connected incorrectly, posing a risk of damaging the sensor and causing a fire hazard.


## Installing PyCharm Community Edition and Setting Up Micro:bit V2

To get started with MicroPython on the micro:bit, we recommend using PyCharm Community Edition, a powerful Integrated Development Environment (IDE) that makes it easy to write and upload code to your micro:bit.

### Step-by-Step Installation Guide

1. **Download and Install PyCharm Community Edition**
   - Search on the Windows search bar for Pycharm, it might already be installed (Skip to step 2 if it is installed) 
   - Go to the [PyCharm download page](https://www.jetbrains.com/pycharm/download/other.html).
   - Choose the Community edition (which is free) and download it.
   - Run the installer and follow the on-screen instructions to install PyCharm.

2. **Create a New Project**
   - Go to `File` > `New Project`.
   - Choose a location for your project (Usually a good approach is to create a folder with your name on the desktop and select the location for your project)and click `Create`.

2. **Install MicroPython Plugin**
   - Open PyCharm after installation.
   - Go to `File` > `Settings` (or `PyCharm` > `Preferences` on macOS).
   - Navigate to `Plugins` in the sidebar.
   - Search for "MicroPython" and click `Install`.
   - Restart PyCharm to activate the plugin.

3. **Configure PyCharm for Micro:bit**
   - After restarting PyCharm, go to `File` > `Settings` (or `PyCharm` > `Preferences` on macOS).
   - Navigate to `Languages & Frameworks` > `MicroPython`.
   - Select `BBC micro:bit V2` as the device.
   - Select 'Auto-detect device path'

   ![image](https://github.com/user-attachments/assets/14458929-73fc-4de7-8f9b-6be64f6298f5)
   - Click OK and apply to close the settings window
   - On the code window there will be a blue message on the top right hand corner which suggest installing all the libraries for microbit.
   - Click on the blue messages to install libraries.

4. **Connect Your Micro:bit**
   - Connect your micro:bit to your computer using a MicroUSB cable.
   - Make sure the micro:bit is detected by your computer.

6. **Write and Upload Your First Script**
   - Right-click on the `main.py` file its should be created by default. If it is not there create a main.py file.
   - Write a simple script, such as:
     ```python
     from microbit import *

     while True:
         display.scroll("Hello, World!")
     ```
   - Save the file and click on the `Run` option on the toolbar menu at the top of the window and select `Run Flash` to upload the script to your micro:bit.
   - The orange light at the back of the Microbit will flash while uploading the program.
   - When the light stops flashing the upload will be complete. 

### Conclusion

Now you're all set to start experimenting with MicroPython on your micro:bit using PyCharm Community Edition! Follow the individual lab instructions to learn more about different functionalities and build exciting projects.

For more detailed tutorials and resources, refer to the [LSBU Electronics Lab GitHub repository](https://github.com/LSBU-Electronics-Lab/MicroPython).
