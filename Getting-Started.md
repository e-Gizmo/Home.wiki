#### _A total newbie's guide to gizDuino!_
=========
#### Contents:
 1. [[Arduino IDE and Drivers|Getting-Started#arduino-ide-and-drivers]]
   - [[Installation Guide|Getting-Started#installation-guide]]  
     a. [[Driver Installation|Getting-Started#driver-installation]]
        - [[On 64-bit Windows 8/ 8.1/ 10|Getting-Started#on-64-bit-windows-8-81-10]]  
        - _On 64-bit Windows 7_  

     b. _Which Arduino IDE to use?_  

 2. _Uploading Sketches to your gizDuino_

 3. _Testing your gizDuino at home_

=========

##Arduino IDE and Drivers
Download list:
 - [USBasp](http://www.fischl.de/usbasp/usbasp-windriver.2011-05-28.zip) (_for gizDuino miniUSB_)
 - [Prolific USB Driver](http://www.prolific.com.tw/UserFiles/files/PL2303_Prolific_DriverInstaller_v1_12_0.zip) (_for everything else_)
 - Arduino IDE
   - [Arduino 1.0.6](https://docs.google.com/uc?export=download&confirm=8OWd&id=0BxdLxDCD6HidVTFOX3hKUHVWYW8) (_Stable, Pre-patched_)
   - [Arduino 1.6.9](https://www.arduino.cc/download_handler.php?f=/arduino-1.6.9-windows.zip) (_Needs Patching_)
 - e-Gizmo Patch Files
   - [Patch file for 1.0.6 and below](https://github.com/e-Gizmo/gizDuino-Patch-1.0.6/archive/master.zip)
   - [Patch file for 1.6.9](https://github.com/e-Gizmo/gizDuino-Patch-1.6.9/archive/master.zip)

###Installation Guide
####Driver Installation
 1. Download the driver software using the [[links|Getting-Started#Arduino-IDE-and-Drivers] above.
 2. Unzip or unrar the files and install.

If your Operating System (64-bit Windows 8, 8.1 and 10) has **Driver signature enforcement** enabled, disable it before installing.  

####On 64-bit Windows 8/ 8.1/ 10:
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

 7. Your PC will restart after step six, wait till startup and install as normal.


