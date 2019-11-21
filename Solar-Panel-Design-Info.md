## Solar Panel Specs
All panels are 6-layer PCBs with the magnetorquer taking up the inner 4 layers.

| Solar Panel Side | Board Size | Constraints |
|------------------|------------|-------------|
| +/- X | 48.4mm x 48.4mm | Screw + USB holes (See drawing) |
| +/- Z | 48.4mm x 48.4mm | Screw + USB holes (See drawing) |
| + Y | 50mm x 50mm | Screw & Antenna holes |
| - Y | 64mm x 58mm | -3mm on each side of the 58mm length for the rails, 22mm diameter hole in center, screw holes |

[CLICK HERE FOR DRAWINGS](https://github.com/spacecraft-design-lab-2019/mechanical_CAD/blob/master/PyCubed-1%20Drawing.pdf)

## Components on PCB
### Front Side:

[Solar Cells](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Solar-Cell-Survey)
* Use any combination to maximize power on a panel.
* Try to get the voltage output to be ~3V (2V<voltage<5V) <-Upper limit is from MPPT

Sun Sensors - [Fill in with link to sun sensor]

Diodes - [Fill in with link to diode]

Two types of Diodes: 
* Bypass Diodes, which are in parallel with each set of parallel solar cells
* Blocking Diodes, which are in series with the total solar cell circuit 

![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Solar_Actuators/Solar%20Panels%20Rev1/Solar%20Cell%20Overview.png)

### Back Side:
Flat Flex Connector - [Fill in with link to flat flex connector]

MPPT Circuit - [Fill in with link to circuit]
* Also called the Energy Harvester circuit

## Magnetorquers
Place the torquers on the center 4 layers of the 6-layer PCB
Make 5 mil (0.005 inch) traces with a 5 mil separation from the next trace
Ensure that the current is always moving in the same direction! (CW vs CCW). Expected current direction is CCW when looking directly at the panel. 
Connect both ends to the Flat Flex Connector

## Notes for Next Redesign
- Add test pads throughout the board, especially for one or a few solar cells. 
- Make the solar cell pads larger than the cell (for testing & de-soldering)
- Add silkscreen markings for pin-layout of FFC
- Z board blocking diode is not connected to the solar cells -> Fix!
- -Y board cells are not connected to ground -> Fix!
