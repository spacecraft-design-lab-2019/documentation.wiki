### Requirements:
* At least 100 mW output power
* Must handle LoRa modulation
* Must have no dimension larger than 40mm

| Design | Modulation | Dimensions | Voltage | Tx Current | Rx Current | Output Power | Rx Sensitivity | Link |
|--------|------------|------------|---------|------------|------------|--------------|----------------|------|
| OpenLST (CC1110) | 500GFSK | - | - | - | - | -  | - |
| S6C (Si4463)| 500GFSK | QFN | 3.3v | - | - | 20dBm | - |
| LoRa (Semtech SX1278?) | LoRa |QFN | - | - | - | - | - | 
| Lambda62C-9S-ND | LoRa | 23 x 20 mm | 1.8 ~ 3.7v | 118 mA | 5.3 mA | 22 dBm | -148 dBm |[LAMBDA62C-9S ](https://www.digikey.com/product-detail/en/rf-solutions/LAMBDA62C-9S/LAMBDA62C-9S-ND/9749699)| 

### Links:
* https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats/
* https://github.com/OpenLST/openlst-hw