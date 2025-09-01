# Subnet Design in Packet Tracer

## Subnet Table
<img width="809" height="235" alt="image" src="https://github.com/user-attachments/assets/bc6b86a0-14a2-4330-8c51-e9303f29355e" />

## Packet Tracer Commands
* Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
1. After opening a router or multilayer switch, navigate to CLI. Then hit enter, type enable, and then conf t. You can tell what mode you are in by viewing the symbol next to your cursor on the left side.
 
* Commands to create VLANS on switch
1. After entering configure mode, enter "vlan X", where X is the number for your vlan, and hit enter. You should notice that it now says config-vlan. Type "name NAME", where NAME is what you want the vlan to be called. Hit enter again, and then type "exit" to exit this mode. You can also remove vlans by entering "no vlan X" in config mode.

* Setting access and trunk ports on switch
1. In config mode, type "interface FastEthernet0/X", where X is the number for the interface you want to change. Then hit enter, then type "switchport mode YYYYY", where YYYYY is either access or trunk.

* Configure interfaces in "ranges"
1. In config mode, type "interface range FastEthernet 0/x-y", where x is the first port in the range and y is the last. This lets you configure multiple ports at one time. Hit enter, then type "switchport access vlan X" where X is the number of the vlan that you want a given port range to use.