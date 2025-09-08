# DHCP Lab
## Overview
This lab involved configuring a DHCP server in Packet Tracer and assigning addresses to devices across VLANS. The screenshot below shows the devices in the environment.
<img width="1256" height="553" alt="image" src="https://github.com/user-attachments/assets/26204902-4b3d-4290-81db-4ad0de9b82d1" />

## Adding and Using Server Pools
* I added server pools for each VLAN in the environment. This involved accessing the DHCP GUI from the DHCP server. After turning the service on, I added information for each pool using the following criteria:
1. Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
2. Leave DNS at 0.0.0.0
3. Start IP address -the first IP that you want to assign (I suggest starting at 20, 50, or 100)
4. Subnet Mask for that VLAN - get this correct! I had an error here and it forced me to create a new pool.
5. Maximum Users - set this close to the requirements in your Subnet Table
6. TFTP leave at 0.0.0.0


## ip helper-address
* Similar to the hardware lab, I had to use the `ip helper-address address.of.dhcp.server` on each VLAN. I did this by using the East-Core-Switch. The steps below are what I used:
1. `conf t`
2. `interface vlan X`
3. `ip helper-address address.of.dhcp.server`

## An Issue I Had
* I had one problem where the lab machines were not being assigned addresses. After some troubleshooting, I found that I set the subnet wrong in the server pool configuration. After modifying the subnets, everything worked properly. 