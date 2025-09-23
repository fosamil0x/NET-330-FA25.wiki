# Small Enterprise Network | Putting it all Together
## Overview
This lab involved configuring multilayer switches and PCs to mimic a small enterprise. The switches had multiple VLANs that were meant to connect with one another. It was pretty similar to last weeks lab, just with adding in a DNS server and web servers.


## New Cisco Commands
* Show IP addresses by interface, including VLAN interfaces - `show ip interface brief`

## DNS in Packet Tracer
* Setting up a DNS server in Packet Tracer is pretty simple. After adding a server and configuring IP information, go to the Services tab and select DNS. This is where you can add records for hostnames and addresses. For example, to create a record for a web server, add the IP address of the server in the Address bar and the hostname in the Hostname bar. I used 10.0.6.11 for my Counseling Center web server's IP and web.counseling.com for the hostname. After adding this, I was able to navigate to the web site using that hostname.

## Other Notes
* This lab was not difficult; it was just the last few labs put together. If you take time to review my tech journals from the DHCP lab and the Subnet Design lab, you should have everything else covered.