# Configuring BGP
## Overview
This lab was more complicated than previous labs and I ended up having small issues. It involved configuring BGP on multiple routers to advertise networks on top of a previous OSPF lab. The instructions below helped me complete this lab


### Configuring BGP
There is a short process that can be used for configuring BGP. Follow these steps for each router that requires BGP
1. Define router instance using `router bgp AS_Number_for_Router`
2. Identify peers using `neighbor ip_of_peer remote-as as-number_of_peer` after inputting `router bgp AS_Number_for_Router`
3. Advertise Networks within the AS number of the current router you are configuring with `network network_address mask subnet_mask`

### Troubleshooting with an Example
What I failed to do was ensure that I configured both neighbor networks AND the networks on the current router. For example, see the screenshot below.
<img width="663" height="233" alt="image" src="https://github.com/user-attachments/assets/03172b09-685f-42d6-bf27-7839e8033424" />

In this case, here is how I would configure the Partner Co router. 
1. Define router instance using `router bgp 34908`
2. Identify peers using `neighbor 192.168.3.1 remote-as 2054` after inputting `router bgp 34908`
3. Advertise Networks within the AS number of the current router you are configuring with `network 10.15.6.0 mask 255.255.255.0` and `network 192.168.3.0 mask 255.255.255.252`
* NOTE: You need to advertise all networks on a router to it's BGP configuration. Additionally, you need to add all peer IP addresses with their remote-as number. Missing either of these components will mess up your routing and cause issues.