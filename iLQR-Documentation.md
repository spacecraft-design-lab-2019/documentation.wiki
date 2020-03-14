## Explanation of the iLQR/MILQR Algorithm

## Control Block Diagram
Red dashed lines represent C-code, everything else is in circuit-python
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/GNC_block_diagram.png)

## Design decisions / Lessons Learned

* Initially, the iLQR trajectory optimizer/ optimal controller was going to be implemented in C++ (like all the GNC algorithms). There is working C++ code for a simple iLQR implementation which can be tested on a pendulum. 