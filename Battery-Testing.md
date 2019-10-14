## BOM (not all items listed, need to reduce)
| Item | Price | Qty | Vendor | In Stock? | Description |
| - | - | - | - | - | - |
| [AdaFruit 3898](https://www.digikey.com/products/en?keywords=adafruit%203898) | $6.95 | 8-10 | DigiKey | Y | Li-Poly battery cell, 3.7V, 400mAh |
| [SparkFun PRT-12711](https://www.digikey.com/products/en?keywords=PRT-12711) | $15.95 | 1 | DigiKey | Y | Li-Poly battery charger board with in + output ports, 100mA or 500mA |
| [SparkFun PRT-13777](https://www.digikey.com/products/en?keywords=PRT-13777) | $19.95 | 1 | DigiKey | Y | Li-Poly battery manager board with sensing for battery voltage & current (helpful for discharge cycle) |
| [SkyRC iMAX B6AC V2](https://www.pololu.com/product/2588) | $59.95 | 1 | Pololu | Y | Battery balance charger/discharger, adjustable in & out current & voltage [mfg. link](https://www.skyrc.com/iMAX_B6AC_V2_Charger) \| [Amazon link](https://www.amazon.com/SKYRC-LiIon-Battery-Charger-Discharger/dp/B01MZ1ZZ7Z) |
| [95947A004](https://www.mcmaster.com/95947a004) | $0.59 | 8 | McMaster-Carr | Y | Aluminum Female Threaded Standoff, M3, 8mm lg |
| [91290A110](https://www.mcmaster.com/91290a110) | $8.92/100 | ? | McMaster-Carr | Y | Black-Oxide Alloy Steel Socket Head Screw, M3, 5mm lg |
| [89015K171](https://www.mcmaster.com/89015k171) | $5.46 | 1? | McMaster-Carr | Y | 6061 Aluminum Sheet, .05" x 2" x 24" per AMS 4027 |
| [Diligent 240-080](https://www.digikey.com/product-detail/en/digilent-inc/240-080/1286-1099-ND/5418219) | $9.99 | 1? | DigiKey | Y | K-Type Thermocouple, bare wire end, 1m leads |

* batteries
* battery charger/discharger
  * balancing circuit?
  * combined charge/discharge would be nice
* thermocouple / thermistor / RTD / some sensor for battery packs
  * fit between sandwiched cells
* battery "shielding"/clamp/restraint
  * Al6061 sheet (any Al sheet will do), 1-1.5mm thickness (battery shielding calcs show FS 1 at .63 mm with t<sup>2</sup> scaling) - https://www.mcmaster.com/9015t191
    * ends of battery stack - 4 holes for screws
    * middle of battery stack - no holes? tabs for heat conduction to heatsink?
  * standoffs to set spacing of end plates
    * alternatively, spacers to use with long screws?
    * for 4x AdaFruit 3898 (37x17.5x8.2mm), assuming battery pack of 4x2, will need ~33mm standoffs (or ~37mm with plates between each battery for heat transfer
  * screws
    * M2? M3?
    * socket head cap screws or rounded head screws - socket head has bigger hex, easier to work with
    * McMaster-Carr

## Test Plan:
* Secure cells in "shielding"/clamp/restraint
* Place battery pack in [vacuum chamber](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Vacuum-Chamber)
* Cycle at rated current capability & observe performance after __ cycles
  * use battery charger "out" port to connect to resistive load / discharge tester

## References:
* [Battery Shielding](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Battery-Shielding)
* [Battery Survey](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Battery-Survey)