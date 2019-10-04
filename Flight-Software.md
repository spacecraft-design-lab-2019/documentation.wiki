# Active Questions

- None ATM

# Timeline

- Proposed timeline for state machine:
  - Week #2: List of all states and their definitions
  - Week #3: Have “cartoon” state machine framework complete
  - Week #4: State machine framework complete
  - Week #6: State machine software debugged; sim code is in place; testing begins.
  - Week #8: Have state machine done, up-and-running, and tested
  - Week #11: Have state machine interfaced with simulator

- Proposed timeline for sim:
  - Week #2: Identification of which blocks need to be ported (sketch)
  - Week #3: Sim code is in place; full hardware testing begins.
  - Week #4: 
  - Week #5: Have sim done, up-and-running, and tested
  - Week #7: 
  - Week #11: A working hardware-in-the-loop simulation

# State Machine
## Outline of States
- Idle (Default Mode)
- Deployment/Post-Launch Delay
- De-tumbling
- Low-Power
- Active Recharge
- Camera
- Data Downlink
- Data Uplink
- Power Dump (Saturated Battery; Ask Zac?)

## Idle (Default Mode)
- *Definition:* No special conditions; reads all sensors and conducts attitude control normally
- Enter other states using logic based on sensor readings

## Deployment/Post-Launch Delay
- *Definition:* Wait t seconds after kill switches are disengaged
- Intention: Mode entered only once when kill switches are disengaged and deployment begins
- In practice: Mode will probably activate upon startup, any time startup occurs (including simulation)

## De-tumbling
- *Definition:* After deployment and whenever tumbling is detected, focus primarily on lowering rotation rates about all axes until they are within an acceptable range
- Mode entered immediately after post-launch delay (optional)
- Mode entered from idle (+ other states?) whenever sensors/software detects excessive rotation rates
- Sensor measurement proceeds as usual

## Low-Power
- *Definition:* Enter low power at 20% (?) charge; exit at 50% (?) charge
- Shut down all auxiliary functions: Camera, Sun Sensor(s), -Antenna-, IMU (and magnetometer), Radios, etc.
- Consider active attitude control to maximize solar power generation?

## Active Recharge
- *Definition:* Focus attitude control efforts on maximizing power generation from Sun
- Enter from low-power mode if solar panels detect power generation above a certain threshold
- (Optional) Enter from idle mode if power drops below 30% (?) and CubeSat needs to charge urgently (i.e., low-power mode would prevent upcoming photography or data downlink from occurring)

## Photography -- change this to Payload (using magnetorquers for active attitude control)
- *Definition:* Actively manipulate attitude to prepare to take photo of target
- Essentially idle mode, but with extra function calls
- Activates from idle (+ other modes) when CubeSat is 10 (?) minutes away from photo objective

## Data Downlink (**REMOVE:** Should be function call)
- *Definition:* Prepare to, and actually, send a data package down to the ground station
- Enter this state from idle (+ other modes) upon approach to the ground station
- Run other functions as needed in parallel

## Data Uplink (**REMOVE:** Should be function call)
- *Definition:* Prepare to, and actually, receive and interpret TLE signals from ground station
- Enter this state from idle (+ other modes) when sensors detect an incoming TLE signal
- Receive and interpret data while running all other idle functions, then return to previous state
- Is a separate state necessary here?  Maybe just needs to be a function call from idle mode . . .

## Power Dump (**REMOVE:** Not necessary)
- *Definition:* If battery is saturated, and power generation exceeds power consumption, increase magnetorquer power
- Essentially replaces idle mode under the above conditions

# Meeting Minutes: 2019-10-03

- Ask Zac: What does he expect us to have by next week?
  - Preliminary investigation suggests:
    - To get it by next week takes 4 ppl @ 24/7
    - To get it by week 5 makes more sense
    - Most likely by end of quarter
  - Question ended up being redundant after coding rework
- Thoughts on timeline?
  - Modified per discussion
- Which states are we missing?
  - None ATM
- Which states are extra?
  - Data uplink, data downlink, power dump
- How far should we go in terms of perturbations?
  - J2 should be fine.  Drag, torque, gravity gradient.  For gravity, spherical term should be sufficient.  Up to order 10 is reasonable for high-fidelity simulation.  4th order is more than what we need anyways.  Pull in a real atmosphere and use 2.2 as your "fudge factor."  We don't really care about solar radiation pressure -- just skip.  Drag is, by far, the most important and most uncertain.  Third-body interactions can be ignored.  *Maybe* J4 will matter.
- What's happening WRT the sensor re-work?
  - Still need photoresistor
  - Explore newer IMUs (< 2yo)
- What's next?
  - Once we have the sim done, we want to model the sensors (i.e., inputs vs. outputs) and model the noise.
  - Figure out how to use the camera
