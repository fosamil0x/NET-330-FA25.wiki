# Configuring OSPF in a small environment 
## Overview
This lab was more complicated than previous labs, but was not too crazy. It involved configuring OSPF on multiple routers to advertise networks. See the table below for network assignments:

<img width="603" height="471" alt="image" src="https://github.com/user-attachments/assets/1b3e7e5b-997a-492e-98de-dc4343271582" />


### Configuring OSPF
<img width="456" height="487" alt="image" src="https://github.com/user-attachments/assets/a26f9471-8cb4-447f-a763-69dda7cc877d" />

The image above shows the network I was given. All router interfaces were empty aside from being "plugged in". I configured addresses with the networks as shown in the table and used the following process for configuring OSPF:

1. On each router in config mode, use `router ospf 1` to enable OSPF with an OSPF instance of 1.
2. Tell the router to advertise to all directly connected networks via area 0 using `network network_address wildcard_mask area 0`, where network_address wildcard_mask is one of the networks on the router you are currently configuring. Repeat this process for all networks on the router.
3. Continue this process on the other routers with their respective networks. 

### Configuring OSPF Authentication
There's a few different authentication methods available for OSPF. I used MD5 for all of them. With the instructions below, you should be able to replicate my work:

1. LUC-West-Router4
* interface gig0/0 (to LUC-Data-Router3)
* ip ospf message-digest-key 1 md5 FirstPassword
* ip ospf authentication message-digest
2. LUC-East-Router2
* interface gig0/0 (to LUC-Data-Router3)
* ip ospf message-digest-key 1 md5 SecondPassword
* ip ospf authentication message-digest
3. LUC-Border-Router1
* interface gig0/0 (to LUC-Data-Router3)
* ip ospf message-digest-key 1 md5 ThirdPassword
* ip ospf authentication message-digest
4. LUC-Data-Router3
* interface gig0/0 (to LUC-East-Router2)
* ip ospf message-digest-key 1 md5 SecondPassword
* ip ospf authentication message-digest
* interface gig0/1 (to LUC-West-Router4)
* ip ospf message-digest-key 1 md5 FirstPassword
* ip ospf authentication message-digest
* interface gig0/2 (to LUC-Border-Router1)
* ip ospf message-digest-key 1 md5 ThirdPassword
* ip ospf authentication message-digest