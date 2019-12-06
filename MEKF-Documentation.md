[Zac's MEKF Notes](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/notes/MEKF%20Notes.pdf)

Different versions of the MEKF residing in 3 folders - (1) is the relevant code for the sim
1.  **GNC/MEKF/MEKF_cpp** - C++ MEKF, wrapped in pybind, to be implemented within the Simulator. Note: build this with CMake to access necessary C++ modules for sim. 
2.  **GNC/MEKF/MEKF_py** - python implementation of MEKF that can be ran independent of sim. Runs on test data from MEKF starter code
3.  **GNC/MEKF/MEKF_C** - C++ implementation of MEKF that can be ran independent of sim. Runs on test data from MEKF starter code.

**MEKF Variables:** (all are of type Eigen::MatrixXd)

         * xn - predicted state (mu_k+1|k)

         * Pn - predicted covariance (sigma_k+1|k)

         * A - linearized state transition matrix

         * W - process noise covariance

         * V - measurement noise covariance

         * rN - vector measurement in newtonian frame

         * rB - vector measurement in body frame

**MEKF Methods:**
        * predict(xk,w,dt,xn,A);

