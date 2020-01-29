Packet Max: 255 bytes 

- [The ICER Progressive Wavelet Image Compressor](https://ipnpr.jpl.nasa.gov/progress_report/42-155/155J.pdf)
- One photo after compression is about 11,000 bytes
- One photo is 640 x 480 pixels
- This paper shows progressive compression techniques, at 0.125 bits/pixel. With our image sizes and our max packet size we could load at most 0.0033 bits/pixel (precompression)
- If we consider that each photo is about 11,000 bytes after compression, we could use progressive compression at around 0.143 bits/pixel

Useful tutorial: 
- Saving images using lossy and lossless compression:
https://subscription.packtpub.com/book/application_development/9781788474443/1/ch01lvl1sec14/saving-images-using-lossy-and-lossless-compression

- Basic Image Manipulations in Python and OpenCV: Resizing (scaling), Rotating, and Cropping
https://www.pyimagesearch.com/2014/01/20/basic-image-manipulations-in-python-and-opencv-resizing-scaling-rotating-and-cropping/