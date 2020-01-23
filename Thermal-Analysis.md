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
* 50mm x 50mm per face, Area = 0.0025m<sup>2</sup> 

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

**FEA Results (ANSYS)**

Pending


