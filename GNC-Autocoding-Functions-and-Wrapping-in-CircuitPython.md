This page gives an introduction to converting algorithms in MATLAB into CircuitPython for use onboard the spacecraft. The process goes as follows:

1) Preparing your MATLAB code
2) Using MATLAB Autocoder to generate C code
3) Making your C code work with MicroPython
4) Making your MicroPython code work with CircuitPython

## 1) Preparing your MATLAB code

## 2) Using MATLAB Autocoder to generate C code

## 3) Making your C code work with MicroPython
This section will heavily reference several files which contains the first successful wrapping of MATLAB autocoded functions in CircuitPython. Namely:
* [controller.c](https://github.com/spacecraft-design-lab-2019/circuitpython/blame/master/shared-bindings/ulab/controller.c)
* [controller.h](https://github.com/spacecraft-design-lab-2019/circuitpython/blob/master/shared-bindings/ulab/controller.h)
* [\_\_init\_\_.c] (https://github.com/spacecraft-design-lab-2019/circuitpython/blob/master/shared-bindings/ulab/__init__.c)

## 4) Making your MicroPython code work with CircuitPython