## Calculations
### Radiative Dissipation Capability
ε(T<sub>body</sub>)σT<sub>body</sub><sup>4</sup> - σT<sub>BG</sub><sup>4</sup> = E(T<sub>body</sub>)

Desired battery temp: ~0-40 C

Worst-case heat dissipation at lower end: 273 K

Cosmic Microwave background temperature: 2.73 K

Earth black-body temperature: ~288 K

Max. radiator area without deployables: 0.0025 m<sup>2</sup>

Facing space:
* Anodized Aluminum: ε ~ 0.8 -> E = 252 W/m<sup>2</sup> -> 0.63 W per side
* Sandblasted Aluminum: ε ~ 0.3 -> E = 94.5 W/m<sup>2</sup> -> 0.24 W per side
* As-received Aluminum: ε ~ 0.05 -> E = 15.8 W/m<sup>2</sup> -> 0.04 W per side

Facing Earth:
* Anodized Aluminum: ε ~ 0.8, α ~ 0.5 -> E = 57 W/m<sup>2</sup> -> 0.1425 W per side
* Sandblasted Aluminum: ε ~ 0.3, α ~ 0.5 -> E = -100 W/m<sup>2</sup> -> -0.25 W per side
* As-received Aluminum: ε ~ 0.05, α ~ 0.3 -> E = -101 W/m<sup>2</sup> -> -0.25 W per side

## References

#### Henninger, J. H., _Solar absorptance and thermal emittance of some common spacecraft thermal-control coatings_, NASA-RP-1121, https://ntrs.nasa.gov/search.jsp?R=19840015630
* Page 10 lists emittance & absorptance of anodized aluminum
  * ε~0.8-0.88
  * α strongly on thickness and color
* Plain Al is a poor emitter and absorber

#### G. Tanda & M. Misale, _Measurement of Total Hemispherical Emittance and Specific Heat of Aluminum and Inconel 718 by a Calorimetric Technique_, J. Heat Transfer. Mar 2006, 128(3): 302-306, https://doi.org/10.1115/1.2150840
![Aluminum Cooling Rates](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/aluminum_cooling_rates.jpeg) ![Aluminum Emittance](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/aluminum_emittance.jpeg)

#### Lee, J., Kim, Y., Jung, U., and Chung, W., _Thermal conductivity of anodized aluminum oxide layer: The effect of electrolyte and temperature_, Materials Chemistry and Physics, Vol. 141(2-3), 2013, pp. 680-685, https://doi.org/10.1016/j.matchemphys.2013.05.058
![Aluminum Oxide Layer Thermal Conductivity](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/aluminum_anodize_therm_conduct.jpg)

#### https://www.digikey.com/en/articles/techzone/2010/dec/optimizing-pcb-thermal-performance-for-cree-xlamp-leds