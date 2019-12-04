**Detumble Algorithms**
* **Location:** detumble_algorithms.cpp
* detumble_B_cross
  * Inputs: 
    * Angular rate, omega, 3x1 vector giving the rotation rate of the spacecraft in body coordinates [radians/second].  
    * Magnetic field, B, 3x1 vector giving the best estimate of the Earth's magnetic field, in body coordinates [nanoTesla]. 
    * B_cross gain, k, scalar giving gain relating angular rate to the appropriate torque, units work out to [kg-m^2].
  * Outputs:
    * Torque, M, in body frame [N-m]. This torque opposes the angular rate vector given as an input.
  * Test Script/Function:
  * TODO: 
    * Implement dipole saturation effects on output torque. 
    * Find the optimal gain, k, for our system. This may end up being a bang-bang control law (i.e. maximally actuate the dipoles in the direction given by the output torque).
* detumble_B_dot
  * Inputs:
  * Outputs:
  * Test Script/Function:
* detumble_B_dot_bang_bang
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_bias_estimate
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_B_dot
  * Inputs:
  * Outputs:
  * Test Script/Function:

**Orbit Propagation**
* **Location:** detumble_algorithms.cpp
* get_orbit_pos
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_orbit_state
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_orbit_magnetic
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_B_field_at_point
  * Inputs:
  * Outputs:
  * Test Script/Function:

** Attitude Dynamics & Kinematics **
* **Location:** euler_cpp.cpp
* get_w_dot
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_q_dot
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_attitude_derivative
  * Inputs:
  * Outputs:
  * Test Script/Function:
* Lq
  * Inputs:
  * Outputs:
  * Test Script/Function:
* Rq
  * Inputs:
  * Outputs:
  * Test Script/Function:
* hat
  * Inputs:
  * Outputs:
  * Test Script/Function:
* rotate_vec
  * Inputs:
  * Outputs:
  * Test Script/Function:
* get_inverse_quaternion
  * Inputs:
  * Outputs:
  * Test Script/Function:
