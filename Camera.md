**Decision made to use OpenMV module**
* OpenMV4 with camera module OV7715-M7

All camera info including eagle CAD files and datasheets are here:
https://openmv.io/collections/cams/products/openmv-cam-h7

GitHub here:
https://github.com/openmv

Issue can be found here:
https://github.com/spacecraft-design-lab-2019/documentation/issues/12

* Already compatible with circuit python
* Need to rearrange pcb, aiming for smaller (35mm x 35mm) footprint
* Has STM32 Cortex-M7 (216MHz) MCU on chip, will need to be interfaced with main MCU

**OpenMV4 vs MV3:**
* OpenMV4 is more readily available. 
* Primary difference is MV4 uses STM32H7 MCU vs SM32F7 for MV3
* H7 is a higher performance chip (400MHz)
* Power consumption for H7 appears to be higher according to datasheet
* [F7 datasheet](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjeyMeK1YXlAhWDhJ4KHRj0DZkQFjAAegQIABAC&url=https%3A%2F%2Fwww.st.com%2Fresource%2Fen%2Fdatasheet%2Fstm32f765bg.pdf&usg=AOvVaw2PAmlO8FtcsSJfFrdQJxoj)
* [H7 datasheet](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjBrJK604XlAhUT7J4KHZMBArUQFjAAegQIAhAC&url=https%3A%2F%2Fwww.st.com%2Fresource%2Fen%2Fdatasheet%2FSTM32H743XI.pdf&usg=AOvVaw2Oi5ty4O0eFPGBjplw8yxh)
* H7: 620mA max current draw from VDD (140mA max drawn by I/O's)
* F7: 420mA max current draw from VDD (120mA max drawn by I/O's)




