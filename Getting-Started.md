# _What is a Gizduino?_
![Gizduino](http://1.bp.blogspot.com/-39aaoMs3OSI/VjMOQZ8PjAI/AAAAAAAAABA/zS1uwnNfJH8/s1600/gizduino%2Bhistory.png)

GizDuino is a microcontroller board based on the ATmega328P and ATmega168P IC with a 16 MHz Crystal oscillator. It uses a USB Connector (mini Type B) to connect it to a computer and start programming! It also has a DC Jack for external power supply for those projects that needs that extra oomph. It is an open source computing platform based on simple input/output board and the use of standard programming language. Gizduino uses the same Arduino IDE for the Arduino/Genuino Boards.


## _A total newbie's guide to gizDuino!_
#### Contents:
1. **[[Arduino IDE and Drivers|Getting-Started#arduino-ide-and-drivers]]**
  2. [[Installation Guide|Getting-Started#installation-guide]]
    - [[Driver Installation|Getting-Started#driver-installation]]
    - [[How to Disable Driver Signature Enforcement|Getting-Started#how-to-disable-driver-signature-enforcement]]
        - [[On 64-bit Windows 8/ 8.1/ 10|Getting-Started#on-64-bit-windows-8-81-10]]
        - [[On 64-bit Windows 7|Getting-Started#on-64-bit-windows-7]]
  3. [[Manual Patching Guide|Getting-Started#manual-patching-guide]]
  4. [[Which Arduino IDE to use?|Getting-Started#which-arduino-ide-to-use]]
  5. **[[Uploading Sketches to your gizDuino|Getting-Started#uploading-your-sketches-to-your-gizduino]]**
  6. _Testing your gizDuino at home_

=========

## Arduino IDE and Drivers
**Download list:**
 - [USBasp](http://www.fischl.de/usbasp/usbasp-windriver.2011-05-28.zip) (_for gizDuino miniUSB_)
 - [Prolific USB Driver](http://www.prolific.com.tw/UserFiles/files/PL2303_Prolific_DriverInstaller_v1_12_0.zip) (_for everything else_)
 - **Arduino IDE:**
   - [Arduino 1.0.6](https://docs.google.com/uc?export=download&confirm=8OWd&id=0BxdLxDCD6HidVTFOX3hKUHVWYW8) (_Stable, Pre-patched_)
   - [Arduino 1.6.9](https://www.arduino.cc/download_handler.php?f=/arduino-1.6.9-windows.zip) (_Needs Patching_)
 - **e-Gizmo Patch Files:**
   - [Patch file for 1.0.6 and below](https://github.com/e-Gizmo/gizDuino-Patch-1.0.6/archive/master.zip)
   - [Patch file for 1.6.9](https://github.com/e-Gizmo/gizDuino-Patch-1.6.9/archive/master.zip)

## Installation Guide
#### Driver Installation
 1. Download the driver software using the [[links|Getting-Started#Arduino-IDE-and-Drivers]] above.
 2. Unzip or unrar the files and install.

If your Operating System (64-bit Windows 8, 8.1 and 10) has **Driver signature enforcement** enabled, disable it before installing.    
### How to Disable Driver Signature Enforcement
#### On 64-bit Windows 8/ 8.1/ 10:
 1. Press and hold the **Left Shift key** and click restart.  

  ![](http://i.imgur.com/Hjc5EZR.png?1)

 2. On boot, click on **Troubleshoot**.   

  ![](http://i.imgur.com/tMwxopO.png?1)

 3. Next, click on **Advanced Options**.

  ![](http://i.imgur.com/qF76jKl.png?2)

 4. Then, click on **Startup Settings**.

  ![](http://i.imgur.com/np4OXDA.png?1)

 5. Click on the **Restart** button and wait for reboot.

  ![](http://i.imgur.com/IIFqMWP.png?1)

 6. Press either **7** or **F7** to disable **Driver signature enforcement**
  
  ![](http://i.imgur.com/zEKknRE.png?1)

 7. Your PC will restart after step six, wait till startup and install your drivers as normal.

####On 64-bit Windows 7:

 1. Restart your PC and press the **F8** key repeatedly.

 2. Select the **Disable Driver Signature Enforcement** option in the **Advanced Boot Options** menu.

   ![](http://i.imgur.com/Bitj9G1.png?1)
 
 3. Wait till startup and install your drivers as normal.

## Manual Patching Guide
_Close all open Arduino applications when patching!_
 1. Unzip Compressed folder

    ![](http://i.imgur.com/3XeIbOo.png)

 2. Copy 'gizduino-' folder

    ![](http://i.imgur.com/nUuE9nR.png)

 3. Paste to Arduino folder>harware folder>(gizduino- folder)

    ![](http://i.imgur.com/zh6dquW.png)

 4. You can now open and use the Arduino IDE- Software with e-Gizmo microcontrollers! :smiley:

    ![](http://i.imgur.com/Vnar1M1.png)

## Which Arduino IDE to use?
![](http://i.imgur.com/ZdOqvdI.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This gets asked more than it it should so this question gets to have its own section. Which to one to use? As it usually is with everything else, it really depends on what you need. A good rule of thumb is to **check which version the library you will be using is compatible with and stick to that.** Also, the **Gizduino miniUSB isn't compatible with the 1.6.x versions as of _yet_.** The huge gap between versions (_1.0.6 to 1.6.9_) means a ton of changes and improvements in terms of GUI, **changes in the way that the IDE handles libraries and derivative boards**. We don't have the specifics here but here's a link to the Arduino main site's release logs \[[here](https://www.arduino.cc/en/Main/ReleaseNotes)\].  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Uploading Sketches to your Gizuino
![](http://i.imgur.com/CqYgN96.png?1)  
**Things you'll need:**
 - A USB type A to B cable (for the old versions, the minis, and the X).  
   ![](http://i.imgur.com/YOtVxTJ.jpg?2)  
   _or_  
   A miniUSB cable (for the newer ones).  
   ![](http://i.imgur.com/hLpVGSB.jpg?3)
 - A USB to UART converter for the Gizduino Mini
 - A Laptop or Computer with the Arduino IDE (whichever version) and the correct drivers installed.  
 
#### Uploading your Sketch
 >Future Update: Pics for this part.

 1. **For the GizduinoX, the Gizduino+, and the GizduinoV:**  
      Connect your Gizduino board to your Laptop or PC using your USB cable.  
      One of your Gizduino's LED indicator should blink rapidly.  
      
    **For the Gizduino Mini:**  
      Follow the wiring diagram below and connect your USB to UART converter to your Laptop or PC using your USB cable.  
      One of your Gizduino's LED indicator should blink rapidly.  
    
    **For the Gizduino MiniUSB:**
      - A jumper should be placed on the J2 jumper pins on the Gizduino MiniUSB board.
      - Press and hold the **Reset** button and plug in the Gizduino MiniUSB to your USB port.
      - Release the **Reset** button.
              
 2. Launch your chosen Arduino programming software.

 3. Go to the **File** tab and click on **Open** to load your sketch (.ino file) to the IDE.

 4. Go to the **Tools** tab and hover over the **Board** option and select the board you're using from the list.  
   _If you can't find any Gizduino Boards from the selection list, your Arduino IDE isn't patched._  
  
 5. Again, go to the **Tools** tab and hover over the **Port** option.  
    Check if the serial port selection is correct.
    - On Windows using the **Device Manager**.
    - On OSX it should be named something like /dev/tty.usbserial****.
    - On Linux this command "ls /dev/serial/" should list all available USB ports.
  
 6. Next press the **Upload** button or **Ctrl+U** on your keyboard.
   
 7. Wait for a bit for your sketch to compile and upload. A few LEDs should be blinking. 
    After a few seconds your code should be running! Happy Coding!
