## Requirements
* PQ-Mech-12: shall use at least two kill switches to keep the PocketQube offline in deployer
* PQ-Mech-13: kill switches shall make contact witht the deployer rail or with another PocketQube (see figure 6)
* PQ-Mech-14: kill switches shall be located only on the Z-axis; placement options (see figure 6):
  * in the lateral side of the satellite within 20mm from the Z-faces and touching the deployment rails
  * aligned with the backplate in the Z-face and in contact and in contact with the PocketQube below or the pusher plate
      PQ-Mech-15: kill switches shall not obstruct ejection of the satellite from the deployer
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/mechanical_drawings/Killswitch.JPG)

## Notes
* SPST-NC circuit (Single-Pole Single-Throw Normally Closed)
* Suggestions: Lever or wheel type if on sides of rails, pin type if on forward or rearward ends?
* Min. 4.2V voltage capability (battery max)
* Min. 2A current capability (update with total battery array capability)
* [DigiKey Search](https://www.digikey.com/short/pd8rmf)

## Green Location Options
* Difficult finding lever or wheel switches that are small enough to fit in the 2mm space we have from the surface of the X-faces
* Difficult finding lever or wheel switches that are small enough to fit in the 7mm space we have from the end of the backplate to the Z-face
* Would need lever switches, but these could get caught

## Blue Location Options
|Style|Part No.|Dimensions (mm)|Capacity Rating|Voltage Rating|
|---|---|---|---|---|
|Lever|[ESE-18R63D](https://www.digikey.com/short/pd8t2c)|4.8 x 4.0 x 1.2|10mA|5V|
|Lever|[JJDVDUJ314NCPMRTR](https://www.digikey.com/short/pd8t2b)|4.2 x 3.6 x 1.2|1mA|5V|
|Push|[JJMH0UG200NCNMRTR](https://www.digikey.com/short/pd8t2d)|5.7 x 4 x 2|100mA|12V|
|Roller|[OMRON D2F-l2](https://www.digikey.com/short/pd8ncq) | 12.8*5.8*13 (16.5) | 3A | 125V |


## Current Choice
The plan is to use the roller option listed in the table above. These kill switches will lie on top of the bottom board below the battery compartment. The rollers will slide along the rails of the pod. This will prevent the kill switches from taking up surface area space from solar cells on the bottom board.

UPDATE [10/28]: Alba Orbital suggests we use kill switches on the bottom of the bottom board instead of the top. This would reduce area for the Solar Panels on the bottom surface of the pocket cube. Decide where we want to put these.