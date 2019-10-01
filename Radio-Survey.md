### Requirements:
* At least 100 mW output power
* Must handle LoRa modulation
* Must have no dimension larger than 40mm

| Design | Modulation | Dimensions | Voltage | Tx Current | Rx Current | Output Power | Rx Sensitivity | Interface | Price | Comments|
| - | - | - | - | - | - | - | - | - | - | - |
| [OpenLST (CC1110)](https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats) | 500GFSK | ~6x5 cm | - | - | - | - | - | - | - | Probably too large (20 grams). Full design files, including schematics, bill of materials, and layout are available by cloning the git repositories in the link. Too large dimensionally as well (over 40 mm dimension limit)|
| S6C (Si4463)| 500GFSK | QFN | 3.3v | - | - | 20dBm | - | - | - | - |
| LoRa (Semtech SX1278?) | LoRa | QFN | - | - | - | - | - | - | - | - |
| [Lambda62C-9S-ND](https://www.digikey.com/product-detail/en/rf-solutions/LAMBDA62C-9S/LAMBDA62C-9S-ND/9749699) | LoRa | 23x20 mm | 1.8~3.7v | 118 mA | 5.3 mA | 22 dBm | -148 dBm | SPI | - | - |
| [Semtech SX1279IMLTRT](https://www.digikey.com/product-detail/en/semtech-corporation/SX1279IMLTRT/SX1279IMLTRTCT-ND/7105567) | LoRa | 6x6 mm | 1.8~3.7 | 20-28 mA | 9.9~13.8 mA | 20 dBm | -148 dBm | SPI | - | - |
| [Advantech WISE-1510WMB](https://www.mouser.com/ProductDetail/Advantech/WISE-1510WMB-SDA1E?qs=sGAEpiMZZMuIes%252BYBRf57SFEJXj9E9gZSqyKWvy%252BEdZBCCp1bL1xwA%3D%3D) | LoRa | 22x30 mm | 3.3v | 45 mA | 27 mA | 20dBm | - | SPI I2C UART USB | - | - |
| [Semtech SX1280](https://www.semtech.com/products/wireless-rf/24-ghz-transceivers/sx1280) | 2.4 GHz LoRa | QFN & modules | - | - | - | - | - | SPI | - | - |

### Links:
* https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats/
* https://github.com/OpenLST/openlst-hw

### Questions:
* Do we want integrated circuits or individual components?
* What type of amplification is necessary? What power draw will that require and can our power budget allow for that?
* How strict is the size restriction? The current size requirements prohibit the use of the OpenLST option, which is shown in the reference material to be reliable.
* Is there a minimum frequency requirement for the radio?

### Other Considerations:
Planet’s UHF radio has been integrated and flown on 200 satellites; Planet has contacted 100% of its successfully deployed Dove CubeSats. OpenLST reliability may benefit from the flight experience and radio development expertise of Planet. According to Planet, communications subsystems contribute to at least 29% of CubeSat failures in the first 90 days on-orbit.

