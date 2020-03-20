# Overview

The goal of the groundstation is to automate many aspects of communicating with the satellite, allowing GUI control of the commands sent to and fro via radio. In addition, the ground station should be responsive to the changing needs of the satellite - which includes both uploading new commands as required and handling changes in the satellite system configuration over time. 


### Architecture 

The ground station currently uses an off-the-shelf software called Major Tom as an API and GUI. There are therefore several components of the entire ground segment. First, the radio that actually communicates with the satellite. This inputs and outputs data via serial. Second, the 'Gateway', a constantly running Python code that interprets communications from the radio, translates them into a format acceptable to Major Tom, and relays them to the Major Tom client. The third is the Major Tom client itself, which is a web application capable of presenting a broadly accessible GUI with telemetry and other data. 

### User Experience: 

Major Tom is designed to make communicating with the satellite easy and accessible. Each satellite comes with a series of commands that one can send in GUI, using buttons. There's also a simple and accessible GUI for interpreting telemetry streams, including the location of the satellite. More complex commands can be sent using a subsidiary interface. 

### Extension and Evolution

Currently the system is highly generalized because it does not have a real satellite to work with and both telemetry and command structures remain undefined. However, both of these are extensible. 

To update the telemetry format:



To update the command format: 



### Current List of Basic Commands

(Info from meeting with Hridu)

- Take a picture (maybe settings for image processing?)
- Actuate torquers (input: a dipole) 
- Change the satellite state machine state. 
- Change one of a list of configurable parameters (not yet sure how this works - if better as a single command "change parameter" or as a series of them. Depends on parameters and relative importance. 
- Push code change. This one is important!

### Goals for Future Additions

- The Major Tom GUI has the capability of assuming that the satellite is in one or more states, which can make possible different commands. It would be nice if there was a simple dashboard object that signaled what state the satellite is currently in. 
- Command to upload the SPG4
- Internal code that automates some of the basic communications architecture with the satellite - for example, resending commands until the satellite sends an awk bit. 
- Alignment of the state machine, commands and telemetry format with the actual values observed on the satellite. 
- Demonstration on real satellite hardware. 


# Getting Started Intro Guide

To get started with Major Tom, head over to https://app.majortom.cloud/missions. You will need to make an account, and possibly email the folks at Major Tom in order to get them to give you access. Try tyler@kubos.co. 

Once you have this set up, go back to Major Tom and make a new mission. Inside the mission, you'll get this interface: 

![dashboard](https://user-images.githubusercontent.com/8515996/77193352-5367ad00-6a9b-11ea-9ec3-295a8139611d.jpg)

