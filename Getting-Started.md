## _A total newbie's guide to gizDuino!_
#### Contents:
0. **[[Arduino IDE and Drivers|Getting-Started#arduino-ide-and-drivers]]**
  0. [[Installation Guide|Getting-Started#installation-guide]]
    - [[Driver Installation|Getting-Started#driver-installation]]
    - [[How to Disable Driver Signature Enforcement|Getting-Started#how-to-disable-driver-signature-enforcement]]
        - [[On 64-bit Windows 8/ 8.1/ 10|Getting-Started#on-64-bit-windows-8-81-10]]
        - [[On 64-bit Windows 7|Getting-Started#on-64-bit-windows-7]]
  0. [[Manual Patching Guide|Getting-Started#manual-patching-guide]]
  0. [[Which Arduino IDE to use?|Getting-Started#which-arduino-ide-to-use]]

0. **[[Uploading Sketches to your gizDuino|Getting-Started#uploading-sketches-to-your-gizduino]]**
   0. [[On Gizduino 328, +644, +324, +164|Getting-Started#on-gizduino-328-644-324-164]]

0. _Testing your gizDuino at home_

=========

##Arduino IDE and Drivers
**Download list:**
 - [USBasp](http://www.fischl.de/usbasp/usbasp-windriver.2011-05-28.zip) (_for gizDuino miniUSB_)
 - [Prolific USB Driver](http://www.prolific.com.tw/UserFiles/files/PL2303_Prolific_DriverInstaller_v1_12_0.zip) (_for everything else_)
 - **Arduino IDE:**
   - [Arduino 1.0.6](https://docs.google.com/uc?export=download&confirm=8OWd&id=0BxdLxDCD6HidVTFOX3hKUHVWYW8) (_Stable, Pre-patched_)
   - [Arduino 1.6.9](https://www.arduino.cc/download_handler.php?f=/arduino-1.6.9-windows.zip) (_Needs Patching_)
 - **e-Gizmo Patch Files:**
   - [Patch file for 1.0.6 and below](https://github.com/e-Gizmo/gizDuino-Patch-1.0.6/archive/master.zip)
   - [Patch file for 1.6.9](https://github.com/e-Gizmo/gizDuino-Patch-1.6.9/archive/master.zip)

##Installation Guide
####Driver Installation
 0. Download the driver software using the [[links|Getting-Started#Arduino-IDE-and-Drivers]] above.
 0. Unzip or unrar the files and install.

If your Operating System (64-bit Windows 8, 8.1 and 10) has **Driver signature enforcement** enabled, disable it before installing.    
###How to Disable Driver Signature Enforcement
####On 64-bit Windows 8/ 8.1/ 10:
 0. Press and hold the **Left Shift key** and click restart.  

  ![](http://i.imgur.com/Hjc5EZR.png?1)

 0. On boot, click on **Troubleshoot**.   

  ![](http://i.imgur.com/tMwxopO.png?1)

 0. Next, click on **Advanced Options**.

  ![](http://i.imgur.com/qF76jKl.png?2)

 0. Then, click on **Startup Settings**.

  ![](http://i.imgur.com/np4OXDA.png?1)

 0. Click on the **Restart** button and wait for reboot.

  ![](http://i.imgur.com/IIFqMWP.png?1)

 0. Press either **7** or **F7** to disable **Driver signature enforcement**
  
  ![](http://i.imgur.com/zEKknRE.png?1)

 0. Your PC will restart after step six, wait till startup and install your drivers as normal.

####On 64-bit Windows 7:

 0. Restart your PC and press the **F8** key repeatedly.

 0. Select the **Disable Driver Signature Enforcement** option in the **Advanced Boot Options** menu.

   ![](http://i.imgur.com/Bitj9G1.png?1)
 
 0. Wait till startup and install your drivers as normal.

##Manual Patching Guide
_Close all open Arduino applications when patching!_
 0. Unzip Compressed folder

    ![](http://i.imgur.com/3XeIbOo.png)

 0. Copy 'gizduino-' folder

    ![](http://i.imgur.com/nUuE9nR.png)

 0. Paste to Arduino folder>harware folder>(gizduino- folder)

    ![](http://i.imgur.com/zh6dquW.png)

 0. You can now open and use the Arduino IDE- Software with e-Gizmo microcontrollers! :smiley:

    ![](http://i.imgur.com/Vnar1M1.png)

##Which Arduino IDE to use?
![](http://i.imgur.com/ZdOqvdI.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This gets asked more than it it should so this question gets to have its own section. Which to one to use? As it usually is with everything else, it really depends on what you need. A good rule of thumb is to **check which version the library you will be using is compatible with and stick to that.** Also, the **Gizduino miniUSB isn't compatible with the 1.6.x versions as of _yet_.** The huge gap between versions (_1.0.6 to 1.6.9_) means a ton of changes and improvements in terms of GUI, **changes in the way that the IDE handles libraries and derivative boards**. We don't have the specifics here but here's a link to the Arduino main site's release logs \[[here](https://www.arduino.cc/en/Main/ReleaseNotes)\].  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

##Uploading Sketches to your Gizuino
_Make sure all of the drivers are installed and your Arduino 1.X.X is patched_  
####On GizDuino 168, 328, X, +644, +324, +164:
0. Start your downloaded **PATCHED** Arduino IDE.
0. Open your chosen sketch.
0. Click on the **Upload Button** or press "**Ctrl+U**" on your keyboard.
0. Wait for Uploading bar to finish.
0. Done!

