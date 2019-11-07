# Details on the simulation used for hardware in the loop 
## Sensors
- Antenna
- Battery charge
- Sun sensor
- Magnetometer
- Gyro
## Orbit Perturbations
### Nongravitational Forces
- Aerodynamic drag
Originally we were going to use the MSISE-00 atmospheric model for grabbing densities, but this takes too long to run for hardware in the loop testing. Instead, we've grabbing a sample atmospheric density values over a range of altitudes and curve fitted a two-term exponential model: rho = 4.436e-09 * exp(-0.01895 * Alt) + 4.895e-12 * exp(-0.008471 * Alt)

    This allows for quick evaluation of density value for drag calculation, lowering the program runtime
![](https://i.imgur.com/7WSixpl.png)
- Magnetic field drag
- Solar wind drag and micrometeoroids
- Solar radiation pressure
### Third-Body Interactions
- Moon
- Sun
- Other planets
### Nonspherical Mass Distributions
- Earth's oblateness
### Relativistic Mechanics (ignore)

