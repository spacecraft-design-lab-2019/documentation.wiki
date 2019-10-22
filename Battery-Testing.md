## BOM
| Item | Price | Qty | Vendor | In Stock? | Description |
| - | - | - | - | - | - |
| [AdaFruit 3898](https://www.digikey.com/short/pnr22v) | $6.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 400mAh |
| [AdaFruit 2750](https://www.digikey.com/short/pnr2wb) | $6.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 350mAh |
| [AdaFruit 1570](https://www.digikey.com/short/pnr20m) | $5.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 105mAh |
| [AdaFruit 1317](https://www.digikey.com/short/pnrwcn) | $5.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 150mAh |
| ~~[Diligent 240-080](https://www.digikey.com/product-detail/en/digilent-inc/240-080/1286-1099-ND/5418219)~~ | ~~$9.99~~ | ~~1?~~ | ~~DigiKey~~ | ~~Y~~ | ~~K-Type Thermocouple, bare wire end, 1m leads~~ |
| [Ametherm PANR 103395-408](https://www.digikey.com/product-detail/en/ametherm/PANR-103395-408/570-1066-ND/1765765) | $2.68 | 1? | DigiKey | Y | NTC Thermistor, 10kOhm, 6" leads |
| [89015K171](https://www.mcmaster.com/89015k171) | $5.46 | 1 | McMaster-Carr | Y | 6061 Aluminum Sheet, .05" x 2" x 24" per AMS 4027 |
| [93295A090](https://www.mcmaster.com/93295A090) | $0.51 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 4mm lg (for 1570/1317 batt test) |
| [93295A094](https://www.mcmaster.com/93295A094) | $0.53 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 6mm lg (for 2750 batt test) |
| [93295A096](https://www.mcmaster.com/93295A096) | $0.57 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 8mm lg (for 3898 batt test) |
| [92095A183](https://www.mcmaster.com/92095a183) | $4.00/100pk | 1pk | McMaster-Carr | Y | Button Head Hex Drive Screw 18-8 Stainless Steel, M3x0.50, 12mm lg |
| [91828A211](https://www.mcmaster.com/91828a211) | $5.55/100pk | 1pk | McMaster-Carr | Y | 18-8 Stainless Steel Hex Nut, M3x0.50 |
| [SparkFun PRT-10474](https://www.digikey.com/short/pn0d1h) | $1.50/pr | 6pr | DigiKey | Y | XT60 Connectors - Male/Female Pair |
| [Qualtek 3021056-01M](https://www.digikey.com/short/pn00zq) | $2.57 | 2 | DigiKey | Y | USB 2.0 A cable, M-F, 1m |
| [PHR-2](https://www.digikey.com/products/en?mpart=PHR-2&v=455) | $0.10 | 20 | DigiKey | Y | JST-PH 2mm battery connector |
| TOTAL | $178.39 | | | |

~~| [SparkFun PRT-12711](https://www.digikey.com/products/en?keywords=PRT-12711) | $15.95 | 1 | DigiKey | Y | Li-Poly battery charger board with in + output ports, 100mA or 500mA |~~

~~| [SparkFun PRT-13777](https://www.digikey.com/products/en?keywords=PRT-13777) | $19.95 | 1 | DigiKey | Y | Li-Poly battery manager board with sensing for battery voltage & current (helpful for discharge cycle) |~~

~~| [SkyRC iMAX B6AC V2](https://www.pololu.com/product/2588) | $59.95 | 1 | Pololu | Y | Battery balance charger/discharger, adjustable in & out current & voltage [mfg. link](https://www.skyrc.com/iMAX_B6AC_V2_Charger) \| [Amazon link](https://www.amazon.com/SKYRC-LiIon-Battery-Charger-Discharger/dp/B01MZ1ZZ7Z) |~~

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