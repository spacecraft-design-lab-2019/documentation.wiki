# VM Overview for GNC/FSW algorithm development
In order to have common build environments, the GNC team moved to a VM. To use this VM, you will need [VMWare software (available through the Stanford webstore).](https://stanford.onthehub.com/WebStore/ProductSearchOfferingList.aspx?srch=vmware). For Windows, this is VMWare Workstation (version 15.+). For Mac, I think it's VMFusion, but Google that to make sure.

You will also need a copy of the GNC Development VM (which has all of the software and dependencies you will need preinstalled). You can get this VM two ways.

1) Download all of the files from the [VM Google Drive folder](https://drive.google.com/drive/folders/1moZRdf9dFziT-l9fFwm065oLOJDnlNpK?usp=sharing).
2) Bother Paul DeTrempe (detrempe@stanford.edu) for a hard copy of the VM via a flashdrive.

The VM should have 3 files (1 .ovf, 1 .mf, and 1 .vmdk). Import the VM into your VM software using File>Open and then select the .ovf file when prompted. Importing will take a minute, have a coffee.

Once you power on the VM you should see a user to sign into. That user should be **Ethan LeBoeuf**. The password is "AAstanfordAA" without the quotes. This can be changed in the VM via Right Arrow in upper right>Ethan LeBoeuf>Account Settings. This VM runs Ubuntu and contains a few development tools you can use including: Sublime Text, PyCharm, and CLion. However, do NOT use CLion to build the C++ files, use CMake as instructed later in the tutorial. 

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

## Changing your GitHub user
You're going to want to change your GitHub account in the VM (otherwise every commit looks like Ethan, and we don't want to give him that). If you prefer a GUI for git, GitKraken comes preinstalled. You can open GitKraken and change your user in the upper right hand corner.

If you'll be doing all of your commits from the command line, 

## Tips
This section is designed to give each other tips for problems you have run into

* If builds are failing, try clearing out build files. This is basically all cmake files except for the CMakeLists and CMakeCache files. 
* Make sure you are in the correct folder (base level of GNC) when running the cmake commands
* A lot of functionality you might be trying to write might already exist in the repo, especially for pybind issues. Look at cpp files that have been pybound to figure out possible fixes


