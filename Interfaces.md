# Interfaces
This wiki page is for documenting and listing interfaces between different sub-teams. Each team will be listed, with subsections for their interfaces between the other teams:

----------------------------

## Team 1: Flight Software
### Mechanical/Mechanisms
### GNC
### Actuators/Solar Panels
### Flight Computer/Sensors

----------------------------

## Team 2: Mechanical/Mechanisms
### Flight Software
#### Receive:
#### Deliver:

### GNC
#### Receive:
1. Ideal sensors placements
2. Expected solar performance (re. pointing requirements & eclipse period) (maybe solar team?)
#### Deliver:
1. Mass and inertia properties

### Actuators/Solar Panels
#### Receive:
1. Solar cell area & position (re. pointing requirements; do we need deployable panels?)
2. Solar panel actuation requirements (if deployable panels required)
3. Expected solar performance (maybe GNC team, re. pointing requirements & eclipse period)
4. Ideal antenna design, for us to convert to deployable form (maybe avionics team?)
#### Deliver:
1. Solar cell layout restrictions (sensor/camera placement forcing gaps in the solar array)

### Flight Computer/Sensors
#### Receive:
1. Power requirements
2. Sensor size, mass, ideal locations
#### Deliver:
1. Power budget based on battery capacity and charge/discharge capability

----------------------------

## Team 3: Actuators/Solar Panels


### Mechanical/Mechanisms
#### Receive: 
1. Solar cell layout restrictions (sensor/camera placement forcing gaps in the solar array)
2. Power requirements
3. Structural composition (for use in analyzing antenna placement needs)
#### Deliver:
1. Solar cell area & position, need to decide:
   - Pointing requirements
   - Whether to use deployable panels? 
2. Expected solar performance including eclipse period (after interacted with GNC team)
3. Antenna design, need to decide:
   - Size of the antenna
         - Need to establish link budgets. 
   - How to deploy?

### Flight Software
#### Receive:
1. Power requirements
#### Deliver:
1. Interface to actuator. 

### GNC
#### Receive:
1. Orbit and orientation design and planning
2. Power requirements
#### Deliver:
1. Expected solar performance (i.e., pointing requirements & eclipse period)


### Flight Computer/Sensors
#### Receive:
1. Power budget based on battery capacity and charge/discharge capability
2. Pointing requirements for sensors (if needed.) need to interact with solar panel pointing requirements
#### Deliver:
1. Solar panel pointing requirements
2. Solar panel circuit integration plan (MPPT, etc.)
3. Interface to actuator control
----------------------------

## Team 4: Flight Computer/Sensors
### Mechanical/Mechanisms
### GNC
### Actuators/Solar Panels
- The primary electrical interface are the connectors between the central PCBs and the solar/coil PCBs. 
### Flight Software
- The CPU shall be a SAME51J20, which is an Arm Cortex M4 with FPU. Max speed 120MHz.
- Max has the most experience with circuitPython drivers. Ask him if additional support is needed.
- FC shall provide a pinout description for all final hardware

----------------------------

## Team 5: GNC
### Mechanical/Mechanisms
#### Receive:
1. Mass matrix properties
2. Actual magnetometer placements/orientations (iterative)
#### Deliver:
1. Ideal sensors placements
2. Ideal magnetorquer placements/orientations (iterative)
### Flight Computer/Sensors
#### Receive:
1. 
### Actuators/Solar Panels
1. Expected solar performance (i.e., pointing requirements & eclipse period)
#### Deliver:
1. Orbit and orientation design and planning
2. Power requirements
### Flight Software

