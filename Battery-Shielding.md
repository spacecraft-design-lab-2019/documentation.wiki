## Battery Chemicals
### [SparkFun PRT-13854 (DataPower DTP603443)](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Battery-Survey#batteries-surveyed)
| Chemical | Formula | Weight % | CAS No. | Notes |
| -------- | ------- | -------- | ------- | ----- |
| Lithium Cobalt Oxide| LiCoO<sub>2</sub> | 35 | 12190-79-3 | positive electrode |
| Lithium Hexafluorophosphate | LiPF<sub>6</sub> | 12 | 21324-40-3 | electrolyte |
| Aluminum Foil | Al | 10 | 7429-90-5 | |
| Graphite Powder | C | 25 | 7782-42-5 | |
| Copper | Cu | 15 | 7440-50-8 | |
| [Other] | | 3 | | |

## References
D. Lisbona & T. Snee, _A review of hazards associated with primary lithium and lithium-ion batteries_, Process Safety and Environmental Protection, Volume 89, Issue 6, 2011, Pages 434-442, ISSN 0957-5820, https://doi.org/10.1016/j.psep.2011.06.022
* "Solid-Electrolyte Interface becomes unstable above 70-100C and decomposes exothermically" (Section 3, bullet 2)
* H<sub>2</sub> gas is produced at the negative terminal due to thermal effects, and can also be produced by reaction of Lithium with water if exposed (section 3.2)
* Overcharge/overvoltage is a key contributor to safety issues & degradation

J. Jeevarajan, _Tolerance of Li-ion Pouch Cells to Varied Space Environment Pressures_, Lithium Power and Battery Safety 2012, JSC-CN-27596, https://ntrs.nasa.gov/search.jsp?R=20130000451
* Unrestrained batteries will lose capacity drastically in vacuum
* NASA JSC has tested many batteries and confirmed capacity reduction, swelling, and changes in off-nominal safety characteristics due to vacuum exposure

B. McKissock, P. Loyselle, & E. Vogel, _Guidelines on Lithium-ion Battery Use in Space Applications_, NASA/TM-2009-215751, https://ntrs.nasa.gov/search.jsp?R=20090023862
* Capacity is adversely affected by:
  * high storage temperatures
  * high state-of-charge during storage
  * higher discharge rates
  * low temperature during charging
  * stand time between charge and discharge
  * operation at temperatures either lower or higher than the cell optimum temperature
* Voltage typically is lower and decreases faster with increased discharge rates and longer cycle life
* Higher discharge currents cause:
  * Decreased capacity, voltage, and life
  * increased IR losses and heating
  * more rapid decrease in voltage during the discharge
* Very long discharge periods (i.e. low currents) can cause chemical deterioration that would reduce the capacity
* Higher charge currents cause less capacity to be restored, as well as increased heating
* For most Li-ion batteries the optimum temperature is between 20 and 40°C

## Notes
* Primary purpose of "shielding" should be to apply 1 atm of pressure to the battery stack, to minimize effect of vacuum exposure
* Secondary purpose of "shielding" should be thermal conduction away from battery cells to keep temp below 70C
  * Maybe use sheetmetal Aluminum for shielding box instead of Windform - far greater modulus will help support pressure loads (~9 GPa vs ~70 GPa)
* Windform vs. Aluminum sheetmetal for battery box - sheetmetal better for heat transfer
* Roark's Formulas for Stress & Strain, Table 11.4: Stress and Deflection in a flat rectangular plate of constant thickness
  * q = 14.7 psi = 101325 Pa
  * b ~ 40 mm
  * β = 0.75 (arbitrary proportions due to uncertain design)
  * σ = F<sub>tu</sub> = 8760 psi = 60 MPa (Windform LX 3.0)
    * t = ![t](http://chart.apis.google.com/chart?cht=tx&chl=\sqrt{\frac{\beta%20q%20b^2}{\sigma}}) = 0.00142 m
  * σ = F<sub>tu</sub> = 40000 psi = 310 MPa (Al6061-T6)
    * t = ![t](http://chart.apis.google.com/chart?cht=tx&chl=\sqrt{\frac{\beta%20q%20b^2}{\sigma}}) = 0.00063 m
  
![Flat Rect Plate Pressure](https://raw.githubusercontent.com/spacecraft-design-lab-2019/documentation/master/Structure_Mechanisms/Flat%20Rect%20Plate%20Pressure.png)