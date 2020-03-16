**Test Plans (Vibe, Thermal, DITL)**

[Here](https://docs.google.com/document/d/11R6fdOSXOyNj1tuCXO6cz3kYzjBOOEA4g61e3QUaVng/edit?usp=sharing)

### Objectives
1. Ensure the satellite reaches orbit in a fully functional state without causing damage to itself, other satellites on the rideshare mission or the rocket.
2. Ensure the satellite remains operational for the duration of its mission.

### Concerns
| Failure Mode | Probability of Occurrence | Mitigation |
|--------------|--------------|--------------|
|Satellite’s natural frequency is excited during launch causing a catastrophic disassembly/failure|Low|Vibration Testing|
|Components of the assembly are shaken loose during launch causing it to be inserted into orbit in a non-operational state|Low|Vibration Testing|
|Outgassing of the satellite causes a malfunction|Low|Thermal bake-out|
|Exposure to temperature extremes on orbit renders the satellite non-operational|Medium|Battery thermal testing, Day in the Life testing|

### Vibration Testing

**Targeted Results**
1. First natural frequency of satellite identified
2. No disassembly

**Testing Steps**

For each axis (X, Y, Z independently)
1. Harmonic resonance survey sweep (A) @ 2 oct/min

| Frequency [Hz] | Amplitude [g] |
|--------------|--------------|
|5|0.15*|
|2000**|0.15*|

*This value may be modified to correctly identify the natural frequencies of the test item.
**The resonance survey shall be extended to correctly identify the first natural frequency as a minimum.

2. Sinusoidal vibration @ 1.25 x limit level @ 2 oct/min

| Frequency [Hz] | Amplitude [g] |
|--------------|--------------|
|5-100|2.5|
|100-125|1.25|

3. Random Vibration

| Frequency [Hz] | ASD Level [g^2/Hz]|
|--------------|--------------|
|20|0.026|
|20-50|+ 6dB/oct|
|50-800|0.16|
|800-2000|- 6dB/oct|
|2000|0.026|
|Overall|14.1 g_rms|
|Test time|120 s|

4. Harmonic resonance survey sweep (B). The results of the resonance survey after a full level test should be within 5% of the previous measurement to be considered a success. Variations in excess of this range indicate a possible failure or loosening of a component.

### Thermal Bake-out

**Targeted Results**
1. Total mass loss (TML) is ≤1.0% 

**Testing Steps**

1. Measure satellite mass
2. Place satellite in oven at 50 degrees Celsius for 3 hours after temperature stabilization
3. Remove satellite from oven
4. Measure satellite mass

### Thermal Battery

Test results: [Burn wire test results](https://docs.google.com/spreadsheets/d/1-Z6R-WPuzBWUlsr9hlKzWkla3aip9_-i4oUWETs_SGM/edit?usp=sharing)

Test procedure: [Burn wire circuit/board setup](https://github.com/spacecraft-design-lab-2019/documentation/issues/196)
* Connect board to computer and open Mu editor
* Select serial, and import burn package to board
* Connect battery/set of batteries (ensure fully charged) to JST-PH connector on board
* Run "burn" function "burn.burn(FREQUENCY, DUTY_CYCLE, DURATION)", while hanging with black fireline through nichrome wire loop. Default settings can be found in link above 

Observations/Test Summary:
* In room temperature conditions, low duty cycle (~0.3%) at frequency of 1 kHz can 
* Black fireline burns easiest/most consistently
* Under cold conditions (leave battery in fridge for long period until it reaches ~-20 C) with single battery (both 1570 or 1317), battery cannot supply any current to burn wire (nichrome loop remains cold)
* After an undetermined period of time when battery warms up, circuit functions normally again.

Future work:
* Determine minimum operation temperature for batteries. Freeze batteries for long duration (at least 1 hour or until reach -20 C), connect to board, try running "burn" function until wire starts receiving current/heat again. Monitor temperature while doing so to determine min. operational temperature.
* Repeat testing with full battery set for satellite (four 1317 & four 1570 batteries wired together in parallel). This includes: minimum duty cycle requirements for room temperature conditions, minimum operational temperature batteries, and minimum duty cycle requirement for cold conditions.
* Perform longer duration cycling of battery temperature between warm and cold to confirm durability of batteries under varying thermal conditions
* If necessary: determine solution to maintain battery temperature above minimum operational temperature.


### DITL