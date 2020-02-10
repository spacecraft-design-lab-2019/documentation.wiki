**Nomenclature:**
* alpha, absorptivity
* eps, emissivity
* a, albedo constant (~ 0.37)
* sigma, Stefan Bolzmann constant
* J<sub>S</sub>, solar heat flux (1322 W/m<sup>2</sup> - 1414 W/m<sup>2</sup>)
* J<sub>A</sub>, Earth Albedo heat flux (aJ<sub>S</sub>)
* J<sub>E</sub>, Earth IR emission (231  W/m<sup>2</sup>)

**Battery Specs**

Operating range:
* Charge: 0 - 45 °C
* Discharge - 20 - 60 °C

**Satellite Specs**

Dimensions:
* 50mm x 50mm per face, Area = 0.0025m<sup>2</sup>, m = 0.170 kg 

Thermal properties:
* Black Paint (Chemglaze Z306): eps = 0.89, alpha = 0.95

**Back of the Envelope Calculations**

*Note: Satellite modeled as top and bottom faces of aluminum plate with heat flux from Sun absorbed by top face, heat flux from Earth absorbed by bottom face, and heat leaving on both faces

Thermal Equilibrium, Q<sub>in</sub> = Q<sub>out</sub>

Q<sub>in</sub> = (alpha)(A)(J<sub>S</sub> + J<sub>A</sub> + J<sub>E</sub>)= (alpha)(A)((1 + a)J<sub>S</sub> + J<sub>E</sub>)

Q<sub>out</sub> = (eps)(sigma)(2A)(T<sup>4</sup>)

Solve for T (results below)

Conditions:
* Max Solar Flux (J<sub>S</sub> = 1414 W/m<sup>2</sup>): T = 104.97 °C
* Min Solar Flux (J<sub>S</sub> = 1322 W/m<sup>2</sup>): T = 99.35 °C
* Eclipse (J<sub>S</sub> = 0 W/m<sup>2</sup>): T = -57.06 °C

**MATLAB Numerical Solution**

* Lumped Mass Thermal Model: dT/dt = (Q<sub>in</sub> - Q<sub>out</sub>)/mc = (Q<sub>in</sub> -(eps)(sigma)(T<sup>4</sup>)(6A))/mc
* In sun: Q<sub>in</sub> = alpha(J<sub>S</sub> + J<sub>A</sub> + J<sub>E</sub>)A
* In eclipse: Q<sub>in</sub> = alpha(J<sub>E</sub>)A
* Setup: Initial temperature of 10 °C, 90 minute orbit, 30 minutes in eclipse, 60 minutes in sun (J<sup>S</sup> averaged to 1368 W/m<sub>2</sub>)
* Results: Over 10 orbits, temperature oscillates between 10 °C and - 25 °C, see plot below

![](file:///Users/ayotundedemuren/Desktop/Screen%20Shot%202020-01-31%20at%2011.41.35%20AM.png)

**FEA Results (ANSYS)**

FEA Settings: 
* ANSYS Transient Thermal Simulation
* 90 minute orbit, 30 minute eclipse. 
* During orbit, solar flux starts at 1322 W/m^2, peaks at 1414 W/m^2 then returns down. Ramps are linear.  
* Earth albedo remains throughout. 
* Boards modeled as FR-4. Windform model created independently from published test data. Lithium polymer modeled with a general polyesterine polymer, thermal conductivity of 0.481 W/mC. 
* CAD model - 'Simplified ANSYS model.' Available in Fusion 360 repo. 

See mechanical-thermal repository for a detailed description of the model as well as the model itself! 

https://github.com/spacecraft-design-lab-2019/mechanical-thermal/






