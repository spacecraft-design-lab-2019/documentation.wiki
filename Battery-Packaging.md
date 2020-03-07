## Battery Wiring
* [Positive](https://www.digikey.com/short/zq31c4) and [Negative](https://www.digikey.com/short/zq317h) wire stock
  * PVDF insulation, 26AWG, 19/38 tinned copper strands, 0.86mm OD
* Alternative wire stock: [Positive](https://www.digikey.com/short/z8p5bz) and [Negative](https://www.digikey.com/short/z8p5b9)
  * ETFE insulation, 24AWG, 19/36 tinned copper strands, 0.94mm OD
* Cut off most of battery factory wires, and solder harness ends to remaining pigtails
* Connect trunk wire with branches with mid-run solder joints
* Pigtail JST-PH connector from board, adjacent to camera
* [BATTERY HARNESS WIRE LENGTHS](https://docs.google.com/spreadsheets/d/1hoo0voSpZRiNPTOF8Hclt0kdHoHBRiZgnJomFTberHY/edit?usp=sharing)

### Battery Harness rev2 (2020/03/07):
Make 2x, one for positive, one for negative
![Battery Harness rev2](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/Battery%20Harness%20rev2%20with%20Batteries.png)

### Battery Harness Drawings:
Positive:
![Battery Harness Negative](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/Battery%20Harness%20Positive%20with%20Batteries.png)
Negative:
![Battery Harness Negative](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/Structure_Mechanisms/Battery%20Harness%20Negative%20with%20Batteries.png)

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
#### D. Lisbona & T. Snee, _A review of hazards associated with primary lithium and lithium-ion batteries_, Process Safety and Environmental Protection, Volume 89, Issue 6, 2011, Pages 434-442, ISSN 0957-5820, https://doi.org/10.1016/j.psep.2011.06.022
* "Solid-Electrolyte Interface becomes unstable above 70-100C and decomposes exothermically" (Section 3, bullet 2)
* H<sub>2</sub> gas is produced at the negative terminal due to thermal effects, and can also be produced by reaction of Lithium with water if exposed (section 3.2)
* Overcharge/overvoltage is a key contributor to safety issues & degradation

#### J. Jeevarajan, _Tolerance of Li-ion Pouch Cells to Varied Space Environment Pressures_, Lithium Power and Battery Safety 2012, JSC-CN-27596, https://ntrs.nasa.gov/search.jsp?R=20130000451
* Unrestrained batteries will lose capacity drastically in vacuum
* NASA JSC has tested many batteries and confirmed capacity reduction, swelling, and changes in off-nominal safety characteristics due to vacuum exposure
* Battery cell material typically aluminum foil with Nylon 6 outer layer

#### B. McKissock, P. Loyselle, & E. Vogel, _Guidelines on Lithium-ion Battery Use in Space Applications_, NASA/TM-2009-215751, https://ntrs.nasa.gov/search.jsp?R=20090023862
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

## Calculations/Data
* Roark's Formulas for Stress & Strain, Table 11.4: Stress and Deflection in a flat rectangular plate of constant thickness
  * q = 14.7 psi = 101325 Pa
  * b ~ 40 mm
  * β = 0.75 (arbitrary proportions due to uncertain design)
  * σ = F<sub>tu</sub> = 8760 psi = 60 MPa (Windform LX 3.0)
    * t = ![t](http://chart.apis.google.com/chart?cht=tx&chl=\sqrt{\frac{\beta%20q%20b^2}{\sigma}}) = 0.0018 m
    * t = 0.0025 m = 2.5 mm (FS<sub>u</sub> = 2)
  * σ = F<sub>tu</sub> = 40000 psi = 310 MPa (Al6061-T6)
    * t = ![t](http://chart.apis.google.com/chart?cht=tx&chl=\sqrt{\frac{\beta%20q%20b^2}{\sigma}}) = 0.00063 m
    * t = 0.0086 m = 0.86 mm (FS<sub>u</sub> = 2)
  
![Flat Rect Plate Pressure](https://raw.githubusercontent.com/spacecraft-design-lab-2019/documentation/master/Structure_Mechanisms/Flat%20Rect%20Plate%20Pressure.png)

* Windform XT2.0 vs. Al6061

| Material | Density [kg/m^3] | F<sub>tu</sub> [MPa] | Tensile Modulus [GPa] | Thermal Conductivity [W\m-K] | Specific Heat Capacity [J/kg-K] | Cost, exc. processing [$ per kg] | Notes |
| -------- | ---------------- | -------------------- | --------------------- | ------------------------- | ------------------------------------ | -------------------------------- | ----- |
| Al6061-T6 | 2712.6 | 289.6 | 68.95 | 147, 20C (121, -200F; 173, 700F) | 837.4, 20C (628, -200F; 1047, 700F) | 1.74 | |
| Windform XT 2.0 | 1097 | 83.84 | 8.928 | 0.4776, 0C (0.4338, -60C; 0.4551, 60C) | 1304, 0C (1018, -60C; 1742, 60C) | 121 | |
| FR4 (G10/PCB) | 1850 | ~350 | ~20 | 0.29 (thru), 0.81 (in-plane) | ? | <$5 |  |

  * https://markets.businessinsider.com/commodities/aluminum-price
  * [MMPDS-13](https://app.knovel.com/web/toc.v/cid:kpMMPDSM92/viewerType:toc//root_slug:metallic-materials-properties/url_slug:metallic-materials-properties?b-q=mmpds&sort_on=default&b-subscription=true&b-group-by=true&b-sort-on=default&b-content-type=all_references&include_synonyms=no)