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

**Vibe Targeted Results:**

* First natural frequency of satellite identified
* No disassembly

**Thermal Bake-Out Targeted Results:**

* Total mass loss (TML) is ≤1.0% 

**Thermal Battery:** 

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


**DITL:**