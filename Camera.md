## Camera Module

* Repo for design is here https://github.com/spacecraft-design-lab-2019/OpenMV_Camera
* Based on OpenMV4 board design https://openmv.io/collections/products/products/openmv-cam-h7
* Uses the OpenMV4 firmware
* The standard designs of these boards are too large. Had to rearrange the PCB aiming for a smaller footprint specified by the mechanical team.
* Runs micro-python
* Uses STM32 Cortex-M7 (216MHz) MCU
* Interfaces with the satellite's main board through SPI and a 10 pin flat flex connector
* The primary voltage regulator's enable pin is also hooked up to the main board through the flat flex. Allows the main board to turn the camera board on and off
* Image sensor is OV7725-28 (these are hard to source, we decided to harvest from OpenMV boards)

## Resolution and File type
- Camera can take VGA (640x480) 16-bit RGB565 images at 60 FPS
- JPEG is the only file format supported for VGA resolution

## Tribal Knowledge (Running the camera)
- If the red LED blinks three times quickly, that means an error has occurred.  If the active program involves some sort of communication protocol (e.g., SPI), it may just mean that a read() function has timed out.  Either way, try again, or try debugging.
- The [OpenMV IDE](https://openmv.io/pages/download) is not necessary for operating the camera but is very helpful.  It contains many example codes to help you get started, as well as a terminal for viewing code outputs and a visual display to view pictures as soon as they are taken.  In addition, if a camera ever "bricks," the IDE will automatically detect this and allow you to re-flash the firmware with a click of a button.  However, if you are willing to forego these benefits, you can simply edit the camera's main.py in some sort of text editor.
- Please make sure that the camera is connected to ground whenever it is connected to any other hardware (besides a computer).  This is an easy way to avoid bugs in your electrical configuration.
- If the camera appears to be sending/receiving garbage over SPI, check the electrical configuration.  It is *highly* likely that one of the jumper cables is loose or that there is an issue with the ground connection.  You may just have to hold the jumper cables tight—this has worked more often than you'd ever expect.
- spi.send_recv() tends to be more robust than spi.recv().  Use the former if you're having issues with the latter—just make sure you're sending and receiving the same number of bytes on both ends.
- Send and receive a string like 'hello' by preceding the string with a "b" à la b'hello'
- If the camera does not have a mSD card attached, it will run the main.py saved in its internal storage, by default.  If the camera *does* have a mSD card attached, it will run the main.py saved to the mSD card, by default.  In effect, the mSD card completely replaces the internal storage when it is present.
- However, if the camera is connected to the IDE and is running a code directly from the IDE, it will run the code as a de facto main.py.  Moreover, this main.py will act as an internal storage main.py, meaning that any files saved during the operation of this code will be saved directly to the internal storage, not to the computer or a mSD card.
- The internal storage of the camera has maybe only 100 kb of storage for saving files and 66 kb of RAM for processing files.  Higher-quality VGA JPEG files will exceed these capacities, causing the camera to throw an error and, often times, preventing the camera from operating normally until it is reset or power-cycled. 
- The default image quality is "quality=50."  This typically yields 20 kb images, on average.  Images acquired directly from the IDE are of this quality.  The maximum quality that can be expected for VGA JPEG images is "quality=90."  This typically yields 90 kb images, on average.  The IDE display does not generate images of this quality.  To view "quality=90" images, you must first save the photo to a mSD card and then read the mSD card.  Quality levels beyond that tend to result in failed images.

## Electrical Configuration

- Use these images to replicate the electrical configuration used to connect the OpenMV camera, the Feather M4 Express MCU, and the mSD card breakout board.

<br>

![Image 1](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_142940.jpg)

<br>

![Image 2](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_142945.jpg)

<br>

![Image 3](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_143001.jpg)

<br>

![Image 4](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_143034.jpg)

<br>

![Image 5](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_143103.jpg)

<br>

![Image 6](https://raw.githubusercontent.com/spacecraft-design-lab-2019/OpenMV_Camera/master/Software/Electrical%20Configuration/20191205_143112.jpg)

## Camera Survey Discussion
**Decision made to base the design on the OpenMV4 board**
* Uses OV7725-28 VGA IC (meets image quality requirements)
* Runs micro-python (similar to circuit python used for the flight software)
* Has firmware which includes ANN machine learning functionalities

* Standard layout is unsuitable for the Satellite.
* Camera mounting system takes up more space than older MV3 board (full comparison below)
* Has headers for peripherals which are un-needed.

* All OpenMV4 camera info including eagle CAD files and datasheets are here:
https://openmv.io/collections/cams/products/openmv-cam-h7

* OpenMV GitHub is here:
https://github.com/openmv

* First prototype GitHub issue can be found here:
https://github.com/spacecraft-design-lab-2019/documentation/issues/12

**Comparison between new OpenMV4 (OpenMV H7) & previous model OpenMV3 (OpenMV F7):**
* OpenMV4 is more readily available.
* MV3 has camera chip mounted directly to main PCB, MV4 uses a connector to an auxiliary chip with the camera mounted on it (google images explains this better). This wastes a lot of space but the OV7725 IC's are hard to find by themselves (Eventually managed to source through Arrow but had already scrapped the design). 
Easier to just pull the auxiliary camera chip off MV4 and design our camera board with connector.
* Another difference is MV4 uses STM32H7 MCU vs SM32F7 for MV3
* H7 is a higher performance chip (400MHz)
* Power consumption for H7 appears to be higher according to datasheet
* [F7 datasheet](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjeyMeK1YXlAhWDhJ4KHRj0DZkQFjAAegQIABAC&url=https%3A%2F%2Fwww.st.com%2Fresource%2Fen%2Fdatasheet%2Fstm32f765bg.pdf&usg=AOvVaw2PAmlO8FtcsSJfFrdQJxoj)
* [H7 datasheet](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjBrJK604XlAhUT7J4KHZMBArUQFjAAegQIAhAC&url=https%3A%2F%2Fwww.st.com%2Fresource%2Fen%2Fdatasheet%2FSTM32H743XI.pdf&usg=AOvVaw2Oi5ty4O0eFPGBjplw8yxh)
* H7: 620mA max current draw from VDD (140mA max drawn by I/O's)
* F7: 420mA max current draw from VDD (120mA max drawn by I/O's)

* Power Regulator setup is different
* MV4 uses two regulators:
* PAM2305 (+/- 3%) for VCC
* TPSZ31 (+/- 1%) for VDDA (camera connected to both VCC and VDDA)  
* MV3 just uses one: BD33IA (+/- 1%) for VCC (Camera is only connected to VCC)



