# Active Questions

- Ask Zac: What does he expect us to have by next week?
  - Preliminary investigation suggests:
    - To get it by next week takes 4 ppl @ 24/7
    - To get it by week 5 makes more sense
    - Most likely by end of quarter

# Timeline

- Proposed timeline for state machine:
  - Week #2: List of all states and their definitions
  - Week #3: Have “cartoon” state machine framework complete
  - Week #5: State machine framework complete
  - Week #7: State machine software debugged; sim code is in place; testing begins.
  - Week #11: Have state machine done, up-and-running, and tested

- Proposed timeline for sim **(FILL IN)**:
  - Week #2: Identification of which blocks need to be ported (sketch)
  - Week #3: 
  - Week #4: 
  - Week #5: 
  - Week #7: Sim code is in place; full hardware testing begins.
  - Week #11: Have sim done, up-and-running, and tested

# State Machine
## Outline of States
- Idle (Default Mode)
- Post-Launch Delay
- De-tumbling
- Low-Power
- Active Recharge
- Camera
- Data Downlink
- Data Uplink
- Power Dump (Saturated Battery; Ask Zac?)

### Idle (Default Mode)
- **Definition:**

### Post-Launch Delay

### De-tumbling
- **Definition:** 

### Low-Power
- *Definition:* Enter low power at 20% charge; exit at 50% charge
- Shut down all auxiliary functions: Camera, Sun Sensor(s), -Antenna-, IMU (and magnetometer)
- Consider active attitude control to maximize solar power generation?

### Active Recharge

### Photography

### Data Downlink

### Data Uplink

### Power Dump (Saturated Battery; Ask Zac?)
