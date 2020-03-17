### Relevant Information
Packet Max: 255 bytes 

Image size: 480 x 640 pixels

### Background Research
- [The ICER Progressive Wavelet Image Compressor](https://ipnpr.jpl.nasa.gov/progress_report/42-155/155J.pdf)
- One photo after compression is about 11,000 bytes
- One photo is 640 x 480 pixels
- This paper shows progressive compression techniques, at 0.125 bits/pixel. With our image sizes and our max packet size we could load at most 0.0033 bits/pixel (precompression)
- If we consider that each photo is about 11,000 bytes after compression, we could use progressive compression at around 0.143 bits/pixel

_Useful tutorial:_
- Saving images using lossy and lossless compression:
https://subscription.packtpub.com/book/application_development/9781788474443/1/ch01lvl1sec14/saving-images-using-lossy-and-lossless-compression

- Basic Image Manipulations in Python and OpenCV: Resizing (scaling), Rotating, and Cropping
https://www.pyimagesearch.com/2014/01/20/basic-image-manipulations-in-python-and-opencv-resizing-scaling-rotating-and-cropping/


### Current Approach / Status (as of 3/17/20): 
- repo for image compression lives here: [image_compression repository](https://github.com/spacecraft-design-lab-2019/image_compression)
- There are 3 files in this repo:
1) DCT.py

- Run on camera board using OpenMV IDE with SD card plugged in, uses micropython
- This is the script that would run on the camera board
- Takes an image, breaks up the image into 8x8pixel tiles, gets the DCT coefficients of each of these tiles, and writes DCT coefficents of 5 image tiles to one "packet" in bytearray form. These packets are currently being written to the SD card as .txt files. These .txt files are what would need to be transmitted via radio.
- TODO: Currently this takes a very long time to send one image (~1 second per tile). Need to make this faster for it to be feasible.

2) DCT_reconstruct.py

- Meant to be run on the ground
- Currently runs on camera board using OpenMV IDE with SD card plugged in, uses micropython 
- Reads bytearrays from .txt files written by DCT.py and computes the inverse DCT. Gets the raw bayer image data, then converts to RGB image data and writes .png files for each image tile
- TODO: convert this to regular python so it doesn't need to be run on a camera board. Did this in micropython so that the bytearray types and Image constructors would be same from DCT.py.
- TODO: current demosaic method from Bayer to RGB just uses the R, G, or B value from a previous last value of each row within each 8x8 pixel tile. Could probably do something where you look at the R, G, or B values in the same column above and below each pixel. 

3) reconstruct_image.py

- Meant to be run on the ground
- Runs on your computer with regular python (not micropython)
- Reads the .png files from DCT_reconstruct.py and stitches the tiles together and saves the full .jpeg image

Read comments in each script for more information. Much of the JPEG compression approach comes from here: https://en.wikipedia.org/wiki/JPEG. 
