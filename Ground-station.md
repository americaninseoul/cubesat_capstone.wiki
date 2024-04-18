## Overview

The ground station is a computer designed for collecting data from the antenna that communicates with the satellite. Its operating system runs on Fedora 32 and retains some information from previous CubeSats. The computer has been in use for awhile, so it's unclear whether we are allowed to perform an upgrade. The computer was disconnected from the network, and we had to ask for help to activate the network port as some of the things we plan to do will require it to be connected to the network. 

## Ideas 

* Create an image of the operating system and deploy it on a virtual machine (VM) to assess its reaction to changes. 
* Conduct a vulnerability scan using open-source tools such as OpenVas.
* Implementing necessary security measures without interfering with its functionality with the CubeSat.
* Providing detailed documentation for the future teams that will be involved with this project. 

## Tools

For scanning the ground station, we used [OpenSCAP](https://www.open-scap.org/download/). 
For creating a backup, we used rsync and the dd command.