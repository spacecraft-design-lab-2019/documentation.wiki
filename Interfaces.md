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
#### Deliver:
1. Mainboard and camera final configuration for integration into PocketQube
2. Mainboard and camera datasheets and component specifications for vacuum testing and materials lists

### GNC
#### Receive:
1. Power requirements for magnetorquer to ensure power limits are observed for combined magnetorquer, mainboard, and camera loading

### Actuators/Solar Panels
#### Receive:
1. Power budget from actuators/solar panels
2. Battery power circuitry to determine interface with mainboard. 

#### Deliver:
1. Power requirements

### Flight Software
- The CPU shall be a SAME51J20, which is an Arm Cortex M4 with FPU. Max speed 120MHz.
- Max has the most experience with circuitPython drivers. Ask him if additional support is needed.
- FC shall provide a pinout description for all final hardware

----------------------------

## Team 5: GNC
### Mechanical/Mechanisms
#### Receive:
1. Mass and inertia properties
2. Actual magnetorquer placements/orientations (iterative)
#### Deliver:
1. Ideal sensors placements
2. Ideal magnetorquer placements/orientations (iterative)
### Flight Computer/Sensors
#### Receive
1. Sensor model information/accuracy
2. Maximum allowed command rate (also actuator team)
#### Deliver
### Actuators/Solar Panels
1. Expected solar performance (i.e., pointing requirements & eclipse period)
2. Maximum allowed command rate (also flight computer team)
#### Deliver:
1. Orbit and orientation design and planning
2. Power requirements
### Flight Software
#### Receive
1. Sensor information input format
2. Spacecraft parameter input format
3. Simulation for validation
#### Deliver
1. Command output format
2. Interface for validation simulation