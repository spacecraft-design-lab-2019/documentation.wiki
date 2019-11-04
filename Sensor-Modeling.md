# IMU
IMU information can be found here: https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX160-DS000.pdf

Below is information from gyroscope for determining sensor noise model
![](https://i.imgur.com/Wr8P2WQ.png)

## Sensor Noise Model Inputs
* Sensitivity change: pm .02 (due to temp), 0.01 (due to voltage). We will sample from Guassian with mean 0 and cov .0002
* Cross axis sensitivity: 2% . This goes into the matrix for misalignment. We will sample values from Guassian with mean 0 and cov .02
* Zero Rate Offset: pm 3. We will initialize the value with 3 degrees and perform the random walk adjustments. 

# Sun Sensor
We have created a sun model based on code found here:
This calculates the geocentric position of the sun. We'll use this to spoof the sun sensors, using this position and the modeled spacecraft position and attitude to determine values from the sun sensors. 