# Small Enterprise Hardware -> Packet Tracer Lab
## Overview
This lab involved configuring multilayer switches and PCs to mimic a small enterprise. The switches had multiple VLANs that were meant to connect with one another. 


## New Cisco Commands
* This lab involved using a few new and old commands. They are as follows:
* Hostname - `configure`, then hit enter, then `hostname NEW_HOSTNAME`
* Saving config - copy run start

## Setting up VLANs
* This involved a series of commands, but it shouldn't be too difficult. Follow the steps below as needed:
* Creating a VLAN - `conf t`, then `vlan X`, where X is the number for that vlan
* Naming VLAN X - Immediately after previous step, `name NAME_OF_VLAN`
* Setting VLAN as an interface - `interface vlan X`, then `ip address IP.ADDRESS.GOES.HERE SUBNET.MASK.GOES.HERE`
* Trunking - `switchport trunking encapsulation dot1q`, then `interface FASTorGIGABITEthernetX/Y`, then `switchport mode trunk`, then `switchport trunk allowed vlan A,B` where A and B are VLAN numbers you want available

## Troubleshooting
* My group had an issue with the hardware portion of this lab. One of the multilayer switches was not operating properly after we turned it on. We decided to reset it using the following steps:
1. Hold the "mode" button and power on the switch (plug it in)
2. After about 15 seconds you should see output similar to:
`The system has been interrupted prior to initializing the
flash filesystem.  The following commands will initialize
the flash filesystem, and finish loading the operating
system software:
flash_init
load_helper
boot
switch:`
3. You are now in recovery mode.  You will need to mount "flash" so you can work with the config files
type the command "flash_init"  - this will initialize (aka mount) the flash file system
4. Once initialized, you should be able to use "dir flash:" to see the contents of flash
5. From here, you can delete the configuration (config.text) and the vlan database (vlan.dat) using the following commands:
del flash:config.text
del flash:vlan.dat
NOTE: on Catalyst Switches, these are synched with the configuration files in NVRAM - deleting them here will cause the switch to boot without a startup-config.  So it will boot to the factory-fresh default config
6. Type "boot" and the switch will boot to its factory fresh state! Type "N" for entering setup
* Another issue we had with hardware was getting the PCs to ping each other. I believe we either messed something up with configuring our switches or we did not set up routing properly. Either way, we decided it would be best to work individually from this point and move into Packet Tracer.