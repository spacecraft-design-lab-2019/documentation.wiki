## Ridge Test 1: 2/17/20

### Goal
First ridge test to test the far field of the antenna. We tested two sets of LoRa parameters: one which is fast but unreliable, and one which is slower but more reliable. We also tested multiple levels of attenuation to simulation various distances from the satellite. This is primarily a proof-of-concept for ridge tests, and to help us iron out details for more thorough and precise testing.

### Location
**Tx:** Stanford dish trail, near W6YX ham shack

**Rx:** Stanford dish trail, near Dish

**Distance:** 1.25 km

![Map and distance measurement of test locations](https://github.com/spacecraft-design-lab-2019/Comms/blob/master/2-17%20Ridge%20Test/Ridge%20Test%201%20Locations.PNG)

### Set Up
Chris transmitted a message once a second from the satellite antenna, which was connected to a battery and fastened to the end of a long cardboard tube (to hold it at least 1m away from ground/metal/humans). Chris was located at the peak of the ridge near the W6YX ham shack station. Sarah received the message with a 70cm 3-element Yagi antenna, located at the peak of the hill next to the big dish. The receiving script collects 100 messages, compares each one to the expected message, and counts how many messages were received incorrectly.

The two settings we chose for LoRa Parameters:

|                 | Fast, Unreliable | Slow, Reliable | 
|-----------------|------------------|----------------|
|Bandwidth        |500 kHz           | 125 kHz        |
|Spreading Factor | 7                | 12             |
|Coding Rate      | 5                | 8              |
|Preamble Length  | 8                | 8              |

For each of these two settings, we added increasingly more attenuation onto the receiving antenna, inserted between the Yagi and the motherboard. We measured each set of parameters with an added attenuation of 0dB,-10dB, -20dB, -30dB, -40dB, -50dB, and -56dB (the maximum possible with our set of attenuators).

### Summary of Results
**Fast, Unreliable settings:** 

**Slow, Reliable settings:** 

**For more details:** see the results [spreadsheet](https://github.com/spacecraft-design-lab-2019/Comms/blob/master/2-17%20Ridge%20Test/RidgeTest%20Feb17%20Results.xlsx)

### Improvements / Future Tests
* 
* 
* 
* 
