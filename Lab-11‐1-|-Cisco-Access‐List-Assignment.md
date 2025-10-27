# Configuring Access-Lists
## Overview
This lab was more complicated than previous labs and I ended up having some issues. It involved configuring standard and extended access lists for a few routers in a provided lab.


### Configuring Standard Access-Lists
Creating lists has a 3 step process. For standard lists, see below:
1. Create the access list using `ip access-list standard NET1`
2. Add rules. For example, deny traffic from 10.0.0.1 using `deny host 10.0.0.1`. Permit other traffic using `permit any`.
3. Assign an interface using `interface FastEthernetX/X` and `ip access-group NET1 in`. Be sure to recognize if you need it inbound or outbound.

### Configuring Extended Access-Lists
Creating extended lists has a similar 3 step process with more control. For extended lists, see below:
1. Create the access list using `ip access-list extended EXTEND-1`
2. Add rules. For example, deny TCP traffic from 10.0.0.1 using `deny tcp host 10.0.0.1 any`. Permit other traffic using `permit any`. 
3. Assign an interface using `interface FastEthernetX/X` and `ip access-group EXTEND-1 in`. Be sure to recognize if you need it inbound or outbound. 

### Troubleshooting Notes
* You may need to add return rules to allow traffic both ways for established connections. For example, see the image below for more details:
<img width="564" height="118" alt="image" src="https://github.com/user-attachments/assets/6681548b-f8df-4f19-b5c1-f86b0786723a" />
