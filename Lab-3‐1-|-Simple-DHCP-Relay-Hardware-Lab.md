# DHCP Hardware Lab
## Overview
This lab involved configuring a DHCP server on a linux box and assigning an address to a laptop on another machine. We used 2 Kali boxes on bootable thumbdrives, 2 switches, 1 router, and cables. 

## New Router Command
* The only new packet tracer command was for adding the DHCP server's address to it's network. On the interface where the DHCP server was hosted, we added the address for the server. The screenshot below shows that command as `ip helper-address address.of.dhcp.server`
<img width="521" height="80" alt="image" src="https://github.com/user-attachments/assets/d2243a12-73e5-4615-a56f-3df0e0dbd9ca" />

## Troubleshooting - Kali Linux Command
* We had an issue with getting the DHCP Server installed on the Kali box. The command below helped us get the key properly, which allowed us to properly install the server: `wget -q -O - https://archive.kali.org/archive-key.asc | sudo apt-key add -`

* We had an issue with routing traffic from the DHCP Server to the client. We were able to address this issue by adding a route to the server using the following command: `sudo ip route add 192.168.3.0/24 via 192.168.1.1`