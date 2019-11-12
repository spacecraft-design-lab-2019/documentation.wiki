## Log:
* 11/11/19 13:00
  * Soldered XT60 connector to AdaFruit 1317
  * measured voltage 3.78 V
  * Want to charge at "quick charge" rate, 30mA, but min. charger output for [iSDT D2](https://www.getfpv.com/isdt-d2-smart-balance-charger.html) is 100mA
    * AdaFruit says to charge at 100mA on their website, and does not sell a charger capable of the rated charge current on the cell datasheets
    * Will charge at 100mA for "wear-in" cycles since we have no alternative, and follow test plan otherwise
  * Charged 70mAh in 47min
  * Wait 30min before discharge according to datasheet
  * Discharge at 100mA, lowest charger can do (max rated discharge for batteries is 1C5)
    * Charger only allows discharge between 3.2V and 3.4V, picking 3.3V
  * Discharged 128mAh in 1h40min

## Test Plan:
#### Wear-In
* Cycle batteries at ambient pressure 10x, at rated charge & discharge currents
* Monitor temperature throughout, abort if T > 40C
* Check battery capacity after wear-in

### Cycle Testing
#### Vacuum Cycle
* Secure cells in "shielding"/clamp/restraint
* Cycle once in vacuum (discharge -> charge) at rated current
* Monitor temperature throughout, abort if T > 40C
* Recheck capacity, look for any bulging, visible damage, etc.
#### Ambient Cycle
* Cycle once at ambient pressure at rated current
* Monitor temperature throughout, abort if T > 40C
* Recheck capacity, look for any bulging, visible damage, etc.
#### Vacuum Multi-Cycle
* Cycle 10x in vacuum at rated current and recheck capacity
* Monitor temperature throughout, abort if T > 40C
* Recheck capacity, look for any bulging, visible damage, etc.
#### Ambient Cycle
* Cycle once at ambient pressure at rated current
* Monitor temperature throughout, abort if T > 40C
* Recheck capacity, look for any bulging, visible damage, etc.

### Destructive Testing
#### Vacuum Unrestrained Cycle
* Wear-in at ambient pressure
* Cycle once in vacuum without shielding/restraint
  * Monitor temperature throughout, abort if T > 40C
* Recheck capacity, look for any bulging, visible damage, etc.
#### Overcharge
* Wear-in at ambient pressure
* Start with nominal charge current, nominal discharge current
* Increase charge current by 0.1C each cycle until failure
* Repeat in vacuum with/without restraint
#### Fast Discharge
* Wear-in at ambient pressure
* Start with nominal charge current, nominal discharge current
* Increase discharge current by 0.1C each cycle until failure
* Repeat in vacuum with/without restraint

### Retention Testing
* Wear-in at ambient pressure
* Charge nominally, allow to rest for 1 week
  * Ambient
  * Vacuum
* Check retained capacity
* Recharge nominally and check total capacity

### Thermal Measurement Comparison
* Use both thermocouple and thermistor for temp. measurement wherever possible
* Cross-check output of each transducer
* Compare thermistor/thermocouple placement in different locations on battery "sandwich" during wear-in testing

## Test Result Analysis
* Battery Temperature readings
  * Use battery temp. readings and approximate values for emissivity/absorptivity of bell jar and battery to estimate battery thermal efficiency during charge/discharge
  * Compare wear-in cycles to vacuum cycles, etc.
* Estimated total life and capacity loss with use
* Visible/obvious physical damage


## References:
* [Battery Shielding](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Battery-Shielding)
* [Battery Survey](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Battery-Survey)
* [Vacuum Chamber](https://github.com/spacecraft-design-lab-2019/documentation/wiki/Vacuum-Chamber)

## BOM
| Item | Price | Qty | Vendor | In Stock? | Description |
| - | - | - | - | - | - |
| [AdaFruit 3898](https://www.digikey.com/short/pnr22v) | $6.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 400mAh |
| [AdaFruit 2750](https://www.digikey.com/short/pnr2wb) | $6.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 350mAh |
| [AdaFruit 1570](https://www.digikey.com/short/pnr20m) | $5.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 105mAh |
| [AdaFruit 1317](https://www.digikey.com/short/pnrwcn) | $5.95 | 5 | DigiKey | Y | Li-Poly battery cell, 3.7V, 150mAh |
| ~~[Diligent 240-080](https://www.digikey.com/product-detail/en/digilent-inc/240-080/1286-1099-ND/5418219)~~ | ~~$9.99~~ | ~~1?~~ | ~~DigiKey~~ | ~~Y~~ | ~~K-Type Thermocouple, bare wire end, 1m leads~~ |
| [Ametherm PANR 103395-408](https://www.digikey.com/product-detail/en/ametherm/PANR-103395-408/570-1066-ND/1765765) | $2.68 | 2 | DigiKey | Y | NTC Thermistor, 10kOhm, 6" leads |
| [89015K171](https://www.mcmaster.com/89015k171) | $5.46 | 1 | McMaster-Carr | Y | 6061 Aluminum Sheet, .05" x 2" x 24" per AMS 4027 |
| [93295A090](https://www.mcmaster.com/93295A090) | $0.51 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 4mm lg (for 1570/1317 batt test) |
| [93295A094](https://www.mcmaster.com/93295A094) | $0.53 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 6mm lg (for 2750 batt test) |
| [93295A096](https://www.mcmaster.com/93295A096) | $0.57 | 8 | McMaster-Carr | Y | Zinc-Plated Brass Unthreaded Spacers, M3, 8mm lg (for 3898 batt test) |
| [92095A183](https://www.mcmaster.com/92095a183) | $4.00/100pk | 1 | McMaster-Carr | Y | Button Head Hex Drive Screw 18-8 Stainless Steel, M3x0.50, 12mm lg |
| [91828A211](https://www.mcmaster.com/91828a211) | $5.55/100pk | 1 | McMaster-Carr | Y | 18-8 Stainless Steel Hex Nut, M3x0.50 |
| [SparkFun PRT-10474](https://www.digikey.com/short/pn0d1h) | $1.50 | 6 | DigiKey | Y | XT60 Connectors - Male/Female Pair |
| [Qualtek 3021056-01M](https://www.digikey.com/short/pn00zq) | $2.57 | 2 | DigiKey | Y | USB 2.0 A cable, M-F, 1m |
| [PHR-2](https://www.digikey.com/products/en?mpart=PHR-2&v=455) | $0.10 | 20 | DigiKey | Y | JST-PH 2mm battery connector |
| TOTAL | $178.39 | | | |

~~| [SparkFun PRT-12711](https://www.digikey.com/products/en?keywords=PRT-12711) | $15.95 | 1 | DigiKey | Y | Li-Poly battery charger board with in + output ports, 100mA or 500mA |~~

~~| [SparkFun PRT-13777](https://www.digikey.com/products/en?keywords=PRT-13777) | $19.95 | 1 | DigiKey | Y | Li-Poly battery manager board with sensing for battery voltage & current (helpful for discharge cycle) |~~

~~| [SkyRC iMAX B6AC V2](https://www.pololu.com/product/2588) | $59.95 | 1 | Pololu | Y | Battery balance charger/discharger, adjustable in & out current & voltage [mfg. link](https://www.skyrc.com/iMAX_B6AC_V2_Charger) \| [Amazon link](https://www.amazon.com/SKYRC-LiIon-Battery-Charger-Discharger/dp/B01MZ1ZZ7Z) |~~