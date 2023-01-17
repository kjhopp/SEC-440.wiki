* # Project 1 - Network Redundancy

## IP Address Configuration
### fw01
* **WAN/24** -- 10.0.17.114
* **DMZ/29** -- 172.16.50.2
* **LAN/24** -- 172.16.150.2
### web01
* **DMZ/29** -- 172.16.50.3
### log01
* **DMZ/29** -- 172.16.50.5
### rw01
* **WAN/24** -- 10.0.17.14
UPDATE

## Architecture
![image](https://user-images.githubusercontent.com/56058382/212970329-63954ac0-e86c-480e-8e68-7caa55f2d2fa.png)

## Configure vyos1 and vyos2
* set network adapters on both to WAN on network adapter 1 and LAN on network adapter 2
* delete DHCP interfaces on all ports
* set hostname `configure, set system host-name vyos1-katie or vyos2-katie, commit, save, exit`
* delete dhcp configuration from eth0 and eth1
* set interfaces to correct IP address -- `configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save`-- do the same for the other interfaces and it should look like this
* `set interfaces ethernet ethX address IPADDRESS/MASK` and should look like this:
  ![image](https://user-images.githubusercontent.com/56058382/188518300-a11cbcc8-c80e-469e-901c-047fce5dc2b0.png)

## Gateway and DNS
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* `commit`
* `save`
* vyos1 and vyos2 should now be able to ping google.com

## Configuring vyos1 and vyos2 for NAT and DNS Forwarding on vyos1 and vyos2
* `configure`
* `set nat source rule 10`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 10.0.5.0/24`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`
* this should look like:  
 ![image](https://user-images.githubusercontent.com/56058382/212972362-95036d16-89ba-4887-a317-026a880cbb0d.png)  
* now web01 should be able to ping by IP but not hostname



