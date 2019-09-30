### Requirements:
* At least 100 mW output power
* Must handle LoRa modulation
* Must have no dimension larger than 40mm

| Design | Modulation | Dimensions | Voltage | Tx Current | Rx Current | Output Power | Rx Sensitivity | Interface | Price | Link | Comments|
| - | - | - | - | - | - | - | - | - | - | - | - |
| [OpenLST (CC1110)](https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats) | 500GFSK | ~6x5 cm | - | - | - | - | - | - | - | - | Probably too large (20 grams). Full design files, including schematics, bill of materials, and layout are available by cloning the git repositories in the link.|
| S6C (Si4463)| 500GFSK | QFN | 3.3v | - | - | 20dBm | - | - |
| LoRa (Semtech SX1278?) | LoRa |QFN | - | - | - | - | - | - |
| Lambda62C-9S-ND | LoRa | 23x20 mm | 1.8~3.7v | 118 mA | 5.3 mA | 22 dBm | -148 dBm | SPI | - | [LAMBDA62C-9S ](https://www.digikey.com/product-detail/en/rf-solutions/LAMBDA62C-9S/LAMBDA62C-9S-ND/9749699)| 
| Semtech SX1279IMLTRT | LoRa | 6x6 mm | 1.8~3.7 | 20-28 mA | 9.9~13.8 mA | 20 dBm | -148 dBm | SPI | - | [Semtech SX1279IMLTR](https://www.digikey.com/product-detail/en/semtech-corporation/SX1279IMLTRT/SX1279IMLTRTCT-ND/7105567) |
| Advantech WISE-1510WMB | LoRa | 22x30 mm | 3.3v | 45 mA | 27 mA | 20dBm | - | SPI I2C UART USB | - |[Advantech WISE-1510WMB-SDA1E](https://www.mouser.com/ProductDetail/Advantech/WISE-1510WMB-SDA1E?qs=sGAEpiMZZMuIes%252BYBRf57SFEJXj9E9gZSqyKWvy%252BEdZBCCp1bL1xwA%3D%3D |

### Links:
* https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats/
* https://github.com/OpenLST/openlst-hw

### Questions:
* Do we want integrated circuits or individual components?