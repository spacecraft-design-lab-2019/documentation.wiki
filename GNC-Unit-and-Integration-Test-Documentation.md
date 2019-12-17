**Detumble Algorithms**
* **Location:** [detumble_algorithms.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/detumble/cpp/detumble_algorithms.cpp)
* [detumble_B_cross](https://github.com/spacecraft-design-lab-2019/GNC/blob/ba9d913a77a502485475dc25eed37a588b7d43b7/detumble/cpp/detumble_algorithms.cpp#L21)( &omega;, B, k)
  * ___Description:___ This function calculates torque for detumbling a spacecraft based on the B_cross algorithm.
  * ___Types:___ _Vector3d detumble_B_cross(Vector3d omega, Vector3d B, double k)_
  * ___Inputs:___ 
    * Angular rate, omega, 3x1 vector giving the rotation rate of the spacecraft in body coordinates [radians/second].  
    * Magnetic field, B, 3x1 vector giving the best estimate of the Earth's magnetic field, in body coordinates [nanoTesla]. 
    * B_cross gain, k, scalar giving gain relating angular rate to the appropriate torque, units work out to [kg-m^2].
  * ___Outputs:___
    * Torque, M, 3x1 vector in the body frame [N-m]. This torque opposes the angular rate vector given as an input.
  * ___Test Script/Function:___ [verify_B_cross.py](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/Simulator/verify_B_cross.py)
  * ___References:___ Avanzini and Giulietti
  * ___TODO:___ 
    * Implement dipole saturation effects on output torque. (Paul DeTrempe, 12/4/2019).
    * Find the optimal gain, k, for our system. This may end up being a bang-bang control law (i.e. maximally actuate the dipoles in the direction given by the output torque). (Paul DeTrempe, 12/4/2019).
    * Create and use matrix describing dipole arrangement in torque calculation. (Paul DeTrempe, 12/4/2019).

* [detumble_B_dot_bang_bang](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/detumble/cpp/detumble_algorithms.cpp#L70)( B_dot, max_dipoles)
  * ___Description:___ This function calculates torque for detumbling a spacecraft based on the B_dot algorithm.
  * ___Types:___ _Vector3d detumble_B_dot_bang_bang(Vector3d B_dot, Vector3d max_dipoles)_
  * ___Inputs:___ 
    * B_dot, 3x1 vector giving the time rate of change of the magnetic field, in spacecraft body coordinates, [nanoTesla/second]. It should be noted that nanoTesla/second are listed as the units here, but units of the measured magnetic field don't matter, as only the sign of the rate of change of the magnetic field is used in the bang-bang control law.
    * max_dipoles, 3x1 vector giving the maximum possible value of the magnetorquer dipole moments in each body coordinate direction [Amp-meters^2]
  * ___Outputs:___
    * M, 3x1 vector in the body frame giving the commaned magnetic dipole moment [Amp-meters^2].
  * ___Test Script/Function:___ [example_orbit_prop_detumble.py](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/example_orbit_prop_detumble.py)
  * ___References:___ Wertz, Fundamentals of Spacecraft Attitude Determination and Control, Equation 7.54

* [get_bias_estimate](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/detumble/cpp/detumble_algorithms.cpp#L117)( B_mat)
  * ___Description:___ Takes in a time history of the measured magnetic field and returns an estimate of the magnetometer bias.
  * ___Types:___ _Vector3d get_bias_estimate(MatrixXd B_mat)_
  * ___Inputs:___ 
    * B_mat, and m by 3 matrix of the time history of the magnetic field. Each row (1x3) should represent a measurement of the magnetic field as measure in the body frame [nanoTesla]. It should be noted that while nanoTesla are the units specified here, any units can be entered and the bias will be returned in the same units.
  * ___Outputs:___
    * bias, 3x1 vector of the estimate of the magnetometer bias.
  * ___Method:___ This function uses a least square fit of the parameters of an ellipsoid. The bias is estimated as the coordinates of the center of that ellipsoid. For more details, please see the references.
  * ___Test Script/Function:___ [test_detumble_algorithms.py](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/detumble/test/test_detumble_algorithms.py), verify_magnetometer_bias_estimation.py
  * ___References:___ 
    * Ellipsoid fit, MATLAB stack exchange: https://www.mathworks.com/matlabcentral/fileexchange/24693-ellipsoid-fit
    * LEAST SQUARES FITTING OF ELLIPSOID USING ORTHOGONAL DISTANCES: http://dx.doi.org/10.1590/S1982-21702015000200019 (Note, this function uses the non-iterative method described in section 4 of the listed paper).
  * ___TODO:___ Add ability to optionally return orientation and dimensions of ellipsoid for estimation of T matrix (combined scaling and misallignment errors). This was left out as it is assumed that T matrix estimation can be performed before launch and will not change on orbit. (Paul DeTrempe 12/4/2019).
    

* [get_B_dot](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/detumble/cpp/detumble_algorithms.cpp#L197)( B<sub>1</sub>, B<sub>2</sub>, &delta;t)
  * ___Description:___ Estimates the time rate of change of the magnetic field.
  * ___Types:___ _Vector3d get_B_dot(Vector3d B1, Vector3d B2, double dt)_
  * ___Inputs:___ 
    * B<sub>1</sub>, 3x1 vector of the magnetic field in the spacecraft body frame [nanoTesla]. This is the first measurement sequentially (i.e. comes before B<sub>2</sub>). Units are noted as nanoTesla here, but the function will return a rate of change with dimensions given by those of the magnetic field measurements divided by the units of the time interval [B]/[&delta;t]
    * B<sub>1</sub>, 3x1 vector of the magnetic field in the spacecraft body frame [nanoTesla]. This is the second measurement sequentially (i.e. comes after B<sub>1</sub>). 
    * &delta;t, scalar giving the time interval between the two measurements [seconds].
  * ___Outputs:___
    * B_dot, 3x1 vector of the time rate of change of the magnetic field, in spacecraft body coordinates.
  * ___Method:___ Backwards difference.
  * ___Test Script/Function:___
  * ___References:___ 
  * ___TODO:___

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

**Attitude Dynamics & Kinematics**

* **Location:** [euler_cpp.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/euler/cpp/euler_cpp.cpp)
* [get_w_dot](https://github.com/spacecraft-design-lab-2019/GNC/blob/b0521d31c3d07047a0d82aeae50cd295ddcd8aa3/euler/cpp/euler_cpp.cpp#L25)(w, M, I)
  * ___Description:___ This function takes in applied torque, inertia matrix, and the current angular velocity to find the angular acceleration.
  * ___Types:___ _Vector3d get_w_dot(Vector3d w, Vector3d M, MatrixXd I)_
  * ___Inputs:___ 
    * Angular velocity, &omega;, of the spacecraft in the BODY frame (rad/s)
    * Applied Torques, M, about the spacecraft in the BODY frame (Nm)
    * Inertia Matrix, I, about the rotation point (if the CM I should be diagonal) (kg*m^2)
  * ___Outputs:___
    * Angular Acceleration, &alpha;, of the spacecraft in the BODY frame (rad/s^2)
  * ___Method:___ Euler Equations with an applied torque.
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L106)
  * ___References:___ Wertz
* [get_q_dot](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L49)(q, w)
  * ___Description:___ This function takes in a quaternion and the current angular velocity to return the derivative of the quaternion.
  * ___Types:___ _Vector4d get_q_dot(Vector4d q, Vector3d w)_
  * ___Inputs:___ 
    * Quaternion, q, scalar first, representing a rotation from BODY to INERTIAL
    * Angular velocity, &omega;, of the spacecraft in the BODY frame (rad/s)
  * ___Outputs:___
    * qdot, derivative of the quaternion state
  * __Method:__ Kinematic equations for the quaternion
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L116)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf)
* [get_attitude_derivative](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L70)(x, M, I)
  * ___Description:___ This function takes in the current state, applied torques, and inertia matrix to return the derivative of the state.
  * ___Types:___ _VectorXd get_attitude_derivative(VectorXd x, Vector3d M, MatrixXd I)_
  * ___Inputs:___ 
    * State, x, x[0:3] is quaternion, x[4:7] is the angular velocity (rad/s)
    * Applied Torques, M, about the spacecraft in the BODY frame (Nm)
    * Inertia Matrix, I, about the rotation point (if the CM I should be diagonal) (kg*m^2)
  * ___Outputs:___
    * xdot, derivative of the state
  * __Method:__ Kinematic equations for the quaternion and Euler equations for the angular velocity. Uses the two functions above.
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/test/test_euler_quat.py#L125)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf) and Wertz
* [Lq](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L99)(q)
  * ___Description:___ This function takes in a quaternion and returns the left multiply matrix for quaternion multiplication
  * ___Types:___ _MatrixXd Lq(Vector4d q)_
  * ___Inputs:___ 
    * Quaternion, q, scalar first, representing a rotation from BODY to INERTIAL
  * ___Outputs:___
    * L, left matrix multiply
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L116)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf)
* [Rq](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L121)(q)
  * ___Description:___ This function takes in a quaternion and returns the right multiply matrix for quaternion multiplication
  * ___Types:___ _MatrixXd Rq(Vector4d q)_
  * ___Inputs:___ 
    * Quaternion, q, scalar first, representing a rotation from BODY to INERTIAL
  * ___Outputs:___
    * R, right matrix multiply
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L116)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf)
* [hat](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L143)(w)
  * ___Description:___ Takes in vector (3x1) and returns the skew symmetric matrix
  * ___Types:___ _MatrixXd hat(Vector3d w)_
  * ___Inputs:___ 
    * Vector, w, 3x1 vector
  * ___Outputs:___
    * A, skew symmetric matrix
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L20)
  * __References:__ Linear Algebra
* [rotate_vec](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L164)(xb, q)
  * ___Description:___ This function takes in a quaternion and a vector (3x1) in the BODY frame and rotates it to the INERTIAL frame
  * ___Types:___ _Vector3d rotate_vec(Vector3d xb, Vector4d q)_
  * ___Inputs:___ 
    * Quaternion, q, scalar first, representing a rotation from BODY to INERTIAL
    * Vector, xb, vector in BODY frame
  * ___Outputs:___
    * Vector, xi, vector in INERTIAL frame
  * __Method:__ Quaternion rotation using Left and Right matrices
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L20)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf)
* [get_inverse_quaternion](https://github.com/spacecraft-design-lab-2019/GNC/blob/1b6db8e91bab2b6d2740ddca3fdec6da1965df82/euler/cpp/euler_cpp.cpp#L176)(q)
  * ___Description:___ This function takes in a quaternion and returns the inverse quaternion
  * ___Types:___ _Vector4d get_inverse_quaternion(Vector4d q)_
  * ___Inputs:___ 
    * Quaternion, q, scalar first, representing a rotation from BODY to INERTIAL
  * ___Outputs:___
    * Quaternion, qinv, scalar first, inverse of q, representing a rotation from INERTIAL to BODY
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/45639c6aa208850711f67800e499f6ac55704c5f/euler/test/test_euler_quat.py#L79)
  * __References:__ [Zac's Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/Attitude%20Notes.pdf)

**Magnetic Field Models**
* **Location:** [magnetic_field.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/magnetic_field_models/cpp/magnetic_field.cpp)
* get_magnetic_field(lat, lon, alt, year, order)
  * Inputs:latitude (east), longitude, altitude (in km), year (must be at least 2015 and can use decimals), and order (degree of model)
  * Outputs: Magnetic field vector in NED (North, East, Down) coordinate frame
  * Test Script/Function: [test_mag_field.py](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/magnetic_field_models/test/test_mag_field.py)
  * ___References:___ 
    * MATLAB inspiration for model: https://www.mathworks.com/matlabcentral/fileexchange/34388-international-geomagnetic-reference-field-igrf-model?s_tid=mwa_osa_a
* get_P_coefficients(x, order)
  * Inputs: x = cos(co-latitude), order
  * Outputs: legendre polynomials
* get_Pd_coefficients(P, x, order)
  * Inputs: legengre polynomials, x = cos(co-latitude), order
  * Outputs: derivative of legendre polynomials
* get_g_coefficients, get_h_coefficients, get_g_sv_coefficients, get_h_sv_coefficients
  * Inputs: None
  * Outputs: igrf coefficients up to order 10
    * ___References:___ 
     * Can download excel spreadsheet here: https://www.ngdc.noaa.gov/IAGA/vmod/igrf.html

**Sun Functions**
* **Location:** [sun_utils.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/util_funcs/cpp/sun_utils.cpp)
* [sun_position](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/sun_utils.cpp#L25)(MJD)
  * ___Description:___ This function takes in a MJD and returns the position of the Sun in ECI
  * ___Types:___ _VectorXd sun_position(double MJD)_
  * ___Inputs:___ 
    * MJD, mean Julian date
  * ___Outputs:___
    * r, Sun position in ECI frame
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_sun_functions.py#L18)
  * __References:__ Montenbruck and Gill
* [sat_sun_vect](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/sun_utils.cpp#L25)(r, MJD)
  * ___Description:___ This function takes in the position of the satellite in ECI and a MJD to return the unit vector from the satellite to the Sun in ECI.
  * ___Types:___ _VectorXd sat_sun_vect(VectorXd r, double MJD)_
  * ___Inputs:___ 
    * r, position of the satellite in ECI
    * MJD, mean Julian date
  * ___Outputs:___
    * r, unit vector from the satellite to the Sun in ECI
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_sun_functions.py#L32)
  * __References:__ Montenbruck and Gill

**Frame Conversion Functions**
* **Location:** [frame_conversions.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/util_funcs/cpp/frame_conversions.cpp)
* [eci2ecef](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/frame_conversions.cpp#L22)(GMST)
  * ___Description:___ Rotation matrix from ECI to ECEF coordinates given the GMST
  * ___Types:___ _MatrixXd eci2ecef(double GMST)_
  * ___Inputs:___ 
    * GMST, Greenwich Mean Sidereal Time, (rad) (0, 2&pi;)
  * ___Outputs:___
    * R, rotation matrix from ECI to ECEF
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_frame_conversions.py#L17)
  * __References:__ Rotation matrix about z-axis
* [ecef2enu](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/frame_conversions.cpp#L38)(lat, lon)
  * ___Description:___ Rotation matrix from ECEF to ENU coordinates given the lat and long of the satellite
  * ___Types:___ _MatrixXd ecef2enu(double lat, double lon)_
  * ___Inputs:___ 
    * lat, geocentric latitude, in radians
    * lon, longitude, in radians
  * ___Outputs:___
    * R, rotation matrix from ECEF to ENU frame
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_frame_conversions.py#L37)
  * __References:__ Derived
* [ecef2lla](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/frame_conversions.cpp#L60)(r)
  * ___Description:___ Gives longitude, latitude, and altitude from ECEF position vector
  * ___Types:___ _(double, double, double) ecef2lla(Vector3d r)_
  * ___Inputs:___ 
    * r, position vector in ECEF
  * ___Outputs:___
    * lat, geocentric latitude, (rad)
    * lon, longitude, (rad)
    * alt, altitude (km)
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_frame_conversions.py#L55)
  * __References:__ Derived

**Time Functions**
* **Location:** [time_functions.cpp](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/util_funcs/cpp/time_functions.cpp)
* [MJD2GMST](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/time_functions.cpp#L42)(MJD)
  * ___Description:___ Gives the GMST from the MJD
  * ___Types:___ _double MJD2GMST(double MJD)_
  * ___Inputs:___ 
    * MJD, mean Julian date
  * ___Outputs:___
    * GMST, Greenwich Mean Sidereal Time (rad)
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_time_functions.py#L58)
  * __References:__ Monetenbruck and Gill
* [date2MJD](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/time_functions.cpp#L65)(M, D, Y, HH, MM, SS)
  * ___Description:___ Takes in the current date and time and returns the MJD
  * ___Types:___ _double date2MJD(int M, int D, int Y, int HH, int MM, double SS)_
  * ___Inputs:___ 
    * M, month
    * D, day
    * Y, year
    * HH, hour
    * MM, minute
    * SS, second (can be fractional)
  * ___Outputs:___
    * MJD, mean Julian date
  * __Method:__ N/A
  * ___Test Script/Function:___ [Test](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/test/test_time_functions.py#L17)
  * __References:__ Monetenbruck and Gill
* [valid_date](https://github.com/spacecraft-design-lab-2019/GNC/blob/717d801eb564b06f1053e6f65b56352924d5cbb6/util_funcs/cpp/time_functions.cpp#L108)(M, D, Y, HH, MM, SS)
  * ___Description:___ Takes in the current date and time and returns whether it is valid or not
  * ___Types:___ _bool valid_date(int M, int D, int Y, int HH, int MM, double SS)_
  * ___Inputs:___ 
    * M, month
    * D, day
    * Y, year
    * HH, hour
    * MM, minute
    * SS, second (can be fractional)
  * ___Outputs:___
    * flag, whether it is valid (1) or invalid (0) date
  * __Method:__ N/A
  * ___Test Script/Function:___ Not currently testedd due to how asserts work in C++. It just ends the program so a different use will need to be implemented
  * __References:__ N/A

