# VM Overview for GNC/FSW algorithm development
In order to have common build environments, the GNC team moved to a VM. This VM is currently located a flash drive owned by Paul DeTrempe, this will move one day but for now track him down and force him to let you download the VM file. 

To use this VM file, download VMware from Stanford software. Windows users download VMWare Workstation 15 Pro, no clue about any other users. Open this VMware and open the VM file that you saved on your computer from the flashdrive. Once you power on the VM you should see a user to sign into. That user should be **Ethan LeBoeuf**. The password is "AAstanfordAA" without the quotes. This can be changed in the VM. This VM runs Ubuntu and contains a few development tools you can use including: Sublime Text, PyCharm, and CLion. However, do NOT use CLion to build the C++ files. 

My recommended development strategy is to edit files in Sublime, and use Terminal to test changes and build the C++ files. 

## First Steps in the VM
Once you are in the VM, the first steps are to git clone the GNC and groundtruth-simulator repos into your documents folder. 

To do this open the terminal window and enter the following commands:
```
cd Documents
git clone https://github.com/spacecraft-design-lab-2019/GNC
git clone https://github.com/spacecraft-design-lab-2019/groundtruth-simulator
```
This will bring in the master branches of both repos. To change to your desired branch for both repositories I will point you to [git documentation](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html).

Once you have the repos downloaded you will want to build the pybind files in the GNC repo. To do this assuming you are in the Documents folder:
```
cd GNC
cmake .
cmake --build .
```
This will 
1. Go into the GNC folder
2. Create the build files and dependencies folder 
3. Build the files as prescribed in the [CMakeLists.txt](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/CMakeLists.txt) file

This is really all you need to do to be able to build in this repo and get working. 
## Pybind Help
For adding new pybind functions to the build, add a line to the [CMakeLists.txt](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/CMakeLists.txt) file below the pybind initialization stuff using this template:
`pybind11_add_module(<module_name> <path/to/cpp_file>)` and ensure that the following block of code is at the bottom of your cpp file. 
```cpp
PYBIND11_MODULE(<module_name>, m) {
    m.doc() = "<Module description>"; // optional module docstring

    m.def("<function name>", &<function1 name in cpp file>, "<Function doc string>");
    m.def("function name", &<function2 name in cpp file>, "<Function doc string>");
}
```
You can repeat the m.def lines for as many functions as you want public in the pybind function. 

## Tips
This section is designed to give each other tips for problems you have run into

* If builds are failing, try clearing out build files. This is basically all cmake files except for the CMakeLists and CMakeCache files. 
* Make sure you are in the correct folder (base level of GNC) when running the cmake commands
* A lot of functionality you might be trying to write might already exist in the repo, especially for pybind issues. Look at cpp files that have been pybound to figure out possible fixes


