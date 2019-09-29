### System Requirements:
* Connection possible without functioning ACS (isotropic antenna)
* Link budget possible with available ground systems
* Min datarate TBD
* Target datarate TBD
* Must have no dimension larger than 40mm (not really an issue)


| Design                 | Modulation | Dimensions | Voltage | Tx Current | Rx Current | Output Power | Rx Sensitivity |
|------------------------|------------|------------|---------|------------|------------|--------------|----------------|
| OpenLST (CC1110)       | 1200GFSK   |            | 3.6V    |            |            | 20dBm        | -110 dBm
| S6C (Si4463)           | 500GFSK    |QFN         | 3.6V    |            |            | 20dBm        | -126 dBm
| Semtech SX1278         | LoRa       |QFN         |         |            |            | 20dBm        | -148 dBm 

### Links:
* https://www.planet.com/pulse/planet-openlst-radio-solution-for-cubesats/

### Design Considerations
* Isotropic vs Directional Antennas. ACS failure effects, fallback communications, antenna diversity. Dual radios?

### Open Questions
* Orbit altitude, flyover range?
* What ground systems are available?
* Minimum and target data rates
* Power budget

### ToDo
* Answer open questions
* Put together link budget